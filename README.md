<p align="center">
  <img src="logo.svg" width="96" height="96" alt="">
</p>

<h1 align="center">Quarry Studio</h1>

<p align="center">
  A free SQL client for the Mac, for Postgres, MySQL, MariaDB, SQL Server and SQLite.<br>
  You don't need an account, there's no subscription, and you can open as many tabs as you like.
</p>

<p align="center">
  <a href="https://github.com/freerangelabs/quarry-studio-releases/releases/latest/download/Quarry-Studio-macOS.dmg"><b>Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://freerangelabs.github.io/quarry-studio-releases/">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/freerangelabs/quarry-studio-releases/releases">All releases</a>
</p>

<p align="center"><sub>Version 0.2.0 · __DMG_MB__ MB · macOS on Apple silicon (M1 or later)</sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/editor-dark.webp">
  <img src="img/editor-light.webp" alt="Quarry Studio with a Postgres connection open: the schema tree, a SQL query with autocomplete offering a column, and the result rows below.">
</picture>

<p align="center"><sub>Sample data.</sub></p>

## What it does

- Autocomplete knows your tables, columns and aliases. `⌘↵` runs the statement under the cursor, and Cancel stops it on the server.
- Results load 500 rows at a time, up to 50,000. You can sort them, copy them, or export the full result to CSV or JSON.
- You can change cells, add rows and delete rows in the grid. Each change is staged and shown as SQL, then everything commits in one transaction.
- Production connections ask before every write and always show the SQL. Read-only connections refuse writes.
- Connections can go through an SSH tunnel using your agent, a key file or a password, with TLS settings per connection. Passwords stay in the macOS Keychain.
- `⌘K` jumps to any table, connection or action. Query history is searchable, and Explain is one click away.
- Storage: browse SFTP, FTP and S3 (and S3-compatible servers such as MinIO) next to your databases, and preview CSV, JSON, PDF, images and text in place. FTPS, audio and video previews have not been tested yet.
- Quarry Boost shows a faster version of a query beside yours, with what changed and why. Quarry Sense suggests the rest of the line as you type. Both, and Ask AI, run on Claude, ChatGPT or OpenRouter. Quarry Boost has not been tested with ChatGPT or OpenRouter yet.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/preview-dark.webp">
  <img src="img/preview-light.webp" alt="Two staged changes on a production connection, with the SQL preview listing BEGIN, an INSERT, a DELETE and COMMIT, and a Commit to production button.">
</picture>

<p align="center"><sub>Two staged changes on a production connection, with the SQL that will run.</sub></p>

<table>
  <tr>
    <td width="50%"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/palette-dark.webp">
      <img src="img/palette-light.webp" alt="The ⌘K box listing refunds tables from two connections and matching actions.">
    </picture></td>
    <td width="50%"><picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/ssh-dark.webp">
      <img src="img/ssh-light.webp" alt="The connection form for a production Postgres database with Connect through SSH ticked.">
    </picture></td>
  </tr>
  <tr>
    <td><b>⌘K</b> finds any table, connection or action.</td>
    <td><b>SSH tunnels</b> reach databases behind a bastion host.</td>
  </tr>
</table>

## How it compares

|  | Quarry Studio | DataGrip | TablePlus | DBeaver Community |
|---|---|---|---|---|
| Price | **Free** | Free for non-commercial use, paid subscription for work | Free trial, licence from $99 | Free |
| Limits when free | **None** | Non-commercial use only | 2 tabs, 2 windows, 2 advanced filters | None |
| Account to start | **No** | JetBrains account | No | No |
| Download, Apple silicon | **10.6 MB** | 1,186 MB | 165 MB | 126 MB |
| Built on | **Rust and the system WebKit** | Java | Native macOS | Java (Eclipse) |
| Runs on | macOS, Apple silicon | macOS, Windows, Linux | macOS, Windows, Linux, iOS | macOS, Windows, Linux |
| Databases | Postgres, MySQL, MariaDB, SQL Server, SQLite, ClickHouse, Cassandra, MongoDB, Redis, Snowflake, BigQuery | Dozens | Dozens | Dozens |

<sub>Download sizes measured from each vendor's latest Apple silicon installer on 3 December 2026, and Quarry Studio 0.1.1 on 4 December. TablePlus limits and price from <a href="https://tableplus.com/pricing">tableplus.com/pricing</a>. DataGrip's non-commercial licence from the <a href="https://blog.jetbrains.com/datagrip/2025/10/01/datagrip-is-now-free-for-non-commercial-use/">JetBrains announcement</a>. Prices change, so check the vendor before you buy.</sub>

The other three support far more databases and run on Windows and Linux. Quarry Studio has no data import yet, and it only runs on Macs with Apple silicon.

## Opening it the first time

Quarry Studio isn't notarized by Apple yet, so macOS asks once before it opens.

1. Open the downloaded file and drag Quarry Studio into Applications.
2. Open Quarry Studio. macOS says it can't check the app. Click **Done**.
3. In System Settings, open **Privacy & Security**, scroll down and click **Open Anyway** next to Quarry Studio.

You can also run this in Terminal instead:

```sh
xattr -dr com.apple.quarantine "/Applications/Quarry Studio.app"
```

When a saved connection first opens, macOS asks whether Quarry Studio may use your Keychain. Click **Always Allow**.

## Problems and ideas

[Open an issue](https://github.com/freerangelabs/quarry-studio-releases/issues). This repository holds the release builds and the website; the source code is private.
