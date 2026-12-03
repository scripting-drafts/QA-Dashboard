# QA Dashboard

**A desktop interface for QA Sentinels, with official platform support currently limited to Ubuntu.**

QA Dashboard is an Electron application that provides a graphical interface to the local [QA Sentinels](https://github.com/scripting-drafts/QA-Sentinels) engine. It presents Sentinel status, database results, ticket workflow and live logs in separate application windows.

QA Dashboard is a frontend, not the monitoring engine. Host inspection, evidence collection, finding correlation, database maintenance and ticket generation are performed by QA Sentinels and its `qa` command-line interface.

Malware Scan and SIEM are not modules of this application. QA SIEM is a separate project.

![QA Dashboard overview](docs/screenshots/overview.png)

## Platform support

**Official support is currently provided only for the Ubuntu releases listed below.**

| Distribution | Codename | Support status |
| --- | --- | --- |
| Ubuntu 22.04 LTS | Jammy | Supported |
| Ubuntu 24.04 LTS | Noble | Supported |
| Ubuntu 26.04 LTS | Resolute | Supported |
| Ubuntu 26.10 | Stonking | Untested preview; not supported |

The support scope does not currently include Debian, other Linux distributions or derivatives, Windows, or macOS. Build definitions or test artifacts for other operating systems do not imply a supported release or a support commitment.

The current Ubuntu APT package declares the `amd64` architecture.

## Features

### Dashboard overview

The main window provides entry points and summary information for:

- **QA Sentinels** — monitoring status and operational overview.
- **Database** — read-only access to the Sentinel database.
- **Ticket workflow** — current tickets grouped by workflow state.

### QA Sentinels overview

The Sentinels window presents the status grid and provides access to the ticket workflow, logs, rules register and documentation.

Status is refreshed automatically every 10 seconds while an overview window is open. The Dashboard uses the Sentinel scheduler when one is installed. It starts a fallback cycle timer only when neither the system systemd timer nor the user cron schedule is detected. The default fallback interval is 10 minutes.

There is no manual cycle button.

### Database

The Database window is a read-only SQL interface to the QA Sentinels SQLite database, `sentinels.db`.

It includes:

- A database table browser with row counts and column names.
- Search across finding fields.
- Severity, status and time filters.
- Sortable result columns and a row-detail view.
- Configurable result limits from 100 to 10,000 rows.
- A base view of findings and category-based queries.
- An optional SQL editor accepting one read-only `SELECT`, `WITH` or `EXPLAIN` statement per run.

The renderer does not open the database file. It passes query requests to the `qa` command. The QA Sentinels engine is responsible for enforcing read-only query rules and result limits.

![Database window](docs/screenshots/database.png)

### Tickets

The Tickets view reads the ticket directories maintained by QA Sentinels and groups entries into four workflow buckets:

- `raise`
- `raised`
- `rejected`
- `standby`

You can refresh the ticket lists, open the ticket directory and open individual ticket entries.

![Ticket workflow](docs/screenshots/tickets.png)

### Logs

The Logs window displays the live output of the Sentinel log stream. It follows new entries while the Dashboard is running and provides text search within the displayed log output.

### Settings

The Settings window manages the Dashboard's connection to QA Sentinels and the supported Sentinel settings, including:

- Path to the `qa` executable.
- QA Sentinels workspace location.
- Fallback cycle interval.
- Cycle cadence and evidence-retention settings.
- Optional reporter identity.

The Dashboard stores its own configuration separately from the QA Sentinels workspace.

## Architecture

The application is divided into four main layers:

| Layer | Responsibility |
| --- | --- |
| Electron main process | Application lifecycle, windows, IPC and child-process management |
| Backend | Configuration, executable discovery, fixed command arguments and output streaming |
| Preload bridges | Restricted APIs exposed to renderer processes through Electron's context bridge |
| Renderer | Dashboard, Database, Sentinels, Tickets, Logs and Settings interfaces |

The Dashboard invokes a defined set of QA Sentinels operations, including status, cycle, findings, logs and query. It does not expose a general-purpose shell or accept arbitrary command strings.

### QA Sentinels integration

The Dashboard locates the Sentinel executable and workspace using the saved configuration, environment variables or conventional installation paths.

Supported overrides:

| Setting | Purpose |
| --- | --- |
| `sentinelsBin` | Explicit path to the `qa` executable |
| `sentinelsRoot` | QA Sentinels workspace directory |
| `QA_SENTINELS_BIN` | Environment override for the executable |
| `QA_SENTINELS_ROOT` | Environment override for the workspace |

Automatic workspace discovery checks common locations, including:

- `~/QA-Sentinels`
- `~/Quality-Assurance-Sentinels`
- `/opt/QA-Sentinels`
- `/opt/Quality-Assurance-Sentinels`

The Dashboard does not replace the Sentinel scheduler. An installed systemd timer or user cron schedule remains responsible for routine collection. The Dashboard's in-process cycle timer is only a fallback when no Sentinel scheduler is detected.

## Requirements

For a supported Ubuntu installation:

- A supported Ubuntu release listed in the platform support table.
- A graphical desktop session.
- QA Sentinels installed and its `qa` command available for the Dashboard to display operational data.

The Ubuntu APT package bundles Electron. Node.js and npm are needed when running or installing from source, not for a normal APT installation.

QA Dashboard and QA Sentinels are separate packages. The Dashboard recommends the Sentinel engine, but the engine does not depend on the Dashboard.

## Installation on Ubuntu

QA Dashboard and QA Sentinels are published through separate Launchpad PPAs.

Add both archives and update the package index:

~~~bash
sudo add-apt-repository ppa:toomanypatterns/qa-sentinels
sudo add-apt-repository ppa:toomanypatterns/qa-dashboard
sudo apt update
~~~

Install the engine and graphical interface:

~~~bash
sudo apt install qa-sentinels qa-dashboard
~~~

To install only the engine:

~~~bash
sudo apt install qa-sentinels
~~~

To install the Dashboard without automatically installing its recommended engine package:

~~~bash
sudo apt install --no-install-recommends qa-dashboard
~~~

A Dashboard-only installation can open the interface, but it will not have Sentinel data to display until QA Sentinels is installed and configured.

Ubuntu package publication and release procedures are documented in [docs/PPA.md](docs/PPA.md). Details of the signed APT repository setup are available in [docs/APT-REPO.md](docs/APT-REPO.md).

## Installation from source

Source installation is intended for development and for users working on a supported Ubuntu system.

Requirements:

- Node.js and npm.
- The QA Sentinels engine if the application is expected to display live data.

Clone the repository and install its dependencies:

~~~bash
git clone https://github.com/scripting-drafts/QA-Dashboard.git
cd QA-Dashboard
npm ci
~~~

Start the application:

~~~bash
npm start
~~~

To install the application under the default user-local prefix:

~~~bash
./install.sh
~~~

The source installer uses `~/.local` by default. Set `PREFIX` to select another installation prefix:

~~~bash
PREFIX="$HOME/.local" ./install.sh
~~~

The installer creates desktop launchers, installs application assets and documentation, and configures the GNOME theme-aware launcher integration.

To uninstall a source installation:

~~~bash
./uninstall.sh
~~~

Consult the installer and uninstaller scripts before using a custom prefix or changing an existing installation.

## Running the application

When running from the repository:

~~~bash
npm start
npm start -- --module=overview
npm start -- --module=sen-overview
npm start -- --module=sentinels
npm start -- --module=tickets
npm start -- --module=logs
~~~

The installed command accepts the same module arguments:

~~~bash
qa-dashboard
qa-dashboard --module=sentinels
qa-dashboard --module=sen-overview
qa-dashboard --module=tickets
qa-dashboard --module=logs
~~~

Supported module names:

| Module | Window |
| --- | --- |
| `overview` | Main Dashboard |
| `sen-overview` | QA Sentinels overview |
| `sentinels` | Database |
| `tickets` | Tickets |
| `findings` | Alias for Tickets |
| `logs` | Live logs |

Windows are independent, and launching another module focuses the corresponding existing window where possible.

## Configuration and data

The Dashboard configuration is stored at:

~~~text
~/.config/qa-dashboard/config.json
~~~

When `XDG_CONFIG_HOME` is set, the file is stored under:

~~~text
$XDG_CONFIG_HOME/qa-dashboard/config.json
~~~

The configuration directory is created with restricted permissions and the configuration file is written with mode `0600`.

QA Sentinels maintains its own workspace, database, logs, evidence and ticket data. The Dashboard reads those resources through the Sentinel command-line interface and its ticket-file access layer; it does not take ownership of the engine's collection or retention lifecycle.

See [docs/PRIVACY.md](docs/PRIVACY.md) for further information about local data handling.

## Security

The Electron renderer processes run with:

- Node.js integration disabled.
- Context isolation enabled.
- Chromium sandboxing enabled.

The preload scripts expose a limited API through Electron's context bridge. External processes are invoked using fixed executable paths and argument arrays rather than shell command strings. The renderer cannot directly access the Sentinel database.

Database queries are passed to QA Sentinels, where read-only query enforcement and row limits are applied.

For security reporting, see [SECURITY.md](SECURITY.md).

## Development and tests

Install JavaScript dependencies:

~~~bash
make deps
~~~

Run the Dashboard's Node.js tests:

~~~bash
npm test
~~~

Run the broader repository test and consistency checks:

~~~bash
make test
~~~

The broader target includes Dashboard tests, tooling tests, vendored QA Sentinels tests, generated contract checks, vendor revision validation and rules-document checks.

The CI workflow currently uses Node.js 24 and runs on Ubuntu GitHub-hosted runners.

## Project structure

~~~text
QA-Dashboard/
├── assets/                 # Application artwork and icons
├── contracts/              # Generated capability, finding and version contracts
├── debian/                 # Ubuntu package definitions
├── docs/                   # Architecture, rules, release and privacy documentation
├── electron/               # Main process, backend and preload bridges
├── gnome-extension/        # GNOME launcher appearance integration
├── renderer/               # Dashboard and module interfaces
├── scripts/                # Build and release scripts
├── sentinels/              # Vendored QA Sentinels source
├── tests/                  # Dashboard tests
├── tools/                  # Repository and contract tooling
├── install.sh
├── uninstall.sh
├── Makefile
├── package.json
└── README.md
~~~

QA Sentinels is vendored in this repository for coordinated development and validation. Ubuntu installations continue to use the separately published `qa-sentinels` package.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [QA Sentinels rule register](docs/RULES.md)
- [Privacy and data handling](docs/PRIVACY.md)
- [Porting notes](docs/PORTING.md) — informational only; not a statement of platform support
- [Ubuntu PPA instructions](docs/PPA.md)
- [APT repository setup](docs/APT-REPO.md)
- [Downloads](docs/DOWNLOADS.md)
- [Contributing](CONTRIBUTING.md)
- [Third-party notices](THIRD-PARTY-NOTICES.md)

## Version and license

The application version is maintained in `package.json`. The current repository version is **0.5.17**.

Lead Developer: Gerard Sala  
GitHub: https://github.com/scripting-drafts  
LinkedIn: https://www.linkedin.com/in/gerard-sala/

QA Dashboard is released under the MIT License. See [LICENSE](LICENSE) and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
