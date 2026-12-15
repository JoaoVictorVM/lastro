# Scripted login and tenant check

Each profile logs in through a deterministic Playwright script. The username and password are read only from the environment variables named in `[profiles.<name>.credentials]`, so they never reach the model, the history or any output. The `[profiles.<name>.auth]` block holds the login selectors, an optional tenant selection step and the ordered tenant verification methods (`api`, `cookie`, `jwt`, `page`). The defaults work with the demo. A profile with `allowed_entities` needs at least one verification method.

The browser session is saved as Playwright storage state at `<private data root>/<project_id>/.auth/<profile>.json`, readable only by the current user, and reused for at most 8 hours. Run `playwright install chromium` once before the first login.

## Checking a profile

`lastro auth check --profile <name>` logs in, verifies the active tenant and prints `Logged in as <user> · tenant verified: <tenant name> (<method>)`. When no verification method exposes the user, it prints `Logged in for profile <name> · tenant verified: <tenant name> (<method>)`. It never starts a run or writes to the history.

A missing credential variable, a failed login, a tenant mismatch or a tenant that cannot be verified exits with code 2.
