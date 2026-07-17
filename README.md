# jsontek — releases

Prebuilt **jsontek** binaries by [SávA:tek](https://savatek.net). This repository is
a **release channel only** — no source lives here; jsontek's source stays local.
Each release attaches a single static Linux x86-64 binary and its `.sha256`.

- **Download:** grab the latest `.tar.gz` from [Releases](../../releases).
- **What it is:** a terminal (TUI) JSON table viewer — snapshot-testing for OpenAPI
  and Swagger APIs. Docs and the change reel live at **https://savatek.net**.
- **Run:**
  ```sh
  tar -xzf jsontek-<version>-x86_64-unknown-linux-musl.tar.gz
  ./jsontek --help
  ```
- **Verify:** `sha256sum -c jsontek-<version>-x86_64-unknown-linux-musl.tar.gz.sha256`
- **Versioning:** `year.build` (e.g. `2026.7`).

Built static against musl, so one artifact runs on any x86-64 Linux regardless of
host glibc. No installer, no signing — just download, verify the checksum, run.
