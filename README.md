# cycling-health

Public downloads for the `cycling-health` command-line tool.

This repository hosts release artifacts only. The published binary contains the
public CLI surface for Garmin China activity sync, Garmin activity file parsing,
and cycling health data queries.

## Install

Download the archive that matches your OS and CPU from
[Releases](https://github.com/baijian/cycling-health/releases):

- macOS Apple Silicon: `cycling-health_<version>_darwin_arm64.tar.gz`
- macOS Intel: `cycling-health_<version>_darwin_amd64.tar.gz`
- Linux x86_64: `cycling-health_<version>_linux_amd64.tar.gz`
- Linux ARM64: `cycling-health_<version>_linux_arm64.tar.gz`
- Windows x86_64: `cycling-health_<version>_windows_amd64.tar.gz`

For macOS or Linux:

```bash
tar -xzf cycling-health_<version>_<os>_<arch>.tar.gz
chmod +x cycling-health_<version>_<os>_<arch>/cycling-health
```

Move the extracted binary to a directory on your `PATH` if you want to run it
from anywhere.

For Windows, extract the archive and run `cycling-health.exe`.

## Verify

Each release includes `checksums.txt`.

```bash
shasum -a 256 -c checksums.txt
```

On Linux, `sha256sum -c checksums.txt` can also be used.

## Usage

```bash
cycling-health version
cycling-health doctor --output json
cycling-health garmin --help
```

Garmin data query commands use Garmin China data. Garmin Global login state is
kept only for syncing activities from China to Global.
