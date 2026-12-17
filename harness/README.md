# Paseo + OMP Harness

Runs Paseo's web UI and daemon in Docker with the Oh My Pi (`omp`) CLI installed and enabled as an agent provider. Repositories are mounted read/write from `/mnt/data/dev/projects`; Paseo and OMP state persist under `/mnt/data/dev/paseo/home`.

## One-time setup

From the repository root, run:

```bash
./harness/setup.sh
```

The script prepares persistent directories, installs `config.json` into Paseo's state directory and global agent rules into `/mnt/data/dev/paseo/home/.omp/agent/RULES.md`. It preserves existing config and rules, adding each HomePi rule only once. The sticky rules direct browser-based work to OMP's `browser` tool rather than installing Chromium and direct development web servers to port `3333`, which Compose exposes on host loopback. Start a new OMP session after setup to load the rules. The script copies your SSH `known_hosts` and sets ownership for Paseo's container user (`1000:1000`). It expects the shared GitHub key at `/mnt/data/dev/ssh/id_ed25519`; ensure that key is authorized with GitHub. To use a different source for `known_hosts`, set `KNOWN_HOSTS_SOURCE` when running the script.

`harness/.env.template` references Paseo settings in 1Password. Start from the repository root with:

```bash
sudo ops -- ./homepi.sh --start --app harness --build
```

Add `--no-cache` to rebuild all image layers and refresh packages installed by the Dockerfile:

```bash
sudo ops -- ./homepi.sh --start --app harness --build --no-cache
```

`--build` pulls the latest base image but reuses cached build layers; `--no-cache` forces those layers to run again. The image upgrades npm and installs the current Bun and OMP packages, then removes the `apt`/`apt-get` frontends from the runtime image. Add OS-level dependencies in the Dockerfile and rebuild; agents cannot use `apt-get` in sessions. npm's cache is isolated under `/tmp/npm-cache`, not persisted in the Paseo home bind mount, so root-created cache files cannot break npm when agent processes run as `paseo`. Use the `ops` command whenever starting the service. The Compose port is bound to host loopback only. For a direct local check, open `http://127.0.0.1:6767`.


## Remote access over Tailscale

In the Tailscale console, create service `svc:harness`, allow TCP port `443`, and add the appropriate tags. Set the 1Password field referenced by `PASEO_HOSTNAMES` to the host's MagicDNS name, then recreate the service. On the host, forward the TCP service to the loopback-bound Paseo port:

```bash
sudo tailscale serve --service=svc:harness --tcp=443 127.0.0.1:6767
tailscale serve status
```

Use the MagicDNS hostname and port `443` as a TCP endpoint in Paseo clients; this is not an HTTPS URL. Disable the serve rule with `tailscale serve off`.


## Agent skills

Manage skills for the OMP provider from the repository root with `scripts/agent-skills`. The harness image includes the Skills CLI, pinned to `1.9.1`; rebuild the image to change that CLI version. Installed skills are stored in the persistent `/home/paseo` volume and survive image rebuilds.

```bash
# Install for the OMP user's account:
scripts/agent-skills add -g <owner/repo>

# List globally installed skills:
scripts/agent-skills list -g
```

OMP discovers skills from its native and compatible skill directories. Check `/extensions` in OMP to confirm a skill was discovered, then use `/reload-plugins` or start a new session to load changes. Review third-party skill instructions and referenced files before enabling them.

## OMP setup and maintenance

The image installs Bun (required by OMP's CLI) and the `omp` package. It explicitly allows the install scripts for Bun, ONNX Runtime, and protobufjs because npm blocks them by default and Bun/ONNX Runtime need them to fetch their runtime binaries. Paseo's config at `/mnt/data/dev/paseo/home/.paseo/config.json` enables the OMP provider bridge. Log in to each model provider from inside the container as `paseo`, so credentials are saved in the persistent home:

```bash
# ChatGPT subscription / Codex OAuth (headless device flow):
docker compose -f harness/docker-compose.yml exec -it --user paseo paseo omp login openai-codex-device

# Other OAuth-capable providers, for example:
docker compose -f harness/docker-compose.yml exec -it --user paseo paseo omp login anthropic
docker compose -f harness/docker-compose.yml exec -it --user paseo paseo omp login github-copilot
```

For the ChatGPT device flow, open the printed URL and enter the displayed code. `openai-codex-device` saves credentials for OMP's `openai-codex` provider. This is separate from OpenAI API billing: the standard `openai` provider reads `OPENAI_API_KEY` from the container environment rather than using this OAuth flow. Add API keys to a secret source, not the repository. Do not run `omp` as root; credentials are stored in `/home/paseo/.omp/agent/agent.db` and persist across rebuilds.

View logs and stop the service with:

```bash
docker compose -f harness/docker-compose.yml logs -f paseo
./homepi.sh --stop --app harness
```

Paseo state, OMP configuration, and credentials are kept in the separate persistent home directory.
