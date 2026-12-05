---
name: sops
description: Use when adding, updating, or removing values in SOPS-encrypted files (`*.sops.*`) or editing them in any way.
---

# SOPS Editing Rules

## Don't decrypt and re-encrypt as separate steps

The pattern `sops -d > /tmp/file && edit && cat /tmp/file > secrets.sops.yaml && sops -e -i secrets.sops.yaml` is dangerous. If anything goes wrong between decrypt and re-encrypt — a bad pipe, a parse failure in `yq`/`jq`, a missing tool — the encrypted file can end up truncated, blank, or partially overwritten with plaintext. The history of the file in git may be the only recoverable copy, and even then only if the last commit had the right content.

This happened in 2026-05-22: an attempt to convert decrypted JSON back to YAML via `yq` failed mid-pipe, leaving `secrets.sops.yaml` as a 0-byte file. Recovery required `git checkout`, which restored an older state — losing the most recent secret values.

## Always prefer in-place SOPS operations

For ADDING a key:
```bash
sops set secrets.sops.yaml '["NEW_KEY"]' '"value"'
```

For UPDATING a key:
```bash
sops set secrets.sops.yaml '["EXISTING_KEY"]' '"new_value"'
```

For DELETING a key:
```bash
sops unset secrets.sops.yaml '["KEY_TO_DELETE"]'
```

For interactive editing:
```bash
sops secrets.sops.yaml    # opens decrypted content in $EDITOR, re-encrypts on save
```

All of these keep the file encrypted at all times on disk and atomically replace it on success. No window where the file could be lost.

## Multi-line values (SSH keys, certs, etc.)

`sops set` requires the value to be valid JSON. For multi-line values, the safest path is:
1. Write the multi-line content to a temp file
2. Decrypt the secrets file via `sops -d > /tmp/secrets.plain`
3. Append the new key as a YAML block scalar:
   ```bash
   echo "" >> /tmp/secrets.plain
   echo "MULTI_LINE_KEY: |" >> /tmp/secrets.plain
   sed 's/^/  /' /tmp/multiline-content >> /tmp/secrets.plain
   ```
4. Verify the result parses (`yq . /tmp/secrets.plain > /dev/null`)
5. Overwrite the encrypted file with the plaintext, then re-encrypt:
   ```bash
   mv /tmp/secrets.plain secrets.sops.yaml
   sops -e -i secrets.sops.yaml
   ```
6. Clean up any temp files containing the plaintext

Even here, the danger window is minimal — the plaintext lives only on /tmp for the duration of the operation, and the encrypted file is overwritten only once with a verified-valid YAML.

## Before any destructive SOPS operation

1. Confirm the file is committed to git first (`git status secrets.sops.yaml` should show clean)
2. If uncommitted changes exist, commit them before experimenting
3. The encrypted file in the last commit is the recovery point of last resort

## Never pipe `sops -d` output to a transformation that might fail

Specifically: avoid `sops -d file | jq ... > file` or `sops -d file | yq ... | sops -e > file`. The shell processes the redirect target BEFORE the pipeline runs, truncating the destination file first. If the pipeline then fails, the file is left empty.
