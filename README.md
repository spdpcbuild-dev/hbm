# HomeLab Backup Manager (HBM)

**A web panel that runs, schedules, verifies and restores BorgBackup and LuckyBackup backups across your homelab — including the containers you run.**

🇵🇱 [Wersja polska](README.pl.md) · 🗺️ [Roadmap](ROADMAP.md) · ☕ [Buy me a coffee](https://buymeacoffee.com/spdpc)

> **Status: in active development, not yet released.** The code is developed in a private repository and tested daily on the author's own homelab (two x86_64 hosts). This repository will receive the first public, installable release — the target is **Q1 2027**. Until then it holds the project goals, the roadmap and the place for your feedback.

![HomeLab Backup Manager dashboard](docs/screenshots/dashboard.png)

*Dashboard (dark theme, English UI). Screenshot from the current development build with demo data.*

---

## Why

Backups in a homelab usually end up as a pile of shell scripts and cron jobs: hard to see whether last night's run worked, harder to restore one application without breaking another. HBM puts all of it behind one panel — with the backup and the restore of each application treated as one pair, tested together.

## What already works

Built since mid-November 2026, running in production on the author's homelab:

- **Full backup coverage with BorgBackup** — whole system, home folders and container applications, plus LuckyBackup sync jobs. Run on demand or on schedules managed in the panel.
- **Container application detection** — a new Docker / Compose application appears in the panel automatically; one click gives it a protection profile: a backup mechanism paired with the matching restore mechanism.
- **Restore from the GUI** — pick an archive, preview it, restore one application. A safety backup of the current state is made first, and the restore can be rolled back.
- **Backups page** — one month calendar for all hosts: which hosts were backed up each day, how many jobs failed or finished with a warning; click a day to see the system, home and container archives kept by retention, restore or delete them.
- **Retention** with a dry run before anything is pruned.
- **Repository health** — Borg repository verification, detection of interrupted transactions and stale locks, with guided repair.
- **Readable failures** — the exact cause of a failed job (Borg and engine output) in the job details; alerts for failed nightly backups and host restarts during a job.
- **Multi-host** — a manager in Docker plus a lightweight agent on each host; TLS-protected agent communication.
- Dashboard with recent events (10 newest, or every job of the last 7 days), application icons fetched automatically.
- Dark and light theme, mobile layout; interface in six languages: English, Polish, German, Spanish, French, Italian (language chosen in Settings → Configuration).

## Being built now (next releases)

- **Universal image** — no host names baked in; hosts, backup targets and repositories configured in the GUI.
- **Host pairing** — add a machine from the panel: one-time token + one installation command for the agent.
- **Informed choice of backup mechanism** — pick any mechanism for an application; it is enabled only after a test backup *and* a sandbox restore test pass. If it fails, HBM tests the next mechanism and enables the first one that works.
- **LuckyBackup reverse sync** — copy files back from the backup disk to the source: mandatory dry-run preview, nothing is deleted, overwritten files are kept aside. In testing.
- **Live LuckyBackup progress on the dashboard** — transfer and charts like for Borg jobs, for scheduled, test and reverse runs.
- **User roles** — administrator, operator (runs backups and checks, no production restore or deletion), observer (read-only); permissions enforced by the server, refusals recorded in the audit log. The panel assigns roles and hides actions a role cannot use.
- **Sign-in with GitHub** — an administrator sets up the GitHub OAuth App in the panel (My account → OAuth / GitHub); each user can link their account. The secret is never shown, and HBM does not have to be reachable from the internet.
- **Borg repository passphrase and key** — an administrator can view them in Settings → Backup targets after re-entering the HBM password; the data is sealed on the host, disappears after 60 s and never reaches the database or logs.
- **Restore test** — HBM restores a sample of files from an archive to a separate folder on the backup disk, checks and removes them; after a manual backup, for chosen schedules or on demand. Result in Repository health and on the dashboard.
- **Error explanations** — on a failed job: what happened, how it affects the backup and what to do.

See the full [ROADMAP](ROADMAP.md).

## Planned platform

- Manager: Docker image (amd64 / x86_64)
- Hosts: Ubuntu, Debian, Linux Mint (systemd agent; container agent as an option)
- Backup engine: BorgBackup (existing Borg encryption, no extra layer); LuckyBackup optional

## Feedback

Ideas, questions and use cases are welcome — open an [issue](../../issues/new/choose). Once test builds are available, bug reports from real homelabs will be the most valuable help.

## Support the project

HBM is built after hours by one person. If you find it useful, you can [buy me a coffee](https://buymeacoffee.com/spdpc) ☕ — donations go directly into development: AI coding tools, and an extra mini-PC to test installations on clean machines.

## License

The license will be chosen before the first public release. Until then, all rights are reserved by the author.
