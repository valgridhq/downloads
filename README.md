# Valgrid downloads

Release binaries for [Valgrid](https://valgrid.io), managed DNS for internal
networks. Every file is on the
[Releases](https://github.com/valgridhq/downloads/releases) page.

| Program | What it does | Platforms | Release tags |
|---------|--------------|-----------|--------------|
| `vg` | Manages your zones, records and agents from the command line | macOS, Linux, Windows | `vX.Y.Z` |
| `valgrid-agent` | Keeps your own DNS servers in sync with Valgrid | Linux, Windows | `valgrid-agent-vX.Y.Z` |

All builds come for x86-64 (`amd64`) and ARM64 (`arm64`). The two programs have
separate version numbers.

## Install vg

With [Homebrew](https://brew.sh) on macOS or Linux:

```sh
brew install valgridhq/tap/vg
```

Or download the current version:

```sh
os=$(uname -s | tr A-Z a-z)
arch=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
curl -fsSLo vg "https://app.valgrid.io/downloads/vg/$os/$arch"
chmod +x vg
sudo mv vg /usr/local/bin/
```

On Windows, in PowerShell:

```powershell
Invoke-WebRequest https://app.valgrid.io/downloads/vg/windows/amd64 -OutFile vg.exe
```

Then run `vg login`. See the [vg guide](https://docs.valgrid.io/vg/).

## Install the agent

Follow the [deployment guide](https://docs.valgrid.io/deployment/) for your DNS
server. The agent is also available as a container image,
`ghcr.io/valgridhq/valgrid-agent`. The
[release notes](https://docs.valgrid.io/agent-releases/) list what changed in
each version.

## Verify a download

Each release has a `checksums.txt` with SHA-256 checksums. Download it from the
same release, next to the file under its original name, and run:

```sh
sha256sum --check --ignore-missing checksums.txt
```

On macOS, use `shasum -a 256` in place of `sha256sum`.

## Help

Read the [documentation](https://docs.valgrid.io) or write to
[hello@valgrid.io](mailto:hello@valgrid.io).
