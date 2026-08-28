# Screenplay GitHub Action

Runs [Screenplay](https://adam-k-ali.github.io/DWM/) YAML client scenarios on GitHub Actions: installs `xvfb` on Linux, executes `./gradlew runScreenplayTests`, and uploads `build/screenplay/`.

This action does **not** install a JDK. Set up Java 25 first.

## Usage

```yaml
name: Screenplay

on:
  pull_request:
  push:
    branches: [main]

jobs:
  screenplay:
    runs-on: ubuntu-latest
    timeout-minutes: 60
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "25"
      - uses: gradle/actions/setup-gradle@v4
      - uses: adam-k-ali/screenplay-action@v1
```

### Inputs

| Input | Default | Description |
| --- | --- | --- |
| `working-directory` | `.` | Directory that contains `gradlew` |
| `timeout` | `120` | Passed as `-PscreenplayTimeout` |
| `extra-args` | _(empty)_ | Extra Gradle arguments |
| `artifact-name` | `screenplay-results` | Uploaded artifact name |

Does not compare screenshot baselines. Point `-PscreenplayBaselinesDir` via `extra-args` if you want that later.

## Expanded workflow (no action)

If you cannot depend on this repository:

```yaml
- uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: "25"
- uses: gradle/actions/setup-gradle@v4
- run: |
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
      xvfb libgl1-mesa-dri libgl1 libasound2t64 \
      libx11-6 libxext6 libxrender1 libxtst6 libxi6
    chmod +x ./gradlew
    ./gradlew runScreenplayTests -PscreenplayDisplay=xvfb -PscreenplayTimeout=120
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: screenplay-results
    path: build/screenplay/
    if-no-files-found: ignore
```
