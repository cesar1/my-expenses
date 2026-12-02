# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status: retired (2026-12-02)

The app is sunset and the repo is archived. **Nothing below is running.** All AWS resources were destroyed on 2026-12-02: the instance, data volume, Elastic IP, security group, IAM roles, DLM policy, every EBS snapshot, and the `infra/bootstrap` state bucket and lock table. There is no Terraform state anywhere; `terraform plan` in `infra/` would need a new backend and would propose creating everything from scratch. The Deployment, CI/CD and Infrastructure sections below are a historical record of how it ran. `prevent_destroy` was set to `false` only for the destroy run and is left `true` in the committed module.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run development server
python app.py

# Run in production
gunicorn app:app
```

Enable debug mode via environment variable (do not hardcode):
```bash
FLASK_DEBUG=true python app.py
```

```bash
# Run tests (requires venv)
python -m pytest tests/ -v
```

## Deployment (Docker, since 2026-10-17)

The app runs in Docker on an Ubuntu 26.04 / arm64 box (`i-0e043dd454adfedd5`) at the Elastic IP `32.184.38.172`. Two containers via `docker-compose.yml`: `app` (gunicorn on 5000, unpublished) and `nginx` (publishes 80, config in `deploy/nginx.docker.conf`). The app directory on the box is `/opt/my-expenses`.

`expenses.db` lives on a **separate encrypted EBS volume** (`vol-0e27d54dc4f62f922`) mounted at `/mnt/expenses-data` and bind-mounted to `/data` in the container. It is `DeleteOnTermination=false`, so terminating the instance no longer destroys the data — which is exactly what happened to the previous instance. `DB_PATH` in `app.py` is env-overridable for this reason; the local default is unchanged.

A systemd drop-in makes `docker.service` require the data-volume mount, so Docker cannot start before the volume is mounted and bind-mount an empty directory (which would make `init_db()` silently create a fresh, empty DB).

`SECRET_KEY` still comes from `/etc/my-expenses.env` (`root:docker` 0640 — the Jenkins deploy stage reads it as uid 1000, and the docker group is already root-equivalent via the socket). The footer build version comes from the `APP_VERSION` build arg, not `version.txt`.

Full as-built record, operating commands, and the outstanding items are in **`deploy/DOCKER-RESTORE.md`** — read it before touching the box.

## CI/CD (Jenkins, since 2026-10-18)

GitHub Actions is retired — `.github/workflows/deploy.yml` is deleted. Jenkins runs tests, builds, and deploys.

Jenkins lives in a container **on the app box itself**, as a separate compose project under `/opt/jenkins/` (Dockerfile, `docker-compose.yml`, `plugins.txt`, `jenkins.yaml`, `.env`). Deliberately separate from the app's compose project so restarting or breaking CI cannot disturb the running service.

- **It is published on `127.0.0.1:8080` only** and is not reachable from the Elastic IP. Reach the UI with an SSM port-forward:
  ```bash
  aws ssm start-session --target i-0e043dd454adfedd5 \
    --document-name AWS-StartPortForwardingSession \
    --parameters '{"portNumber":["8080"],"localPortNumber":["8080"]}'
  ```
  Then browse `http://localhost:8080` as `admin`; the password is in `/etc/jenkins.env` (root 0600).
- **The host docker socket is mounted**, which is root-equivalent on this host. That is the cost of letting Jenkins build images, and the reason nothing untrusted may run in this controller. `group_add` with the host docker GID (987) is what grants socket access; the GID is in `/opt/jenkins/.env`, which the compose CLI reads (`env_file` only reaches inside the container).
- **Configured by JCasC** (`/opt/jenkins/jenkins.yaml`), including the `my-expenses` pipeline job. `/var/jenkins_home` is on the unencrypted, unsnapshotted root volume, so anything configured only through the UI is lost with the box — make changes in `jenkins.yaml`, in git.
- **`/var/jenkins_home` is bind-mounted at the same path inside and outside the container.** This is required, not incidental: build contexts and bind-mount sources in the workspace are resolved by the *host* daemon, so the path must mean the same thing on both sides.
- **Triggered by SCM polling** (`H/2 * * * *`), not webhooks — a localhost-only Jenkins cannot receive them. Up to a 2-minute delay before a push is picked up.
- A 2 GB swapfile and `mem_limit: 2g` on the controller keep the JVM from getting gunicorn killed on a 3.8 GB box.

The pipeline is `Jenkinsfile` at the repo root: **Build** → **Test** → **Deploy** → **Health gate** → **Promote**.

- Tests run with `pytest` *inside the freshly built image*, so they exercise the real artifact rather than the source tree beside it. `requirements.txt` already carries pytest.
- Images are tagged `my-expenses-app:b<build>`. Only a build that passes the health gate is retagged `:latest`, so a bare `docker compose up -d` always lands on a known-good image. **Rollback:** `IMAGE_TAG=b12 docker compose -p my-expenses up -d`.
- **A build that fails or is aborted after Deploy rolls itself back** to `:latest` (`post { unsuccessful }`). A failure in Build or Test never touches the running containers. Before the first green build there is no `:latest`, so nothing is rolled back.
- The health gate polls `/healthz`, which reads SQLite. `/` and `/login` both render without touching the DB and would report healthy even with the data volume unmounted — the exact failure the gate exists to catch.
- `post { cleanup }` untags all but the newest 5 `:b<n>` images per repo, then runs `docker image prune -f`; layers otherwise accumulate on the 30 GB root volume. Prune alone frees nothing, because every build's images are tagged. Older builds than the newest 5 are no longer available as rollback targets.

## Infrastructure (Terraform)

**Rewritten and applied 2026-10-27; state matches the live Docker box.** `terraform plan` should report "No changes". Treat any plan that replaces the instance or touches a `prevent_destroy` resource as a red flag, not a routine change.

Terraform (`infra/`) owns the AWS resources the app runs on and never touches what runs on the box (containers, Jenkins, `/etc/*.env`, `expenses.db` contents). Runbook in `infra/README.md`.

- **Persistent vs disposable.** `aws_ebs_volume.data`, `aws_volume_attachment.data`, `aws_eip.app` and `aws_dlm_lifecycle_policy.daily_snapshots` carry `prevent_destroy`. `aws_instance.host` is disposable in principle — but there is no Docker-era `user_data` yet, so a replacement comes up bare and must be rebuilt by hand per `deploy/DOCKER-RESTORE.md`.
- **The instance is `aws_instance.host`, not `.app`.** The state already held the dead instance at `.app`, and Terraform will not import into an occupied address. `imports.tf` imports the live box under `.host` and drops `.app` with a `removed` block. `imports.tf` has been applied and is now a no-op; it stays as the record of why the address is `.host`.
- **`ignore_changes = [ami, user_data, ebs_block_device]`** on the instance: new Ubuntu AMIs would otherwise replace it, it was built with no user data, and the data volume is attached by a separate resource.
- **Instance and data volume are pinned to `us-west-2d`** (`var.availability_zone`). EBS volumes only attach within their AZ.
- **The root volume is unencrypted** (`encrypted = false`) because the hand-built box is; changing it forces a replacement. Nothing on it is data.
- **SSH is opt-in.** `ssh_cidr` defaults to null, which removes the port 22 rule. The operator's IP is set in `infra/terraform.tfvars`, gitignored because the repo is public; a fresh clone without it plans to close port 22.
- **DLM** snapshots every volume tagged `Project=expense-tracker` (default_tags puts it on the data volume) and keeps 7. `tags_to_add` must not include `Name` — `copy_tags` already carries it, and the duplicate key broke the policy 2026-10-18 to 10-27.
- **`infra/bootstrap/`** — one-time module with *local* state that created the S3 state bucket (versioned) and DynamoDB lock table. Already applied.
- The backend's `dynamodb_table` is deprecated in favour of `use_lockfile`; harmless warning, switching needs `terraform init -reconfigure`.

## Architecture

Single-file Flask app (`app.py`) with Jinja2 templates and a SQLite database.

- **`app.py`** — all routes, DB init, and form validation. `get_db()` opens a new SQLite connection per request using `sqlite3.Row` for dict-like row access. `init_db()` is called once at startup. All form input goes through `validate_expense_form()` before any DB write.
- **`/` is public.** Logged-out visitors get `templates/landing.html` — two read-only price tables built from constants in `app.py`: video streaming (`STREAMING_PRICES`) and music streaming (`MUSIC_PRICES`), each with a "Plans start at" card showing the lowest price on its list (`cheapest_plan()`). Both tables render through the `price_section` macro in the template. Logged-in users get their own dashboard (`index.html`). `/add`, `/edit`, and `/delete` remain `@login_required`.
- **Streaming prices are baked in, not fetched.** They are the advertised US monthly prices from each provider's own site as of `STREAMING_PRICES_AS_OF`, which the landing page prints. `scripts/refresh_streaming_prices.py` scrapes one page per provider and prints a paste-ready block covering both lists (they share the one date); it never edits `app.py`. Each plan has its own regex anchored on the plan name or checkout code, so a redesigned page fails loudly (`!!`, exit 1) instead of returning a bundle or annual price — look that plan up by hand rather than loosening the pattern. Update the date whenever the prices change.
- **`expenses.db`** — auto-generated on first run, not committed to git.
- **`templates/`** — `base.html` holds the full layout, CSS (CSS variables), and Bootstrap 5 CDN links. All other templates extend it via `{% block content %}`.

## Key conventions

- `CATEGORIES` in `app.py` is the single source of truth for allowed categories (`Housing`, `Food`, `Transport`, `Entertainment`, `Utilities`, `Other`). Templates and validation both reference it — keep them in sync.
- All form validation (required fields, positive amount, valid category, date format `YYYY-MM-DD`) is handled in `validate_expense_form()`. Add new validation there, not inline in route handlers.
- Category badge styling is driven by CSS classes named `cat-<CategoryName>` in `base.html`. Adding a new category requires a matching CSS rule.
- Delete uses `POST`, not `GET`, to prevent accidental deletion via link prefetch.
