# docker-forgejo-runner

Deploy a Forgejo Runner with a dedicated Docker-in-Docker (DinD) daemon.
Use one shared Compose file and one Komodo Stack per host. Registration,
credentials and host-specific Forgejo scheduling labels remain in each runner's
local data directory.

## Runner labels

| Forgejo label | Mini PC | Non-mini PC |
| --- | --- | --- |
| `ubuntu-latest` | Yes | Yes |
| `ubuntu-26.04` | Yes | Yes |
| `mini-pc` | Yes | No |
| `non-mini-pc` | No | Yes |
| `docker-build` | Yes | No |

The examples use the explicit `ghcr.io/catthehacker/ubuntu:act-26.04` tag
rather than the mutable `act-latest` release alias. The label
`ubuntu-latest` is retained for existing workflows.

## Configure each host

1. Identify the existing runner data path and Compose project name:

   ```sh
   docker inspect runner --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Source}}{{end}}{{end}}'
   docker inspect runner --format '{{index .Config.Labels "com.docker.compose.project"}}'
   ```

2. Back up the data directory and ensure the runner has no jobs in progress.
   The directory must exist, be accessible by the configured UID/GID, and contain
   the registered runner's `runner-config.yml` and any required registration
   files. For a new runner, register it before starting the daemon.
3. Merge the appropriate fragment into the existing local config:
   - [Mini PC / Docker builds](examples/runner-config-mini-pc.yml)
   - [Non-mini PC / regular workflows](examples/runner-config-non-mini-pc.yml)

   Do **not** replace the registered config with the fragment. Preserve cache,
   connection and authentication settings, and merge any unrelated environment
   variables or container options. If `server.connections.<name>.labels` is
   defined, update it to the matching label set as well (connection-specific
   labels override the global list). Never commit the live config or tokens.
4. If changing a non-mini PC from a previous Docker build configuration, remove
   the job-level `DOCKER_HOST` from `runner.envs` and the DinD host-gateway
   option. Keep the runner container's Compose `DOCKER_HOST` unchanged.

## Komodo setup

Create a Stack for each server (e.g. `forgejo-runner-turk` and a different
`forgejo-runner-<hostname>` for every mini PC).

| Setting | Value |
| --- | --- |
| Source | Git repository |
| Git provider | github.com |
| Repository | dannytsang/docker-forgejo-runner |
| Branch | main |
| Run directory | Empty |
| Compose file | compose.yml |
| Project name | Existing Compose project name when importing |
| Auto pull | Enabled |
| Auto update | Disabled initially |
| Poll for updates | Enabled |
| Destroy before deploy | Disabled |

Paste the values from [.env.example](.env.example) into the Stack's Environment
section. Set `RUNNER_DATA_DIR` to the actual absolute host path from step 1,
and set the UID/GID to match its ownership. The path is now required explicitly
rather than inferred from the deploying user's HOME. Compose refuses to create
a missing directory, avoiding an accidental empty registration mount.

Komodo identifies an existing deployment using its Compose project name.
Match that name when importing; the existing fixed container names are retained
for migration. If migrating a host with a different runner architecture, inspect
and plan the migration before deploying this stack. Do not run a duplicate
runner with the same registration or destroy the existing project's volumes.

For manual Compose deployments, set the same environment variables (for example,
copy `.env.example` locally to `.env` and edit the path).

## Verify

Migrate one mini PC first. Verify the runner is online in Forgejo and the labels
are visible, then use `runs-on: docker-build` in a Docker build workflow.
Add a temporary `docker version` check; it should return both client and server
information. Run existing ordinary and Renovate workflows on
`ubuntu-latest`. Roll out to the other mini PCs and migrate the non-mini PC
separately after confirming compatibility.

## Security and maintenance

- The runner connects to its DinD service via TCP 2375 on the Compose network.
  The port is unauthenticated: do not publish it or attach untrusted containers
  to that network. No host Docker socket is mounted.
- Mini PC jobs can reach the nested daemon via the configured job environment
  and host-gateway mapping. This is a runner-wide setting, not an access-control
  policy enforced by a label. Only allow trusted workflows on these runners.
  DinD is privileged and is not a complete isolation boundary.
- Keep capacity at one per DinD daemon: jobs sharing a daemon can interact with
  each other's containers and artifacts. Do not share a daemon between runners.
- No permanent DinD image cache is configured here; image/build-cache retention
  depends on the existing container/volume lifecycle. Set up a persistent cache
  and cleanup policy separately if needed.
- Review and pin the Docker image version via `DIND_IMAGE_TAG` when ready.
  Never delete registration data or run global Docker cleanup on a live host.

References: [Forgejo Docker access guide](https://forgejo.org/docs/v16.0/admin/actions/docker-access/),
[Forgejo runner configuration](https://forgejo.org/docs/latest/admin/actions/configuration/),
[Komodo Compose deployment](https://komo.do/docs/deploy/compose),
[Ubuntu runner images](https://github.com/catthehacker/docker_images/pkgs/container/ubuntu).
