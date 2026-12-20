# Roadmap

🇵🇱 [Wersja polska](ROADMAP.pl.md)

Status as of **20 December 2026**. Dates are targets, not promises — HBM is a one-person, after-hours project.

Legend: ✅ done and running in production on the author's homelab · 🚧 in progress · 📋 planned · 💡 idea for later

## Done — up to 1.1.8 (Nov–Dec 2026)

- ✅ Manager (FastAPI + React) in Docker, agent on each host, TLS-protected agent communication
- ✅ BorgBackup backups: whole system, home folders, container applications, individual applications
- ✅ LuckyBackup: profile discovery, job editing, schedules
- ✅ Schedules for Borg and LuckyBackup on one page; job queue
- ✅ Restore from the GUI with archive preview, safety backup before restore (PreRestore) and rollback
- ✅ Retention with a dry run
- ✅ Borg repository verification, detection of interrupted transactions and stale locks, guided repair
- ✅ Exact failure cause in job details; alerts for failed nightly backups and host restarts during a job
- ✅ Dashboard, log viewer, dark/light theme, mobile layout, PL/EN UI
- ✅ Configuration export/import

## 1.1.9 — universal image for invited testers 🚧

- ✅ Container application detection: Docker/Compose applications grouped by stack, protection status, one-click protection profile (backup + matching restore); verified with a full live backup → restore cycle
- ✅ Backups page: one month calendar for all hosts (hosts per day, failed and warning jobs), archives per day and category with restore and delete
- ✅ Dashboard: recent events expandable to every job of the last 7 days; application icons matched automatically
- 🚧 LuckyBackup reverse sync (backup disk → source): dry-run preview first, no deletions, overwritten files kept aside — in testing
- 🚧 Live LuckyBackup progress on the dashboard (transfer, charts) like for Borg jobs
- 🚧 Informed choice of backup mechanism per application (stop–copy–start, live database dump, home-folder copy, exclude). A mechanism is enabled only after a test backup and a sandbox restore test pass; on failure HBM tests and enables the next working one
- 📋 Hosts in a registry instead of hard-coded names
- 📋 Generic backup engine (one core instead of per-host layers)
- 📋 Backup targets (disks, Borg repositories) configured in the GUI, with mount checks
- 📋 UI fully translated: English, Polish, German, Spanish, French, Italian
- Distribution: private, for invited testers

## 1.1.10 — host pairing 📋

- 📋 "Add host" in the panel: one-time, short-lived token and a single agent installation command
- 📋 Per-host key pair; private keys never leave the host; revoking a host
- 📋 Agent installer for Ubuntu, Debian, Linux Mint (systemd); container agent as an option

## 1.2.0 — first public release (target: Q1 2027) 📋

- 📋 First-run wizard: admin account, main host, backup target, repository key — no manual file editing
- 📋 Image (amd64 / x86_64) published in a registry
- 📋 Tested on clean Ubuntu 24.04, Debian 12 and Linux Mint 22 machines; installation and upgrade guide
- 📋 License chosen and published

## Later 💡

- 💡 Off-site copy of Borg repositories (second machine or external disk)
- 💡 Immutable (WORM) copy: append-only Borg repository on a separate machine or S3 with Object Lock — retention handled by a trusted machine
- 💡 More application-aware database backups (PostgreSQL, MariaDB dumps)
- 💡 arm64 image — only once there is hardware to test it on
- 💡 **2.0:** Disaster Recovery — rebuilding a host from backups

Have an idea? [Open an issue](../../issues/new/choose).
