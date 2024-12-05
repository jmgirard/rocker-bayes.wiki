## Setup

```
# Authenticate for GHCR
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin
```

```
# Set version number
VERSION="4.4.2"
```

## Build on Windows for linux/amd64

```
# Build and push to dockerhub.io
docker build -f bayes_$VERSION.Dockerfile -t jmgirard/rocker-bayes:$VERSION-amd64 .
docker push jmgirard/rocker-bayes:$VERSION-amd64
```

```
# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:$VERSION-amd64 ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64
docker push ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64
```

## Build on Mac (Apple Silicon) for linux/arm64

```
# Build and push to dockerhub.io
docker buildx build --platform linux/arm64 --load -f bayes_$VERSION.Dockerfile -t jmgirard/rocker-bayes:$VERSION-arm64 .
docker push jmgirard/rocker-bayes:$VERSION-arm64
```

```
# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:$VERSION-arm64 ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64
docker push ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64
```

## Create multi-architecture manifest list

```
# Create and push multiarchitecture manifest list for dockerhub.io
docker manifest create jmgirard/rocker-bayes:$VERSION jmgirard/rocker-bayes:$VERSION-amd64 jmgirard/rocker-bayes:$VERSION-arm64
docker manifest annotate jmgirard/rocker-bayes:$VERSION jmgirard/rocker-bayes:$VERSION-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:$VERSION jmgirard/rocker-bayes:$VERSION-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:$VERSION
docker manifest create jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:$VERSION-amd64 jmgirard/rocker-bayes:$VERSION-arm64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:$VERSION-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:$VERSION-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:latest
```

```
# Create and push multiarchitecture manifest list for ghcr.io
docker manifest create ghcr.io/jmgirard/rocker-bayes:$VERSION ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64 ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:$VERSION ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:$VERSION ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:$VERSION
docker manifest create ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64 ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:$VERSION-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:$VERSION-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:latest
```
