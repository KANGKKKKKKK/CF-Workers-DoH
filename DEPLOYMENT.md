# Deploying cf-doh

Cloudflare Workers Builds deploys commits pushed to the `deploy` branch.
Keep `main` for upstream sync, and merge reviewed updates into `deploy`.
Keep runtime configuration values and secrets in Cloudflare, not in Git.
