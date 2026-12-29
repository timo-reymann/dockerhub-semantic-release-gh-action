dockerhub-semantic-release-gh-action
===

<p align="center">
	<img width="300" src="https://avatars.githubusercontent.com/u/54465427?v=4">
</p>

[![Standard Readme Style](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
[![LICENSE](https://img.shields.io/github/license/timo-reymann/dockerhub-semantic-release-gh-action)](https://github.com/timo-reymann/dockerhub-semantic-release-gh-action/blob/main/LICENSE)

<p align="center">
    Utilize semantic-release and publish images to docker hub automatically
</p>

## Usage

```yaml
name: Continuous build and release docker image
on:
  push:
    branches:
      - master
      - main
permissions:
  contents: write
jobs:
  main:
    steps:
      - runs-on: ubuntu-latest
        uses: timo-reymann/dockerhub-semantic-release-gh-action@v6
        with:
          image: user/imagename
          dockerhub_username: ${{ secrets.DOCKERHUB_USERNAME }}
          dockerhub_token: ${{ secrets.DOCKERHUB_TOKEN }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

## Required for usage

- docker hub account
- Dockerfile is present in root folder
- Token for pushing and updating the repo on docker hub

## Image compression

Pushed images use [zstd](https://jkroepke.de/2026/11/smaller-container-images-with-zstd/) layer compression (level 9) by default.
Compared to gzip this produces roughly 10-20% smaller images and decompresses several times faster on pull.
All layers, including the ones from the base image, are re-compressed and published with OCI media types.

Pulling zstd images requires Docker Engine >= 23.0, containerd >= 1.5, or a current Podman/CRI-O.
Older clients, scanners or tools that unpack layers and lack zstd support will fail to pull the image.
To keep the previous behaviour, switch back to gzip:

```yaml
        with:
          compression: gzip
          compression_level: "6"
```

| Input | Default | Description |
| --- | --- | --- |
| `compression` | `zstd` | `zstd`, `gzip`, `estargz` or `uncompressed` |
| `compression_level` | `9` | zstd `0-22` (levels above 10 map to BuildKit's best mode), gzip `0-9` |

## Published tags

For a release `3.2.1` on `main` the action pushes these tags:

- `3`
- `3.2`
- `3.2.1`
- `latest`
- `edge`

The version tag keeps the full version text. A prerelease such as `3.2.1-beta.1` publishes `3`, `3.2`, `3.2.1-beta.1`, `latest` and `edge`.

| Run | Pushed tags |
| --- | --- |
| Release on `main` or `master` | `3`, `3.2`, `3.2.1`, `latest`, `edge` |
| Release on another branch | `3`, `3.2`, `3.2.1`, `latest` |
| No release on `main` or `master` | `edge` |
| No release on another branch | none (local `snapshot` build check only) |

## License
This project is licensed under the terms of the [LICENSE](./LICENSE) file.
