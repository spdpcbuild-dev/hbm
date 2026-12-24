# Roadmap

🇵🇱 [Wersja polska](ROADMAP.pl.md)

Status as of **23 December 2026**. Dates are targets, not promises — HBM is a one-person, after-hours project.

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
- ✅ Basic configuration export/import (full installation export planned in 1.1.9)

## 1.1.9 — functional completion and testing (January 2027) 🚧

- ✅ Container application detection: Docker/Compose applications grouped by stack, protection status, one-click protection profile (backup + matching restore); verified with a full live backup → restore cycle
- ✅ Backups page: one month calendar for all hosts (hosts per day, failed and warning jobs), archives per day and category with restore and delete
- ✅ Dashboard: recent events expandable to every job of the last 7 days; application icons matched automatically
- 🚧 LuckyBackup reverse sync (backup disk → source): dry-run preview first, no deletions, overwritten files kept aside — in testing
- 🚧 Live LuckyBackup progress on the dashboard (transfer, charts) like for Borg jobs
- 🚧 Informed choice of backup mechanism per application (stop–copy–start, live database dump, home-folder copy, exclude). A mechanism is enabled only after a test backup and a sandbox restore test pass; on failure HBM tests and enables the next working one
- 📋 Hosts in a registry instead of hard-coded names
- 📋 Generic backup engine (one core instead of per-host layers)
- 📋 Backup targets (disks, Borg repositories) configured in the GUI, with mount checks
- ✅ Interface in six languages: English, Polish, German, Spanish, French, Italian; language chosen in Settings → Configuration (server messages stay in English by design)
- ✅ Sign-in with GitHub (OAuth) set up in the panel by an administrator: Client ID and secret entered in My account → OAuth / GitHub, the secret never goes back to the browser or into logs; HBM does not have to be reachable from the internet
- 📋 Per-host local and SMB backup targets, configurable paths and securely stored credentials; dedicated HBM account recommended.
- 📋 Complete HOME restore (selected folder or full HOME with safety backup), archive retention locks and sizes, profiles and reporting.
- ✅ Restore test: a sample of files from the archive is restored to a separate folder on the backup disk, compared with the archive listing, read in full and removed; after a manual backup, per schedule (off by default) or on demand; result in Repository health and on the dashboard. Production data is not changed.
- 🚧 Starting the restored container application in an isolated network (second part of the restore test).
- ✅ Error explanations: a "What happened" box on failed jobs (cause, effect on the backup, what to do) for the 22 most common failures; unrecognised messages are labelled as such. Full technical logs in the administrator panel.
- ✅ Retention in the calendar: yearly copies and host / category exceptions described under the calendar.
- ✅ Roles: administrator, operator (backups and checks, no production restore, deletion or configuration), observer (read-only); permissions enforced by the server, the panel hides pages and buttons a role cannot use, refusals recorded in the audit log.
- ✅ Section search in the header with the Ctrl+K shortcut
- 📋 Borg append-only protection with individual host credentials, separation of backup and retention privileges, safeguards against unauthorized archive deletion. Not full WORM; protection for local disks and ordinary SMB shares is limited.
- 📋 Full encrypted configuration export/import after reinstallation, preserving history, settings and agent associations.
- ✅ "About HBM" page (account menu): version and recent changes, project origins, capabilities and honest limitations (e.g. append-only is not WORM), thanks with licences and links to [BorgBackup](https://github.com/borgbackup/borg), [LuckyBackup](https://luckybackup.sourceforge.net/) and rsync, a short author note, a link to this repository.
- ✅ Borg repository passphrase and key view for administrators (Settings → Backup targets): HBM password re-check, data sealed on the host for the manager and collected once, auto-hide after 60 s, audit entry without the values.
- 📋 Regression testing, stability fixes and automatic publication of verified releases with release notes.
- Existing BorgBackup and LuckyBackup engines and the one-manager, per-host agent architecture remain. Target: up to 10 hosts. **No universal image in 1.1.9.**

## 1.2.0 — universal image, host pairing and beta testing, then first public release (target: Q1 2027) 📋

- 📋 "Add host" in the panel: one-time, short-lived token and a single agent installation command
- 📋 Per-host key pair; private keys never leave the host; revoking a host
- 📋 Agent installer for Ubuntu, Debian, Linux Mint and compatible Debian-based systems including OpenMediaVault (systemd); container agent as an option


- 📋 First-run wizard: admin account, main host, backup target, repository key — no manual file editing
- 📋 Universal amd64/x86_64 image: invited beta testers and manager/agent installation guides first, stable registry publication only after validation. Recruit testers via LinkedIn and other communities.
- 📋 Tested on clean Ubuntu 24.04, Debian 12 and Linux Mint 22 machines; installation and upgrade guide
- 📋 License chosen and published

## Later 💡

- 💡 Off-site copy of Borg repositories (second machine or external disk)
- 💡 Full immutable (WORM) copy: e.g. storage with Object Lock or an equivalent solution, distinct from limited append-only protection planned for 1.1.9.
- 💡 More application-aware database backups (PostgreSQL, MariaDB dumps)
- 💡 arm64 image — only once there is hardware to test it on
- 💡 **2.0:** Disaster Recovery — rebuilding a host from backups

Have an idea? [Open an issue](../../issues/new/choose).
