Protecting `hub.yaml.elaborate` and `hub.yaml.state` files is critical to maintaining stack security. Files written to remote storage such as AWS S3, GCP, or Azure Storage are encrypted with AES-256 in GCM. Local `hub.yaml.state` files are encrypted the same way whenever a key or password is configured (`--encrypted=if-key-set`, the default). Local `hub.yaml.elaborate`, backup bundles and restore parameter files stay unencrypted because extensions and scripts read them directly. Encrypted data is always gzip-compressed first; unencrypted files are compressed unless `--compressed=false` is given. Plain, gzip-only and encrypted files can all be read; the format is detected automatically.

## Choosing a key

The data keys currently come from one of the following implementations. Setting the variable turns encryption on; the `HUBCTL_`-prefixed names are accepted as aliases of the `HUB_` ones and win if both are set.

1. PBKDF2 key derivation function controlled by `HUB_CRYPTO_PASSWORD` environment variable. Set value to `<random-password>`.
2. AWS KMS data key referenced by `HUB_CRYPTO_AWS_KMS_KEY_ARN`. Set to `arn:aws:kms:<region>:<account-no>:alias/<key-alias>`.
3. Azure Key Vault key referenced by `HUB_CRYPTO_AZURE_KEYVAULT_KEY_ID`. Set to `https://<my-kv>.vault.azure.net/keys/<my-key>/<key-version>`.
4. GCP KMS keyring key name referenced by `HUB_CRYPTO_GCP_KMS_KEY_NAME`. Set to `projects/<project>/locations/<location>/keyRings/<keyring>/cryptoKeys/<key>`.

In case you're using [Mozilla SOPS], then cloud KMS keys are the same as for `SOPS_KMS_ARN`, `SOPS_AZURE_KEYVAULT_URLS`, or `SOPS_GCP_KMS_IDS`.

## The `--encrypted` flag

| Value | Behavior |
| --- | --- |
| `if-key-set` (default) | Encrypt when one of the variables above is set, otherwise write unencrypted. |
| `true` | Always encrypt; the write fails if no key is configured (no plaintext file is left behind). |
| `false` | Never encrypt. |

## Working with encrypted files

- Reading needs the same key. Without it hubctl stops with `Unable to decrypt ...: Set HUB_CRYPTO_PASSWORD='random password'` (or the KMS equivalent) instead of producing garbage.
- Use `hubctl explain`, `hubctl state ...` and `hubctl state edit` to inspect and change encrypted state; `yq` and other tools cannot read the file directly. `hubctl state edit` decrypts, opens the editor and re-encrypts on save.
- Keep the key safe: there is no recovery for a lost password or a deleted KMS key.
- Files written by older versions - plain or gzip-only - are rewritten encrypted on the next write once a key is configured.
- `hubctl doctor` reports which encryption variables are set (names only, never values).

See also [[State reference|State-reference]] and [[Upgrading from hub|Upgrading-from-hub]].

[Mozilla SOPS]: https://github.com/mozilla/sops
