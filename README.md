# Unofficial Docker images for basalt inference engine

Currently, [the basalt engine](https://github.com/jesdga95/basalt) does not provide an official Docker image. 

This repo builds an image for it daily using Github Actions. 

One image is built for each release tag, such as `v0.12.0`.
One image is built for whatever is in the default branch, tagged as `latest`.


## Pulling

```sh
docker pull ghcr.io/mendhak/basalt:v0.12.0

docker pull ghcr.io/mendhak/basalt:latest

```

