# Vaultwarden — password manager runbook

Self-hosted Bitwarden-compatible server at **https://vault.seyzahl.com** (Headscale-only).
Use the official Bitwarden apps / browser extensions → *Self-hosted* → server URL `https://vault.seyzahl.com`.

| Piece | Where |
|---|---|
| App | tachtit, ns `vaultwarden` (`apps/base/vaultwarden`, `apps/tachtit/vaultwarden`) |
| Database | data cluster, CNPG `vaultwarden-db-tachtit-cnpg-v0` (`databases/data/vaultwarden`), LB `vaultwarden-pg.seyzahl.com` |
| Files (`/data`) | PVC `vaultwarden-data` (truenas-iscsi): attachments, Sends, `rsa_key*` (JWT signing), `config.json` |
| Admin panel | https://vault.seyzahl.com/admin — token in `pass vault.seyzahl.com/admin-token` (KV holds only the argon2 hash) |
| Status | status.seyzahl.com: **Vaultwarden** (`/alive`, touches the DB), **Vaultwarden DB** (TCP), CNPG backup heartbeat, Velero `stateful-daily`, **Vaultwarden ice archive** heartbeat |

## Design decisions

- **Headscale-only.** external-dns `excludeDomains` + headscale `extra_records`, no Cloudflare tunnel. Clients keep an offline, encrypted copy of the vault, so autofill works without the VPN; syncing and logging in on a new device need it.
- **Local accounts + 2FA, no SSO.** The vault must not depend on authentik (and authentik's own admin credentials live in the vault). SSO would only replace the *login* step; the master password still decrypts the vault, so it can't make sign-in passwordless — passkeys can (below).
- **Invite-only.** `SIGNUPS_ALLOWED=false`. No SMTP is configured: an email invited from `/admin` can register directly, and organization invites are accepted automatically (the org admin still *confirms* the member).
- **Egress locked to Postgres.** No icon downloads (`DISABLE_ICON_DOWNLOAD`), no push relay, no SMTP. Mobile apps sync on open / pull-to-refresh instead of instant push.
- **Env is the config source of truth.** Saving settings in `/admin` writes `/data/config.json`, which *overrides* env vars. Change settings in git, not in the panel; if the panel was used, delete `config.json` to return to git.

## Onboarding (once)

Goal: nobody types a password day to day. The master password is a long random
passphrase kept in `pass` (break-glass only); devices unlock with Face ID / Touch ID / PIN,
and passkey sign-in replaces it entirely once released (see below).

1. Open https://vault.seyzahl.com/admin, paste the token from `pass show vault.seyzahl.com/admin-token`.
2. *Users → Invite user* for each person, then register at https://vault.seyzahl.com with that email.
   Pedro's master password: `pass -c vault.seyzahl.com/pedro` (paste, never type). Hanna picks/stores her own
   (or a generated one in her own password store), so her vault stays hers.
3. Each person: *Settings → Security → Keys* → KDF **Argon2id**; *Two-step login* → passkey / authenticator app.
   Save the recovery code offline.
4. In every Bitwarden app: *Settings → Account security* → **Unlock with biometrics** (and/or PIN). After the
   first login on a device the master password is never asked again unless you log out.
4. Optional family sharing: create an Organization, invite the other account, then confirm them.
5. Import from 1Password: in 1Password *File → Export* → **1PUX**; in the web vault *Tools → Import data* → format **1Password (1pux)**. Delete the export file afterwards (it is plaintext).

## Passkey sign-in (pending upstream release)

Upstream merged *Log in with passkey* with PRF vault unlock on 2026-11-30 (PR #7968); 1.37.5 predates it.
Renovate's `vaultwarden/server` PR carries a `passkey-login` label and a reminder. When a release includes it:
1. Manual CNPG backup (`docs/backups.md` §3), merge the Renovate PR, reconcile.
2. Each person, in the web vault: *Settings → Security → Master password → Log in with passkey* → register a
   PRF-capable passkey (iCloud Keychain on iOS 18+/macOS 15+, YubiKey 5, Google Password Manager) and turn on
   **Use for vault encryption**. Register two (phone + YubiKey) so losing one device isn't a lockout.
3. Sign in with the passkey from then on; the master password stays in `pass` as the recovery key.
Note: passkey login skips account 2FA by design, and `SSO_ONLY` would disable it — don't enable authentik SSO-only.

## Backup layers

| Layer | What | Where | Frequency | Kept |
|---|---|---|---|---|
| 1. CNPG WAL + base | Postgres, point-in-time | `s3://seyzahl-cnpg-backups/vaultwarden` (S3 Standard) | continuous WAL, base daily 03:00 UTC | **7 days** |
| 2. Velero FSB | `/data` PVC | `s3://seyzahl-velero-backups` (`stateful-daily`) | daily 11:00 UTC | 7 days |
| 3. Ice archive | pg_dump + `/data`, rclone-crypt encrypted | `s3://seyzahl-vault-archive/vaultwarden` (**Glacier Deep Archive**) | monthly, 1st 05:00 UTC | **1 year** (lifecycle) |
| 0. Clients | every logged-in Bitwarden app | devices | on sync | — |

The ice-archive IAM user (`vaultwarden-archive`) can only `PutObject` into its prefix: it can't read, list, or delete. The bucket is versioned, so an overwrite keeps the older version. A compromised cluster therefore can't destroy the archive history.

**Crypt keys:** `pass vault.seyzahl.com/glacier-crypt` (line 1 = password, `salt:` = password2). Copies are also in Key Vault (`vaultwarden-archive-crypt-*`). **If you lose both, the ice archive can't be read.**

### Run an archive now

```bash
kubectl -n vaultwarden create job --from=cronjob/vaultwarden-ice-archive ice-manual-$(date +%s)
kubectl -n vaultwarden logs -f job/<name> -c dump; kubectl -n vaultwarden logs job/<name> -c upload
```

## Restore

### A. Point in time, last 7 days (CNPG)

Same procedure as `docs/backups.md` §1: create a recovery Cluster in ns `vaultwarden` on the data cluster with
`externalClusters[].plugin.parameters: {barmanObjectName: vaultwarden-aws-store, serverName: vaultwarden-db-tachtit-cnpg-v0}`
and optional `recoveryTarget.targetTime`. Then bump the cluster name (`-v1`), point the `serverName` used for new WAL archiving at a new name, and repoint the LB.

### B. `/data` (attachments, Sends, keys), last 7 days (Velero)

Restore the `vaultwarden` namespace PVC from the latest `stateful-daily` backup (see `docs/backups.md` §2, use `includedNamespaces: [vaultwarden]`). Losing only `rsa_key*` just signs everyone out; they log back in.

### C. Ice archive, up to 1 year (Deep Archive)

From the Mac with admin AWS credentials (SSO) and docker:

```bash
# 1. rclone config from pass (crypt over S3, admin creds via env_auth)
export RCLONE_CONFIG_S3_TYPE=s3 RCLONE_CONFIG_S3_PROVIDER=AWS RCLONE_CONFIG_S3_ENV_AUTH=true RCLONE_CONFIG_S3_REGION=us-west-1
export RCLONE_CONFIG_ICE_TYPE=crypt RCLONE_CONFIG_ICE_REMOTE=s3:seyzahl-vault-archive/vaultwarden/
export RCLONE_CONFIG_ICE_PASSWORD=$(rclone obscure "$(pass show vault.seyzahl.com/glacier-crypt | head -1)")
export RCLONE_CONFIG_ICE_PASSWORD2=$(rclone obscure "$(pass show vault.seyzahl.com/glacier-crypt | sed -n 's/^salt: //p')")
eval "$(aws configure export-credentials --format env)"

# 2. List archives (names decrypt without thawing) and map to the encrypted S3 key
rclone lsf ice:
rclone backend encode ice: vaultwarden-<stamp>.tar.gz      # -> encrypted object name under vaultwarden/

# 3. Thaw (Standard ~12h, Bulk ~48h), wait until "ongoing-request=false"
aws s3api restore-object --bucket seyzahl-vault-archive --key vaultwarden/<encrypted-name> \
  --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Standard"}}'
aws s3api head-object --bucket seyzahl-vault-archive --key vaultwarden/<encrypted-name> --query Restore

# 4. Download + decrypt + unpack
rclone copyto ice:vaultwarden-<stamp>.tar.gz ./vw.tar.gz
tar -xzf vw.tar.gz            # -> vaultwarden.dump, data.tar

# 5. Load: scale the app to 0, restore into the (empty/new) DB, put /data back, scale to 1
pg_restore --clean --if-exists --no-owner -d "postgresql://vaultwarden:<pw>@vaultwarden-pg.seyzahl.com:5432/vaultwarden?sslmode=require" vaultwarden.dump
# data.tar -> PVC root (e.g. a helper pod mounting vaultwarden-data)
```

## AWS setup (done once, 2026-12, CLI like the other backup buckets)

```bash
B=seyzahl-vault-archive
aws s3api create-bucket --bucket $B --region us-west-1 --create-bucket-configuration LocationConstraint=us-west-1
aws s3api put-public-access-block --bucket $B --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws s3api put-bucket-versioning --bucket $B --versioning-configuration Status=Enabled
aws s3api put-bucket-lifecycle-configuration --bucket $B --lifecycle-configuration '{"Rules":[{"ID":"expire-after-1y","Status":"Enabled","Filter":{"Prefix":"vaultwarden/"},"Expiration":{"Days":365},"NoncurrentVersionExpiration":{"NoncurrentDays":365},"AbortIncompleteMultipartUpload":{"DaysAfterInitiation":7}}]}'
aws iam create-user --user-name vaultwarden-archive
aws iam put-user-policy --user-name vaultwarden-archive --policy-name put-only --policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Action":["s3:PutObject","s3:PutObjectAcl","s3:AbortMultipartUpload"],"Resource":"arn:aws:s3:::seyzahl-vault-archive/vaultwarden/*"}]}'
aws iam create-access-key --user-name vaultwarden-archive   # -> KV vaultwarden-archive-aws-access-key-id / -secret-access-key
```

Deep Archive bills a 180-day minimum per object; at vault size (a few MB/month) the yearly cost is well under $1.
