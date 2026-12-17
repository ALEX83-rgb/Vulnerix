
<p align="center">
  <img width="700" height="259" alt="Vulnerix" src="https://github.com/user-attachments/assets/e6b414d0-b73f-45f0-b40c-54922559d0f9" />
</p>

# What is Vulnerix?

Vulnerix is an open-source vulnerability intelligence and reporting platform. It matches your tech stack against NVD CVEs and CERT-In advisories and tells you, by email and on a dashboard, which of your products and versions are affected.

Open source gave us the foundation. This is our way of giving back, built for Indian MSMEs.
* Maps your tech stack against NVD and CERT-In advisories
* Dashboard and email alerts for MSMEs and MSSPs
* Free, open source, community driven

Version: **2.0.1**. What changed: [CHANGELOG.md](CHANGELOG.md).

---

# Install

One installer for Linux and Windows. It asks 7 questions at the start (more only if you set up mail now) and then does everything else on its own.

**You run 3 things:** unzip, start the installer, sign up in the web app. Nothing else is manual.

## Before you start

| You need | Linux server | Windows PC |
|---|---|---|
| Operating system | Ubuntu 22.04+ or Debian 12+ | Windows 10 / 11 |
| Docker | Docker Engine + Compose plugin | Docker Desktop (running) |
| Git | `apt install git` | Git for Windows |
| Python 3.8+ | `apt install python3 python3-venv` | python.org installer, tick "Add python.exe to PATH" |
| Hardware | 4 GB RAM, 20 GB free disk | same |
| Database | Postgres 17 (comes with Supabase v0.7.2, nothing to install) | same |
| **NVD API key** | **required** | **required** |

**NVD API key is required.** Without it no CVE is downloaded and nothing is ever matched. It is free: request it at https://nvd.nist.gov/developers/request-an-api-key. The key arrives by email within a few minutes. The installer checks the key with NVD; a wrong key is asked again.

**The first CVE download takes time.** After the install finishes, the first download of CVEs runs in the background for about **15-45 minutes** (more years = longer; NVD can also be slow). You can log in and add your tech stack meanwhile. Matches appear when the download is done.

Ports used: **8080** (web app), **8000** and **8443** (API), **5433** (database, this machine only). Press Enter to use them; if one is taken by another program the installer says so and asks for another port.

## Linux

```bash
sudo mkdir -p /opt/vulnerix && cd /opt/vulnerix
sudo unzip /path/to/Vulnerix-v2.0.1.zip       # creates /opt/vulnerix/Vulnerix
cd Vulnerix
sudo bash install.sh
```

## Windows (PowerShell)

Start Docker Desktop first and wait until it shows "Engine running". Then in PowerShell:

```powershell
mkdir C:\Vulnerix ; cd C:\Vulnerix
Expand-Archive C:\path\to\Vulnerix-v2.0.1.zip -DestinationPath C:\Vulnerix   # creates C:\Vulnerix\Vulnerix
cd C:\Vulnerix\Vulnerix
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

## What the installer asks

All questions come at the start. After the last answer the install runs on its own (10-20 minutes) and you can walk away.

| # | Question | Press Enter for | Other answers |
|---|---|---|---|
| 1 | Web app port | 8080 | any free port number |
| 2 | API port | 8000 | any free port number |
| 3 | Web address users will open | this machine on the network, e.g. `http://192.168.1.10:8080` | `L` = this computer only (`http://localhost:8080`), or a full address like `https://vulnerix.yourcompany.com` |
| 4 | Admin email | set it later | the email that becomes admin when it signs up |
| 5 | NVD API key | **cannot be skipped** (checked with NVD) | |
| 6 | First CVE year | two years back | 2019 up to this year; the installer shows the size and time first |
| 7 | Set up email now? | No | Yes: the mail questions follow (see Email) |

First CVE download, rough size and time (shown by the installer for your choice):

| From | CVEs | Disk | Time |
|---|---|---|---|
| this year only | ~100,000 | ~410 MB | ~10 min |
| two years back (default) | ~190,000 | ~770 MB | ~20 min |
| 2019 | ~300,000 | ~1.2 GB | ~30+ min |

Older years can be added later (see "Common changes").

Every answer is checked on the spot: a wrong value (text instead of a number, an address without `http://`, a bad email, a year out of range, a port in use) is refused and asked again. Mail logins are tested immediately. The installer stops only on a real problem (Docker not running, invalid NVD key you do not want to re-enter) and tells you what to fix. Run it again after fixing; finished steps are skipped and saved settings are offered as defaults.

## Mail questions (only if you answered Yes to question 7)

| # | Question | Press Enter for |
|---|---|---|
| 8 | Which mail service: 1 Gmail, 2 Microsoft 365 Graph, 3 Microsoft 365 SMTP, 4 other SMTP, 5 no mail | 5 (no mail) |
| 9 | Sender email address | - |
| 10 | Where contact-form / demo-request mails go | the sender address |
| 11 | Sender name shown in mails | Vulnerix |
| 12+ | Gmail / SMTP: host, port, username, password. Graph: tenant ID, client ID, client secret | host and port are pre-filled for Gmail and Microsoft 365 |
| last | Ask new users to confirm their email? | Yes |

Before the mail questions the installer shows what to prepare for the chosen service (see Email below). The login is tested right away.

## What the installer does (after the questions)

| Step | What happens | Time |
|---|---|---|
| 1 | Checks Docker, Docker Compose, Git, Python | seconds |
| 2 | The questions above | your time |
| 3 | Downloads Supabase self-hosted (tag `self-hosted/v0.7.2`) next to the Vulnerix folder | 1 min |
| 4 | Creates new secrets for Supabase (never the public demo keys) and writes the Supabase `.env` | seconds |
| 5 | Starts Supabase (database, API, auth, functions) and waits until it is healthy | 2-5 min |
| 6 | Writes the Vulnerix `.env`, creates a Python environment (`.venv`) and installs the packages | 1 min |
| 7 | Creates the database tables (`setup_db.py`) and saves the admin email | seconds |
| 8 | Deploys the edge functions | seconds |
| 9 | Builds and starts the web app | 2-5 min |
| 10 | Schedules the jobs (cron on Linux, Task Scheduler on Windows) | seconds |
| 11 | Mail: saves the settings, restarts mail services, sends a test mail (if chosen) | seconds |
| 12 | Starts the first CVE download in the background and runs `check_install.py` | download runs on |

At the end it prints the web address, how to become admin, where the progress log is, and the two settings files.

If anything stops the installer, it prints `[STOP]` with what to fix. Fix it and run the same command again.

## After the install

1. Open the web address. Sign up with the admin email. That user becomes admin automatically (only the first admin; once an admin exists nobody else gets admin this way). Sign up right after the install.
   If you skipped the admin email: set `ADMIN_EMAIL` in the app `.env`, then run Linux `sudo .venv/bin/python setup_db.py --admin-only`, Windows `.venv\Scripts\python setup_db.py --admin-only`.
2. Go to **Tech Stack** and add your products, for example vendor `fortinet`, product `fortios`, version `7.2.8`.
3. Check the install any time:
   - Linux: `sudo .venv/bin/python check_install.py`
   - Windows: `.venv\Scripts\python check_install.py`

Without mail, new users are confirmed automatically and no alert / password-reset mail is sent.

---

# Email (now or later)

Run the mail setup any time. It asks a few questions, saves the values, restarts the two mail services and sends a test mail.

- Linux: `cd /opt/vulnerix/Vulnerix && sudo python3 configure_mail.py`
- Windows: `cd C:\Vulnerix\Vulnerix ; python configure_mail.py`

What you need before choosing:

| Choice | Prepare first | The installer asks |
|---|---|---|
| 1 Gmail | 2-Step Verification ON (myaccount.google.com/security), then an App Password at myaccount.google.com/apppasswords (16 characters; the normal Gmail password does not work). About 500 mails/day. | sender Gmail address, App Password |
| 2 Microsoft 365 - Graph (recommended) | A licensed sender mailbox. Azure portal > App registrations > New registration > API permissions > Microsoft Graph > **Application** permission **Mail.Send** > **Grant admin consent**. Certificates & secrets > New client secret (copy the VALUE). | sender mailbox, Directory (tenant) ID, Application (client) ID, client secret |
| 3 Microsoft 365 SMTP | Microsoft 365 admin center > Users > mailbox > Mail > Manage email apps > **Authenticated SMTP** ON. Security defaults / MFA may block it; then use Graph. | sender, password (server smtp.office365.com:587 is pre-filled) |
| 4 Other SMTP | host, port (587 or 465), username, password from your provider | the same |
| 5 No mail | nothing | nothing |

The login (SMTP) or the app registration (Graph) is tested right away; if it fails you can re-enter the values or continue without mail. At the end a test mail goes to the contact address.

The values are stored in the **Supabase .env** file (see the table below), block `SMTP_*`, `SMTP_FROM_EMAIL`, `CONTACT_TO`, `MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`. Run `configure_mail.py` again to change them; you never need to edit the file by hand.

Mail is used for: password reset, signup confirmation, vulnerability alerts and digests, contact form and demo requests (they go to `CONTACT_TO`).

---

# Where things are

| What | Linux | Windows |
|---|---|---|
| Vulnerix app | `/opt/vulnerix/Vulnerix` | `C:\Vulnerix\Vulnerix` |
| Supabase (database, API, auth) | `/opt/vulnerix/supabase/docker` | `C:\Vulnerix\supabase\docker` |
| App settings (NVD key, admin email, URLs) | `/opt/vulnerix/Vulnerix/.env` | `C:\Vulnerix\Vulnerix\.env` |
| Supabase settings (keys, passwords, mail) | `/opt/vulnerix/supabase/docker/.env` | `C:\Vulnerix\supabase\docker\.env` |
| Logs | `/opt/vulnerix/Vulnerix/logs/` | `C:\Vulnerix\Vulnerix\logs\` |
| First download progress | `logs/initial_load.log` | `logs\initial_load.log` |

The two `.env` files hold passwords and keys. Do not share them and never commit them to git.

Supabase Studio (database admin UI): the API address (e.g. `http://<server>:8000`), user `supabase`, password `DASHBOARD_PASSWORD` from the Supabase `.env`.

---

# Scheduled jobs

| Job | When | What it does |
|---|---|---|
| Scheduler | every 5 minutes | sends due digest mails, re-matches tech stacks on the users' refresh schedule, applies the fetch times from Admin settings |
| NVD daily | once a day (default 20:30 IST) | downloads new and changed CVEs, refreshes the learned product names |
| CERT-In daily | once a day (default 19:30 IST) | downloads new CERT-In advisories |

**Change the NVD / CERT-In time in Admin > Settings**, not in cron / Task Scheduler. The scheduler rewrites those two entries every 5 minutes from the Admin settings, so hand edits come back. Times are IST; the scheduler converts them to this machine's time zone.

**Linux (cron, user root).** See: `sudo crontab -l`. Edit: `sudo crontab -e`. The installer adds:
```
*/5 * * * * cd /opt/vulnerix/Vulnerix && umask 077 && bash global_scheduler.sh >> logs/scheduler.log 2>&1
<min> <hour> * * * cd /opt/vulnerix/Vulnerix && umask 077 && .venv/bin/python daily_cert_extract.py >> logs/cert_daily.log 2>&1
<min> <hour> * * * cd /opt/vulnerix/Vulnerix && umask 077 && .venv/bin/python daily_nvd_extract.py >> logs/nvd_daily.log 2>&1
```

**Windows (Task Scheduler).** Open Task Scheduler > Task Scheduler Library > folder **Vulnerix**: `Scheduler`, `NVD daily`, `CERT-IN daily`. They run while the Windows user who installed is logged in (Docker Desktop needs that too). Each runs a small file in `C:\Vulnerix\Vulnerix\tools\` (`run_scheduler.cmd`, `run_nvd_daily.cmd`, `run_cert_daily.cmd`).

---

# Common changes

| I want to... | Do this |
|---|---|
| Add or change mail | run `configure_mail.py` (see Email) |
| Change / add an admin | set `ADMIN_EMAIL` in the app `.env`, then `setup_db.py --admin-only` |
| Change the server IP / web address | run the installer again and give the new address. The API address (`VITE_SUPABASE_URL`) is written into the web app when it is BUILT, so changing it in `.env` alone does nothing; the installer (or `fe_build_deploy.sh`) rebuilds the web app |
| Change the NVD key | edit `NVD_API_KEY` in the app `.env` |
| Rebuild only the web app | Linux `sudo bash fe_build_deploy.sh`; Windows: run `.\install.ps1` again (it keeps your settings and rebuilds) |
| Re-deploy the edge functions | Linux `sudo bash deploy-functions.sh`, Windows `.\deploy-functions.ps1` |
| Load older CVE years | set `NVD_START_YEAR` in the app `.env`, then run Linux `sudo .venv/bin/python nvd_fetcher.py`, Windows `.venv\Scripts\python nvd_fetcher.py` |

---

# Upgrade from v2.0

1. Back up the database first:
   - Linux: `docker exec supabase-db pg_dump -U postgres -d postgres -Fc > /root/vulnerix_before_2.0.1.dump`
   - Windows: `docker exec supabase-db pg_dump -U postgres -d postgres -Fc -f /tmp/before.dump ; docker cp supabase-db:/tmp/before.dump C:\Vulnerix\vulnerix_before_2.0.1.dump`
2. Unzip v2.0.1 over a copy of your Vulnerix folder (keep your `.env`). Note: v2.0 installs on Postgres 15 keep working; a fresh v2.0.1 install uses Postgres 17 (Supabase v0.7.2).
3. If your Supabase folder is not `../supabase/docker` next to the Vulnerix folder (v2.0 used `Supabase/docker`), tell the installer where it is: Linux `sudo SUPABASE_DOCKER_DIR=/path/to/Supabase/docker bash install.sh`, Windows `$env:SUPABASE_DOCKER_DIR="C:\path\to\Supabase\docker"` before `.\install.ps1`.
4. If you added a `db` port mapping to the Supabase `docker-compose.yml` by hand, remove it (the bundled `docker-compose.override.yml` publishes the database on `127.0.0.1:5433`).
5. Run the installer. It keeps your existing Supabase keys and `.env` values, applies the new database migrations (older ones are recognised as already applied) and redeploys the functions.
6. If your Supabase `.env` still has the public demo keys (`iss=supabase-demo`), the installer stops: those keys let anyone take over the database. Rotate them first.

---

# Security notes

- The installer always creates new secrets. Never use the Supabase demo keys or the example passwords.
- The database port is published on `127.0.0.1` only. The connection pooler is off (Vulnerix does not use it).
- Internet-facing servers: put the web app and API behind HTTPS (reverse proxy), block `/pg/` and `/auth/v1/admin` at the proxy, open only 80/443 in the firewall, use SSH keys only.
- Signup is open by default. Turn it off in the Supabase `.env` (`DISABLE_SIGNUP=true`) once your users exist, or keep email confirmation on.
- The contact form can only send to `CONTACT_TO`; logged-in users can only mail themselves and the addresses in their own tech stack.

---

# How matching works

- **CPE first.** NVD's CPE data (vendor:product + version ranges) is used where it exists.
- **CVEs without CPE.** Since April 2026 NVD adds CPE only to some CVEs. For the rest Vulnerix uses NVD's "Affected Products" block (data from the CVE's source), with the same version checks.
- **When both disagree**, the CVE source's own data wins (it is often the vendor); data from a third party loses to CPE.
- **Product names are learned automatically** from CVEs that have both kinds of data (for example `n8n-io / n8n` = `n8n:n8n`, `Splunk / Splunk Enterprise` = `splunk:splunk`). No manual alias list. Refreshed with every NVD download.
- **CERT-In** advisories are shown only when their CVEs are confirmed by NVD for your product and version.
- **Tech stack names:** use the NVD spelling (lower case, `_` for spaces), for example `php` / `php`, `grafana` / `grafana`, `fortinet` / `fortios`. Leading and trailing spaces are removed automatically.

---

# Troubleshooting

| Problem | Fix |
|---|---|
| "port ... already used" | another program uses it; stop it or pass `--web-port` / `--api-port` |
| First start: "supabase-db is unhealthy" | normal on the very first start; the installer waits and starts again |
| Login / signup hangs | on hosts with a company DNS search domain; the bundled compose override sets `dns_search: .` on Kong. Restart: `docker compose up -d kong` in the Supabase folder |
| No mail arrives | run `configure_mail.py` again; check spam; `docker logs supabase-edge-functions` |
| Advisories empty | first download still running (`logs/initial_load.log`), or the tech stack names do not match NVD spelling |
| Admin panel not visible | run `setup_db.py --admin-only` after signing up with `ADMIN_EMAIL` |
| Edge function errors on a small machine | give Docker at least 4 GB RAM |

---

# Architecture

```
NVD API ----> nvd_fetcher.py / daily_nvd_extract.py ---> nvd_cves (+ learned product names)
CERT-In ----> daily_cert_extract.py / cert_in_past_data_extract.py ---> cert_in_cves
                                                   |
Web app (React) --> tech_stack --> cve-engine (edge function) --> tech_stack_results --> Dashboard / Advisories
                                                   |
                   global_scheduler (cron / Task Scheduler) --> send-notifications --> mail (Graph or SMTP)
```

Project layout:
```
Vulnerix/
  install.py, install.sh, install.ps1   installer (Linux / Windows)
  configure_mail.py                     mail setup, any time
  check_install.py                      install check (PASS / WARN / FAIL)
  setup_db.py                           database migrations + admin step
  global_scheduler.sh / .ps1            5-minute scheduler (Linux / Windows)
  nvd_fetcher.py, daily_nvd_extract.py  NVD download (first / daily)
  cert_in_*.py, daily_cert_extract.py   CERT-In download
  deploy/docker-compose.override.yml    Vulnerix additions to the Supabase compose
  supabase/migrations/                  database schema
  supabase/functions/                   edge functions (cve-engine, send-email, send-auth-email, send-notifications, ai-remediation, delete-user, splunk-advisories)
  src/                                  web app (React)
  tools/                                installer helpers and Windows task files
```

# Uninstall

In the Supabase folder: `docker compose down` (add `-v` and delete `volumes/db/data` to remove all data). Remove the web app: `docker rm -f vulnerix-frontend`. Remove the scheduled jobs (`sudo crontab -e` on Linux, Task Scheduler folder "Vulnerix" on Windows). Then delete the folders.
