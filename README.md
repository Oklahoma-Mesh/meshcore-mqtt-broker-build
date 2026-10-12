# meshcore-mqtt-broker-build

Builds images of [michaelhart/meshcore-mqtt-broker](https://github.com/michaelhart/meshcore-mqtt-broker)
(the Tulsa Mesh MQTT broker, `mqtt.tulsa-mesh.com`) for the k3s cluster. Upstream publishes no image.

- `.forgejo/workflows/build.yml` runs daily (and on demand). If upstream `main` has a new commit it builds
  it with `docker/Dockerfile` (upstream has none) and pushes `git.witgaming.net/tyler/meshcore-mqtt-broker:<commit UTC yyyymmddHHMMSS>-<sha7>`.
- Needs the repo (or user) Actions secret `REGISTRY_TOKEN` (Forgejo token with package write).
- Deploys need approval: Flux commits the new tag to branch `updates/meshcore-mqtt-broker` in `tyler/kubes`
  and emails; merge it to deploy. Details: `kubes/docs/apps/tulsa-mesh.md`.
