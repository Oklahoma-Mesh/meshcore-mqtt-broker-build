# meshcore-mqtt-broker-build

Builds images of [michaelhart/meshcore-mqtt-broker](https://github.com/michaelhart/meshcore-mqtt-broker)
(the Tulsa Mesh MQTT broker, `mqtt.tulsa-mesh.com`) for the k3s cluster. Upstream publishes no image.

- `.forgejo/workflows/build.yml` runs daily (and on demand). It builds upstream `main` with
  `docker/Dockerfile` (upstream has none) and `patches/*.patch` applied, and pushes
  `git.witgaming.net/tyler/meshcore-mqtt-broker:<UTC yyyymmddHHMMSS>-<upstream sha7>`, the timestamp being the later of
  upstream's commit and this repo's (so a change here builds a newer tag). It skips a tag that already exists.
- `patches/0001-audience-list.patch`: `AUTH_EXPECTED_AUDIENCE` takes a comma-separated list, so one broker
  accepts observers signed for `mqtt.tulsa-mesh.com` and `mqtt.oklahomamesh.org`. A single value works as
  before. Candidate for an upstream PR; drop the patch if upstream takes it. A patch that stops applying
  fails the build, so nothing unpatched is pushed.
- Needs the repo (or user) Actions secret `REGISTRY_TOKEN` (Forgejo token with package write).
- Deploys need approval: Flux commits the new tag to branch `updates/approval` in `tyler/kubes`
  and emails; merge it to deploy. Details: `kubes/docs/apps/tulsa-mesh.md`.
