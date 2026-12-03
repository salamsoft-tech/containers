# One-off image ghcr.io/salamsoft-tech/odoo:18.0.20261203

Pushed by hand on 2026-12-03 (T-2026-027, option A, user's yes). Digest `sha256:17245dca389d7c6ccbe3c7a5896122f77cc729e97f22522bfdc08fbe55ba1bcc`.
Kept here as text on purpose: a Dockerfile under `odoo/18` would put that folder in the build matrix and rebuild rolling tags, including the rollback tag `18.0.20260831`.

Recipe:

```dockerfile
# One-off image for T-2026-027 (option A, user's yes 2026-12-03):
# prod image 18.0.20260831 unchanged, plus the library that opens
# password-protected bank statements. No other change (same user, entrypoint).
FROM ghcr.io/salamsoft-tech/odoo:18.0.20260831@sha256:2731b34082a84edf3d97bdf11b5cecf1f3b1ff53d45cd93b402f5ae544e4f7d6
RUN pip3 install --no-cache-dir --break-system-packages msoffcrypto-tool==6.1.0 olefile==0.47
```
