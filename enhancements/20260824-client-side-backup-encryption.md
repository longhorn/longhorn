# Client-Side Backup Encryption

## Summary

Longhorn can encrypt a volume inside the cluster, but it cannot encrypt only the backup of that volume. Users who trust their cluster but not their backup destination currently have to enable in-cluster volume encryption just to protect remote backup data, which costs CPU on the data path and changes the volume lifecycle.

This enhancement adds client-side backup encryption: Longhorn encrypts volume backup block payloads locally, after compression and before handing them to the backup store, so the backup target receives ciphertext for those blocks. Backup metadata stays in plaintext. It is configured independently of volume encryption, applies to every backup target the `backupstore` package supports (S3, NFS, CIFS, and Azure Blob / azblob), and uses a Kubernetes Secret as the key source.

The configuration model has two levels. `Volume.Spec.BackupEncryptionSecret` takes precedence over the global `backup-encryption-secret` setting, and if neither is set, backups are created exactly as they are today.

### Related Issues

- https://github.com/longhorn/longhorn/issues/5220 - Encrypt volume backup to remote backup store without in-cluster volume encryption
- https://github.com/longhorn/longhorn/issues/8453 - Backup encryption
- https://github.com/longhorn/longhorn/issues/12297 - Backup encryption automated test

## Motivation

### Goals

- Encrypt backup data on the Longhorn side, before it reaches the backup target.
- Keep backup encryption independent of in-cluster volume encryption, so a plaintext volume can produce encrypted backups.
- Support all backup targets implemented by `backupstore`, by placing encryption above `BackupStoreDriver` rather than inside any driver.
- Provide a global default encryption Secret and allow an individual volume to use a different one.
- Use authenticated encryption, so a wrong key, tampering, corruption, or truncation is detected instead of producing garbage.
- Persist enough non-sensitive metadata in the backup target that an encrypted backup can be identified and restored by a different cluster.
- Preserve existing behavior: existing unencrypted backups stay restorable, and nothing changes when no Secret is configured.
- Preserve incremental backup block reuse for a volume's encrypted backups.
- Never write a plaintext key into a CR, backup metadata, log, event, or support bundle.
- Fail closed: if encryption is configured but cannot be performed, the backup fails rather than silently writing plaintext.

### Non-goals

- Server-side encryption of any kind (SSE-S3, SSE-KMS, SSE-C). Tracked separately in `longhorn/longhorn#14037`.
- External KMS integration. The design keeps room for it, but the first version only reads Kubernetes Secrets.
- Changing in-cluster volume encryption in any way.
- Encrypting, migrating, or re-encrypting backups that already exist.
- Encrypting backup backing images and system backups. Those paths stay on the existing plaintext write and restore flow.
- Online key rotation of already-written encrypted backup data.
- Recovering an encrypted backup whose key has been lost.
- Hiding backup paths, object names, file names, object sizes, or timestamps. Backup metadata (`volume.cfg`, `backup_*.cfg`) stays in plaintext so that backup synchronization can work without the encryption key.

## Proposal

Encryption is added as one layer in the existing backup pipeline:

```text
volume data -> changed-block detection -> compression -> encryption -> BackupStoreDriver -> S3 / NFS / CIFS / Azure Blob
```

Encryption must come after compression, because compressing ciphertext does not work.

Restore reverses the order, and decides whether to decrypt based on metadata stored with the backup, never based on the current volume or global configuration.

```text
S3 / NFS / CIFS / Azure Blob -> BackupStoreDriver -> decryption -> decompression -> restore
```

Key material uses envelope encryption. The referenced Kubernetes Secret holds a key-encryption key (KEK). Longhorn derives a data-encryption key (DEK) from the KEK and the volume name, wraps the DEK with the KEK, and stores only the wrapped DEK in the backup target.

### User Stories

#### Story 1 - Encrypt every backup with one key

An administrator wants all backups leaving the cluster to be encrypted. Today the only option is to enable volume encryption on every volume, which encrypts in-cluster data they did not need to encrypt and cannot be turned on for existing volumes.

After this enhancement they create one Secret and set `backup-encryption-secret` to its name. Every volume that has no backup history yet is encrypted from its first backup onward. A volume that already has unencrypted backups stays unencrypted. Volumes themselves are untouched.

#### Story 2 - Encrypt backups for one volume only

A user has one volume holding regulated data among many that do not. Today there is no way to encrypt just that volume's backups without encrypting the volume itself.

After this enhancement they leave the global setting empty and set `backupEncryptionSecret` on that one volume (or on its StorageClass). If that volume has no backup history yet, its backups are encrypted. A volume that already has unencrypted backups stays unencrypted. Every other volume keeps its current behavior.

#### Story 3 - Use a different key for one volume

An administrator has a global key but needs one tenant's backups encrypted under a key that tenant controls. They set `backupEncryptionSecret` on that volume before its first backup, and the volume-level Secret wins over the global setting. Once the chain is established, the recorded Secret cannot be changed.

#### Story 4 - Restore into a new cluster after losing the original

A cluster producing encrypted backups is lost. The administrator installs Longhorn in a new cluster, points it at the same backup target, and recreates the Secret with the same name and the same key bytes. During backup synchronization Longhorn reads each backup's encryption metadata, learns which Secret name each one needs, and restores it. If the Secret is absent or holds different key material, Longhorn reports a specific encryption-key error instead of failing obscurely.

### User Experience In Detail

#### 1. Create the encryption Secret

The Secret lives in the Longhorn namespace, next to the backup target credential Secrets, and holds a 32-byte key under `LONGHORN_BACKUP_ENCRYPTION_KEY`:

```bash
kubectl -n longhorn-system create secret generic longhorn-backup-encryption \
    --from-literal=LONGHORN_BACKUP_ENCRYPTION_KEY="$(openssl rand -base64 32)"
```

The value is base64-encoded 32 random bytes. Longhorn validates the length and rejects the Secret otherwise. A human-chosen passphrase must not be used directly as a key; documentation will say so explicitly.

#### 2. Enable encryption globally

```yaml
apiVersion: longhorn.io/v1beta2
kind: Setting
metadata:
  name: backup-encryption-secret
  namespace: longhorn-system
value: longhorn-backup-encryption
```

The default is an empty string, meaning encryption is off.

#### 3. Enable encryption for a single volume

Either directly on the volume:

```yaml
apiVersion: longhorn.io/v1beta2
kind: Volume
metadata:
  name: database-volume
  namespace: longhorn-system
spec:
  backupEncryptionSecret: database-backup-encryption
```

or, for CSI-provisioned volumes, through the StorageClass, which is how most users will reach the field:

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: longhorn-encrypted-backup
provisioner: driver.longhorn.io
parameters:
  numberOfReplicas: "3"
  backupEncryptionSecret: "database-backup-encryption"
```

#### 4. Effective Secret resolution

Longhorn resolves the Secret once, when the `Backup` CR is created, and records the result in `Backup.Spec.BackupEncryptionSecret` so that the rest of the operation cannot be affected by a concurrent configuration change:

| `Volume.Spec.BackupEncryptionSecret` | `backup-encryption-secret` | Effective |
| --- | --- | --- |
| `""` | `""` | no encryption |
| `""` | `global-key` | `global-key` |
| `volume-key` | `""` | `volume-key` |
| `volume-key` | `global-key` | `volume-key` |

```go
func resolveBackupEncryptionSecret(volumeSecret, globalSecret string) string {
	if volumeSecret != "" {
		return volumeSecret
	}
	return globalSecret
}
```

This resolves the *intended* Secret. For a volume that already has a backup history, the volume's established encryption state takes precedence over this resolution; see [Handling existing volumes](#handling-existing-volumes).

#### 5. Restore an encrypted backup

Restore requires no extra user input. Longhorn reads the required Secret name from the backup's metadata and loads it. The user only has to make sure the Secret exists with the original key bytes.

#### 6. Change the encryption key

The encryption state of a backup chain is fixed by its first backup. An established encrypted chain keeps the Secret recorded in `volume.cfg`. A backup whose resolved Secret is different, or empty, is rejected. An established unencrypted chain stays unencrypted.

Overwriting the key material inside an existing Secret, while keeping its name, makes every backup written with the previous key unrestorable. Longhorn detects this rather than silently corrupting data, because the encryption metadata includes a key fingerprint (see [Encryption and incremental backups](#encryption-and-incremental-backups)). Documentation will recommend creating a new Secret name only for a volume that has no backup history yet. The old Secret must be kept as long as backups written with it still exist.

### API changes

#### Global setting

A new setting in `longhorn-manager`, `types/setting.go`:

```go
SettingNameBackupEncryptionSecret = SettingName("backup-encryption-secret")

SettingDefinitionBackupEncryptionSecret = SettingDefinition{
	DisplayName: "Backup Encryption Secret",
	Description: "The name of the Kubernetes Secret in the Longhorn namespace holding the key used to " +
		"encrypt backup data before it is written to the backup target. The Secret must contain a " +
		"32-byte key, base64-encoded, under the `LONGHORN_BACKUP_ENCRYPTION_KEY` field.\n\n" +
		"An empty value disables client-side backup encryption by default. " +
		"`Volume.Spec.BackupEncryptionSecret` overrides this setting for an individual volume.\n\n" +
		"A volume's backup encryption state is fixed by its first backup and does not change afterwards.\n\n" +
		"Losing the key permanently prevents restoring backups encrypted with it.",
	Category:           SettingCategoryBackup,
	Type:               SettingTypeString,
	Required:           false,
	ReadOnly:           false,
	DataEngineSpecific: false,
	Default:            "",
}
```

The setting stores only a Secret name. The key is never stored in the `Setting` CR.

#### Volume CRD

`k8s/pkg/apis/longhorn/v1beta2/volume.go`:

```go
type VolumeSpec struct {
	...
	// BackupEncryptionSecret is the name of the Kubernetes Secret in the Longhorn namespace whose key is
	// used to encrypt this volume's backup data. It overrides the global `backup-encryption-secret` setting.
	// An empty value means the global setting applies.
	// +optional
	BackupEncryptionSecret string `json:"backupEncryptionSecret,omitempty"`
}
```

The field can be updated. It affects only a volume whose backup chain is not established yet. Once the chain is established as encrypted, a resolved Secret that differs from the recorded Secret is rejected. Once the chain is established as unencrypted, later backups stay unencrypted. The field is not added to `VolumeStatus`. The API reports the intended Secret from the volume field and the global setting as `effectiveBackupEncryptionSecret`, with source `volume` or `global`. That value is the configuration intent. The backup itself still follows the established chain state.

#### Backup CRD

`k8s/pkg/apis/longhorn/v1beta2/backup.go`:

```go
type BackupSpec struct {
	...
	// BackupEncryptionSecret is the Secret name resolved from the volume and global configuration when this
	// backup was requested. An empty value means the backup is not encrypted. It is immutable, and it holds
	// a Secret name only, never key material.
	// +kubebuilder:validation:XValidation:rule="self == oldSelf",message="BackupEncryptionSecret is immutable"
	// +optional
	BackupEncryptionSecret string `json:"backupEncryptionSecret,omitempty"`
}

type BackupStatus struct {
	...
	// BackupEncryptionSecret is the Secret name recorded in the backup's metadata in the backup target.
	// It is populated during backup synchronization and is the authoritative value for restore.
	// +optional
	BackupEncryptionSecret string `json:"backupEncryptionSecret,omitempty"`
}
```

`BackupStatus` needs no separate `Enabled` field: a non-empty Secret name means the backup is encrypted. It also does not expose the encryption format version, because that describes the persistent backup format and belongs in the backup metadata, not in a Kubernetes CR.

`BackupStatus.BackupEncryptionSecret` is populated from the backup target during synchronization rather than copied from `BackupSpec`, so that a backup created by another cluster reports the Secret it actually needs.

#### BackupVolume CRD

`k8s/pkg/apis/longhorn/v1beta2/backupvolume.go`:

```go
type BackupVolumeStatus struct {
	...
	// BackupEncryptionSecret is the Secret name recorded in volume.cfg for this backup chain.
	// Empty means the chain is unencrypted.
	// +optional
	BackupEncryptionSecret string `json:"backupEncryptionSecret,omitempty"`
}
```

`BackupVolume.Status.BackupEncryptionSecret` is copied from the backup target during backup volume synchronization.

#### CSI StorageClass parameter

`csi/util.go` already translates StorageClass parameters into volume fields for `encrypted`, `backupTargetName`, and `backupBlockSize`. A `backupEncryptionSecret` parameter is added the same way, so PVC users can reach the field.

#### Longhorn REST API

`api/model.go` gains `backupEncryptionSecret` on the volume resource, plus a read-only `effectiveBackupEncryptionSecret` and its source (`volume` or `global`). Those two fields report the intended Secret from the current volume and global configuration. They do not replace the Secret recorded on an established backup chain. The backup resource and the backup volume resource gain `backupEncryptionSecret`. No endpoint ever returns Secret contents.

#### UI

The current implementation exposes the fields above through the manager API and does not change the Longhorn UI. The intended UI, once added, is:

- Settings: a "Backup Encryption Secret" text field under the Backup category, with a warning that losing the key makes backups unrestorable.
- Volume create and volume detail: a "Backup Encryption Secret" field, showing the intended value and its source when the volume's own field is empty.
- Backup list and backup detail: an indication that a backup is encrypted and which Secret name it needs.
- A visible warning when a backup's required Secret is missing from the cluster.

Secret contents are never displayed.

## Design

### Implementation Overview

#### Where encryption happens

Encryption sits above `BackupStoreDriver` and below the backup logic, so no driver needs to know about it:

```text
              backup logic
                    |
             encryption layer
                    |
             BackupStoreDriver
           /     |     |      \
         S3     NFS   CIFS   AZBlob
```

In `backupstore`, block upload computes the plaintext checksum first. If that block file already exists, the block is reused and is not uploaded again. A new block is compressed, then encrypted when the volume's chain is encrypted, then written:

```go
checksum := util.GetChecksum(block)
blkFile := getBlockFilePath(volume.Name, checksum)
if bsDriver.FileExists(blkFile) {
	// The plaintext checksum is already stored. Do not upload the block again.
	return nil
}
rs, err := util.CompressData(deltaBackup.CompressionMethod, block)
if err != nil {
	return err
}
if deltaBackup.cipher != nil {
	rs, err = deltaBackup.cipher.encrypt(rs)
	if err != nil {
		return err
	}
}
err = bsDriver.Write(blkFile, rs)
```

Restore decrypts the block and then calls `util.DecompressAndVerifyWithFallback`. The checksum in the file name is the checksum of the plaintext block, so verification still happens after decryption.

#### Streaming and the driver interface

The driver interface is:

```go
Write(dst string, rs io.ReadSeeker) error
```

`Write` takes an `io.ReadSeeker`, not an `io.Reader`, because drivers need the size up front and need to rewind on retry. A fully streaming encryption reader therefore cannot be passed to `Write` as-is, regardless of backup target. This is an interface constraint, not an S3, NFS, CIFS, or Azure Blob limitation.

For block data this does not matter: a block is 2 MiB or 16 MiB, `CompressData` already buffers it in memory and returns a `bytes.Reader`, so encryption can do the same and stay in memory.

Backup backing images and system backups are outside this change. `CreateBackingImageBackup` still writes backing-image blocks in plaintext. `singlefile.go` has no caller in the volume backup path.

#### Key hierarchy

```text
Kubernetes Secret
      |  KEK
      v
   wrap DEK  <--- DEK derived from KEK and volume name ---> encrypt backup data
      |
      v
 wrapped DEK -> stored in the backup target
```

- The Secret holds the KEK. It never leaves the cluster.
- The DEK is derived from the KEK and the volume name, one per backup volume. Concurrent first backups of the same volume therefore use the same DEK.
- The DEK is wrapped with AES-256-GCM under the KEK. Only the wrapped DEK is persisted.
- The plaintext DEK exists only in memory.

One DEK per backup volume rather than one per object keeps a single `encryption/key.json` for the chain. Block reuse does not depend on ciphertext equality. DARE uses a fresh random nonce for every block, so the same plaintext encrypts to different ciphertext each time. The block file name is the plaintext checksum, and a later backup reuses the block when that file already exists.

#### Encryption algorithm

Backup data is encrypted with AES-256 in the DARE streaming format, via `github.com/minio/sio`. DARE is chosen because it is authenticated, chunked, and already used elsewhere in the storage ecosystem, so a wrong key, a modified chunk, a reordered chunk, corruption, and truncation are all detected. Unauthenticated modes such as plain AES-CTR are not acceptable here.

#### Encrypted object format

Rather than a custom binary envelope, the key material is a JSON object stored once per backup volume, and encrypted payloads are plain DARE streams.

```text
backupstore/volumes/<xx>/<yyyy>/<volume>/
    volume.cfg                              # plaintext, gains an "encryption" field
    backups/backup_<name>.cfg               # plaintext, gains an "encryption" field
    encryption/key.json                     # wrapped DEK and crypto metadata
    blocks/<c0c1>/<c2c3>/<checksum>.blk     # all of the volume's blocks, encrypted or not per the volume's state
```

`encryption/key.json`:

```json
{
  "formatVersion": 1,
  "algorithm": "AES-256-GCM-DARE",
  "keyProvider": "secret",
  "secret": "database-backup-encryption",
  "keyFingerprint": "9f2b...",
  "keyWrapAlgorithm": "AES-256-GCM",
  "keyWrapNonce": "...",
  "wrappedDEK": "..."
}
```

`backup_<name>.cfg` gains:

```json
{
  "encryption": {
    "formatVersion": 1,
    "secret": "database-backup-encryption"
  }
}
```

Backup metadata stays in plaintext on purpose. Backup synchronization has to list and inspect backups in a target without holding any key, and a cluster must be able to report "this backup needs Secret X" before it has Secret X. The cost is that block checksums, sizes, and layout remain visible, which is already covered under non-goals.

Metadata that affects cryptographic processing is authenticated rather than merely stored: `formatVersion`, `algorithm`, `keyProvider`, `secret`, `keyFingerprint`, and `keyWrapAlgorithm` are passed as additional authenticated data to the AES-256-GCM DEK wrap. Editing any of them in the backup target makes DEK unwrapping fail instead of silently changing behavior.

The metadata never contains the KEK, the plaintext DEK, or Secret contents.

#### Encryption and incremental backups

Block file names are content checksums, and a block is reused when a file with that checksum already exists. Blocks encrypted under different keys must never be mixed, so block reuse must be scoped to a single encryption state.

- Key rotation is not supported.
- Existing (pre-feature) backups do not need to support client-side encryption.
- The encryption state of a backup chain is immutable. Once a chain's first (full) backup is created as non-encrypted, every subsequent (incremental) backup in that chain remains non-encrypted; likewise, an encrypted backup chain can never be switched to non-encrypted.

Because the encryption state is fixed for the lifetime of a volume's backups, and because blocks are stored per volume under that volume's own `blocks/` directory, every block in that directory is uniformly encrypted or uniformly unencrypted. An encrypted block and an unencrypted block can never share a checksum there, because a single volume is never both. Checksum-based block reuse therefore stays valid without a separate directory, and encrypted blocks are written to the regular `blocks/` path. Each backup's encryption requirement and the Secret name are recorded in the backup metadata and read back per backup.

#### Handling existing volumes

Encryption is never enabled retroactively. A volume's encryption state is decided when its first backup is created and is then fixed for the life of that volume's backup history, which is what keeps every block in the volume's `blocks/` directory uniformly encrypted or unencrypted.

Two cases follow:

- A volume that already has a backup history in the target, including every volume backed up before this feature, keeps its current state. Configuring an encryption Secret, globally or on the volume, does not encrypt its existing backups and does not switch its future backups to encrypted.
- A volume with no backups yet adopts the resolved Secret on its first backup: encrypted from then on if a Secret is configured, unencrypted from then on if not.

When a backup is requested through the manager, Longhorn reads the established state from the completed Backup CRs synchronized from the target:

- If the volume is already established as unencrypted, the manager creates the backup unencrypted, even if a Secret is now configured. The backup is not failed.
- If the volume is already established as encrypted, the resolved Secret must be the same Secret. A different or empty Secret is rejected.
- If the volume has no completed backup, the resolved Secret is written to `Backup.Spec.BackupEncryptionSecret`.

`backupstore` then checks `volume.cfg` and the `blocks/` directory:

- If `volume.cfg` records an encrypted chain, the request must use the same Secret. Otherwise the backup fails with `backup encryption secret for volume "V" cannot change from "X"`.
- If the volume already has a backup or any block, and `volume.cfg` does not record encryption, an encryption request fails with `backup encryption secret for volume "V" cannot change from unencrypted`. An unencrypted request continues.
- If the volume has no backup and no blocks, the request establishes the state. An encrypted first backup writes `encryption/key.json` and records the Secret in `volume.cfg` before any block is written.

To encrypt data that currently lives on an unencrypted volume, a user creates a new volume (for example by restoring or cloning into it) and backs that volume up with encryption configured. This matches in-cluster volume encryption, which also cannot be turned on for a pre-existing volume.

#### Getting the key to the code that encrypts

`longhorn-engine` and the instance manager have no RBAC to read Kubernetes Secrets, and should not get it. `longhorn-manager` resolves and reads the Secret, then copies the Secret name and key into the request credential for that backup or restore. The shared backup-target credential is not modified, and the key is not stored in the manager process environment. For a proxied engine request, the instance manager receives those two entries for that request only and does not export them into the process environment. The engine CLI can still read `LONGHORN_BACKUP_ENCRYPTION_SECRET` and `LONGHORN_BACKUP_ENCRYPTION_KEY` from its own process environment and copy them into the request credential.

- `longhorn-manager`: resolve the Secret, validate it, read it, pass the key in the request credential, populate `Backup.Spec.BackupEncryptionSecret`, surface sanitized errors, synchronize encryption metadata into `BackupStatus` and `BackupVolume.Status`.
- `longhorn-engine`, `longhorn-spdk-engine`, and the backup process: receive the key from the request credential, generate and wrap DEKs, encrypt and authenticate data, write and read encryption metadata, keep incremental block reuse within a volume's backups.
- `backupstore`: hold the encryption layer above `BackupStoreDriver` and keep block deletion encryption-aware.

#### Backup flow

1. Resolve the intended Secret: read `Volume.Spec.BackupEncryptionSecret`; if empty, read the `backup-encryption-secret` setting.
2. Reconcile with the volume's established state. An established unencrypted chain stays unencrypted. An established encrypted chain must use the same Secret, and a different Secret is rejected. If the volume has no history, the intended Secret establishes it.
3. Write the effective Secret to `Backup.Spec.BackupEncryptionSecret`.
4. If it is empty, take the existing unencrypted path and stop here.
5. Load the Secret and validate that `LONGHORN_BACKUP_ENCRYPTION_KEY` decodes to 32 bytes. Fail the backup if not.
6. Compute `keyFingerprint`.
7. If `encryption/key.json` exists, unwrap the existing DEK. OOtherwise derive the DEK from the KEK and the volume name, wrap it, write the file, and record the volume's encryption state in `volume.cfg`.
8. Back up as usual. The block file name is the plaintext checksum. If that file already exists, the block is reused. Otherwise the block is compressed, encrypted when the chain is encrypted, and written to the volume's regular `blocks/` directory.
9. Write the `encryption` field into `backup_<name>.cfg`.

#### Restore flow

Restore decides from metadata, never from current configuration.

1. Read the `encryption` field from `backup_<name>.cfg`. If absent, restore as an unencrypted backup.
2. Read `encryption/key.json` and take the required Secret name.
3. Load the Secret, verify `keyFingerprint`, and unwrap the DEK with the metadata as additional authenticated data.
4. Read, authenticate and decrypt each block, then decompress.
5. Restore the volume.

If the key is wrong or the ciphertext was modified, restore fails. Longhorn never retries an encrypted backup as plaintext.

The same decision applies to volume restore, backup synchronization, `Inspect`, `List`, and DR volume incremental restore. Backup backing image restore stays on the existing plaintext path.

#### Backup synchronization

Backup metadata is plaintext, so synchronization can list and inspect every backup in a target without holding any key. Each backup's encryption requirement is read from its own metadata rather than from the current global setting, and `BackupStatus.BackupEncryptionSecret` reports which Secret a backup needs. A backup taken before this feature has no encryption metadata and is reported as unencrypted.

#### Failure handling

Client-side encryption fails closed. Longhorn never downgrades to an unencrypted backup because encryption did not work.

| Condition | Result |
| --- | --- |
| Secret named in the configuration does not exist | backup does not start: `backup encryption secret "X" was not found` |
| Secret exists but the key is missing, malformed, or the wrong length | backup does not start: `invalid backup encryption key in secret "X"` |
| Volume already established with one Secret, backed up with a different or empty Secret | backup does not start: `backup encryption secret for volume "V" cannot change from "X"` |
| Volume already established as unencrypted, and backupstore is asked to encrypt it | backup does not start: `backup encryption secret for volume "V" cannot change from unencrypted` |
| Secret for an encrypted backup is missing at restore | restore fails: `required backup encryption secret "X" is unavailable` |
| Key material no longer matches the recorded fingerprint | restore fails: `backup encryption key in secret "X" does not match the key used for this backup` |
| Ciphertext or authenticated metadata was modified | restore fails: `failed to decrypt backup: authentication failed` |
| `formatVersion` or `algorithm` is newer than this Longhorn version | restore fails: `unsupported backup encryption format version N` |

Errors may name the Secret. They must never include key material.

#### Secret handling

Secret contents must never be written to `VolumeStatus`, `BackupStatus`, backup metadata, logs, Kubernetes events, REST API responses, the UI, or a support bundle. Only the Secret name is persisted, and only where it is needed to find the key again.

#### Security considerations

The trust boundary moves: without this feature the backup target receives plaintext backup data; with it, the target receives ciphertext and never has access to the key. Authenticated encryption also means that modification of backup data in the target is detected at restore time.

The feature does not hide backup paths, object or file names, object sizes, timestamps, access patterns, or, in the first version, plaintext block checksums.

#### Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The Secret is lost | Backups encrypted with it can never be restored. Longhorn cannot reconstruct the key. | Document preserving encryption Secrets as part of the disaster-recovery procedure. The setting description already warns that losing the key makes backups unrestorable. |
| The key inside an existing Secret is replaced | Backups written with the previous key can no longer be restored. | `keyFingerprint` detects it and produces a clear error rather than a corrupt restore. Documentation recommends a new Secret name per key. |
| An encrypted block and an unencrypted block share a checksum | Restore could read the wrong bytes. | Blocks are stored per volume and a volume's backups are uniformly encrypted or not, so the two states never share a block namespace. |
| Changing the global setting | Only volumes whose backups have not started yet are affected. An established unencrypted chain stays unencrypted through the manager. An established encrypted chain rejects a different Secret. A direct backupstore request that asks to encrypt an established unencrypted chain is rejected. | Document it; surface the intended Secret and its source in the API so the configuration is visible before the change. |
| The driver interface cannot consume a streaming reader | Each backup or restore worker holds one extra compressed-block buffer. The extra memory is about `concurrent-limit × compressed block size`. For incompressible data that is about `concurrent-limit × block size`, for example 32 MiB with 16 MiB blocks and the default limit of 2. Concurrent backups and restores in the same instance-manager pod add up, and `bytes.Buffer` growth can raise RSS further. | Volume backup blocks are encrypted in memory. Document the estimate so the block size and concurrency limits can be used to size the instance-manager pod. |
| A future format change makes existing encrypted backups unreadable | Data loss. | `formatVersion` in the metadata, treated as a persistent compatibility contract, with an explicit unsupported-version error. |

### Test plan

#### Unit tests

Secret resolution: the four combinations in the [resolution table](#4-effective-secret-resolution).

CRD and API: the new fields serialize and round-trip; empty values are valid; existing CRs stay valid; `Backup.Spec.BackupEncryptionSecret` is immutable; the StorageClass parameter reaches `VolumeSpec`; `BackupVolume.Status.BackupEncryptionSecret` is populated from the backup target; Secret contents never appear in a CR or an API response.

Encryption: round-trip for small, block-sized, and multi-block input; an empty block is refused; ciphertext does not contain the plaintext; two encryptions of the same plaintext under the same DEK are not byte-identical, because DARE uses a fresh nonce; both ciphertexts decrypt to the original plaintext; the block file name is the plaintext checksum, so a second backup of an unchanged block reuses the existing file; modified, reordered, and truncated ciphertext all fail authentication; a wrong key fails; an invalid wrapped DEK fails; modifying any authenticated metadata field fails the unwrap; an unsupported `formatVersion` or `algorithm` fails.

Block reuse and deletion: within a volume, blocks are uniformly encrypted or unencrypted, so a checksum never maps to both an encrypted and an unencrypted block; deleting a backup does not remove a block still referenced by another backup of the same volume.

Secret handling: a valid Secret works; a missing Secret, a missing field, a malformed value, and a wrong key length each fail with the documented message; no error string or log line contains key material.

`backupstore` integration, exercised through the generic abstraction rather than per driver: with encryption off, write and read behave as today; with encryption on, what lands in the target is ciphertext and the read path returns the original bytes. Covering `Read`, `Write`, `List`, deletion, and retry. An established unencrypted volume rejects an encryption request. An established encrypted volume rejects a different Secret.

#### Integration and E2E tests

1. Encryption unconfigured: backup and restore behave exactly as before, checksum verified.
2. Global Secret only: backup is encrypted in the target, restores, checksum verified.
3. Volume Secret only: same, with the global setting empty.
4. Volume overrides global: the volume's Secret is used.
5. Incremental backup under one Secret: unchanged blocks are reused; both backups restore.
6. Two volumes with different Secrets: volume A under `secret-A` and volume B under `secret-B`; each backup records and restores under its own Secret.
7. Missing Secret at restore: fails with the missing-Secret error.
8. Replaced key material: fails with the fingerprint-mismatch error, no plaintext fallback.
9. Corrupted ciphertext in the target: authenticated decryption detects it.
10. Disaster recovery: encrypted backups from cluster A are synchronized and restored in cluster B after recreating the Secret.
11. Upgrade: an unencrypted backup taken before the upgrade is still listed and restorable afterwards. That volume's later backups stay unencrypted. A volume with no backup history can then create and restore an encrypted backup.
12. Deletion: deleting an encrypted backup removes its blocks without affecting other backups of the same volume.
13. Per target, for S3, NFS, CIFS, and Azure Blob (azblob): encrypted backup, restore, incremental backup, synchronization, and deletion. Volume blocks are encrypted in memory before `Write`.

#### Security verification

Write a known plaintext pattern into a volume, back it up encrypted, then inspect the backup target directly and confirm the pattern does not appear in any block. Then inspect `longhorn-manager` logs, engine logs, Kubernetes events, the `Volume` CR, the `Backup` CR, and a support bundle, and confirm the key never appears in any of them.

#### Performance

Compare encrypted against unencrypted backup and restore on S3, NFS, CIFS, and Azure Blob (azblob), measuring throughput, duration, CPU, memory, temporary storage use, and resulting backup size. Also measure the incremental case, to confirm that dedup performs like the unencrypted case.

### Upgrade strategy

Upgrading adds the `backup-encryption-secret` setting with an empty default, adds `Volume.Spec.BackupEncryptionSecret`, adds `Backup.Spec.BackupEncryptionSecret` and `Backup.Status.BackupEncryptionSecret`, adds `BackupVolume.Status.BackupEncryptionSecret`, and regenerates CRDs, clients, and deepcopy functions.

Nothing is enabled by default and no backup data is rewritten. Existing volumes have an empty field, existing backups have no `encryption` metadata and are treated as unencrypted, and existing behavior is unchanged until an administrator sets a Secret.

Downgrading is one-way with respect to data: a Longhorn version without this feature does not understand the encrypted format and cannot restore backups created with it, and downgrading does not decrypt anything. This needs to be stated in the release notes.
