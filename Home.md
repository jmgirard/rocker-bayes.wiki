## Setup

```powershell
# Authenticate for GHCR
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin
```

## Build on Windows for linux/amd64

```powershell
# Set version number
$VER="noble"

# Build and push to dockerhub.io
docker build --no-cache -f bayes_${VER}.Dockerfile -t jmgirard/rocker-bayes:${VER}-amd64 .
docker push jmgirard/rocker-bayes:${VER}-amd64

# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:${VER}-amd64 ghcr.io/jmgirard/rocker-bayes:${VER}-amd64
docker push ghcr.io/jmgirard/rocker-bayes:${VER}-amd64
```

## Build on Mac (Apple Silicon) for linux/arm64

```sh
# Set version number
VER="noble"

# Build and push to dockerhub.io
docker buildx build --platform linux/arm64 --load --no-cache -f bayes_${VER}.Dockerfile -t jmgirard/rocker-bayes:${VER}-arm64 .
docker push jmgirard/rocker-bayes:${VER}-arm64

# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:${VER}-arm64 ghcr.io/jmgirard/rocker-bayes:${VER}-arm64
docker push ghcr.io/jmgirard/rocker-bayes:${VER}-arm64
```

## Create multi-architecture manifest list

```powershell
# Create and push multiarchitecture manifest list for dockerhub.io
docker manifest rm jmgirard/rocker-bayes:${VER}
docker manifest create jmgirard/rocker-bayes:${VER} jmgirard/rocker-bayes:${VER}-amd64 jmgirard/rocker-bayes:${VER}-arm64
docker manifest annotate jmgirard/rocker-bayes:${VER} jmgirard/rocker-bayes:${VER}-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:${VER} jmgirard/rocker-bayes:${VER}-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:${VER}
docker manifest rm jmgirard/rocker-bayes:latest
docker manifest create jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:${VER}-amd64 jmgirard/rocker-bayes:${VER}-arm64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:${VER}-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:${VER}-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:latest
```

```powershell
# Create and push multiarchitecture manifest list for ghcr.io
docker manifest rm ghcr.io/jmgirard/rocker-bayes:${VER}
docker manifest create ghcr.io/jmgirard/rocker-bayes:${VER} ghcr.io/jmgirard/rocker-bayes:${VER}-amd64 ghcr.io/jmgirard/rocker-bayes:${VER}-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:${VER} ghcr.io/jmgirard/rocker-bayes:${VER}-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:${VER} ghcr.io/jmgirard/rocker-bayes:${VER}-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:${VER}
docker manifest rm ghcr.io/jmgirard/rocker-bayes:latest
docker manifest create ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:${VER}-amd64 ghcr.io/jmgirard/rocker-bayes:${VER}-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:${VER}-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:${VER}-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:latest
```
