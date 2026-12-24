# meshcore-mqtt-broker-build

Builds container images of [michaelhart/meshcore-mqtt-broker](https://github.com/michaelhart/meshcore-mqtt-broker)
for the Oklahoma Mesh MQTT broker (`mqtt.oklahomamesh.org`, also reachable as `mqtt.tulsa-mesh.com`). Upstream
publishes no image.

- `.github/workflows/build.yml` runs daily (and on demand). It builds upstream `main` with
  `docker/Dockerfile` (upstream has none) and `patches/*.patch` applied, and pushes
  `ghcr.io/oklahoma-mesh/meshcore-mqtt-broker:<UTC yyyymmddHHMMSS>-<upstream sha7>`, the timestamp being the
  later of upstream's commit and this repo's (so a change here builds a newer tag). It skips a tag that
  already exists. Pull requests build the image without pushing it.
- `patches/0001-audience-list.patch`: `AUTH_EXPECTED_AUDIENCE` takes a comma-separated list, so one broker
  accepts observers signed for `mqtt.tulsa-mesh.com` and `mqtt.oklahomamesh.org`. A single value works as
  before. Candidate for an upstream PR; drop the patch if upstream takes it. A patch that stops applying
  fails the build, so nothing unpatched is pushed.
- `patches/0002-allow-neighbors.patch`: publishers may publish to `meshcore/{IATA}/{KEY}/neighbors`.
  Since the December 2026 rework upstream refuses every subtopic outside its list and ends the session,
  which disconnects observers that send neighbor reports (openHop repeaters do) on every report, and
  CoreScope stops receiving the reports. Drop the patch if upstream adds the subtopic.
- Blocking observers needs no patch any more: since December 2026 upstream reads a blocklist file
  (`BLOCKLIST_PATH`, default `/data/blocklist.txt`, one public key, address or range per line). The
  `BLOCKED_PUBLIC_KEYS` setting from the old `0002` patch is gone, and images from this build ignore it.
- `docker/Dockerfile` compiles the broker and runs upstream's tests during the build, so a failing test
  stops the image from being pushed.
- A new image is not deployed automatically: the production broker moves to a new tag only after a
  maintainer approves it.

## Licence

MIT, see [LICENSE](LICENSE). Copyright © 2026 Oklahoma Mesh. This covers the build recipe and patches in this
repository; the broker itself is michaelhart/meshcore-mqtt-broker, under its own MIT licence.
