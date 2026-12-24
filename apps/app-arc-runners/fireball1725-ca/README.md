# fireball1725-ca runner

GitHub Actions runner for the website's repo, `FireBall1725/fireball1725-ca`. Its one job starts a Minecraft client to export a mod's guide for the site. `docs/mod-data.md` in that repo says what the job does.

Lost Crafters' runners can't take this job. They're registered to that organization, and a personal account only gets runners for one repo at a time. Both use the controller in `app-arc-systems`.

## Before the first sync

The runner signs in to GitHub as an app, and its key has to be in `templates/sealed-secret.yaml` before this directory reaches `main`. Without it Argo CD syncs a listener that can't connect.

1. Make a GitHub App on the FireBall1725 account, under Settings > Developer settings > GitHub Apps. Turn the webhook off. Under repository permissions, set Administration to read and write. Nothing else is needed.
2. Install it on `fireball1725-ca` only.
3. Note the App ID, and the installation ID, which is the number at the end of the installation's address. Generate a private key.
4. Seal the three values:

   ```bash
   kubectl create secret generic arc-fireball1725-ca \
     --namespace=app-arc-runners \
     --from-literal=github_app_id=<app id> \
     --from-literal=github_app_installation_id=<installation id> \
     --from-file=github_app_private_key=<path to the .pem file> \
     --dry-run=client -o yaml | \
     kubeseal -o yaml > apps/app-arc-runners/fireball1725-ca/templates/sealed-secret.yaml
   ```

5. Delete the `.pem` file, or move it to the password manager.

After the merge, `fireball1725-ca` shows up under Settings > Actions > Runners in the website's repo.

## Memory

The job builds a mod and FireCore, then runs the game next to Gradle. A test at a 4 GB limit was killed with Gradle's default settings. It passed at the same limit with a smaller heap, one Gradle task at a time, and the build and the game as separate steps. The workflow keeps the first two and does the rest in one step, so the limit here is 8 GB.
