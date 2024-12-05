## Authenticate for GHCR

```
echo <github-personal-access-token> | docker login ghcr.io -u <github-username> --password-stdin
```

## Build on Windows for linux/amd64

```
# Build and push to dockerhub.io
docker build -f bayes_4.4.2.Dockerfile -t jmgirard/rocker-bayes:4.4.2-amd64 .
docker push jmgirard/rocker-bayes:4.4.2-amd64

# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:4.4.2-amd64 ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64
docker push ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64
```

## Build on Mac (Apple Silicon) for linux/arm64

```
# Build and push to dockerhub.io
docker buildx build --platform linux/arm64 --load -f bayes_4.4.2.Dockerfile -t jmgirard/rocker-bayes:4.4.2-arm64 .
docker push jmgirard/rocker-bayes:4.4.2-arm64

# Retag and push to ghcr.io
docker tag jmgirard/rocker-bayes:4.4.2-arm64 ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64
docker push ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64
```

## Create multi-architecture manifest list

```
# Create and push multiarchitecture manifest list for dockerhub.io
docker manifest create jmgirard/rocker-bayes:4.4.2 jmgirard/rocker-bayes:4.4.2-amd64 jmgirard/rocker-bayes:4.4.2-arm64
docker manifest annotate jmgirard/rocker-bayes:4.4.2 jmgirard/rocker-bayes:4.4.2-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:4.4.2 jmgirard/rocker-bayes:4.4.2-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:4.4.2
docker manifest create jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:4.4.2-amd64 jmgirard/rocker-bayes:4.4.2-arm64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:4.4.2-amd64 --arch amd64
docker manifest annotate jmgirard/rocker-bayes:latest jmgirard/rocker-bayes:4.4.2-arm64 --arch arm64
docker manifest push jmgirard/rocker-bayes:latest

# Create and push multiarchitecture manifest list for ghcr.io
docker manifest create ghcr.io/jmgirard/rocker-bayes:4.4.2 ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64 ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:4.4.2 ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:4.4.2 ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:4.4.2
docker manifest create ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64 ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:4.4.2-amd64 --arch amd64
docker manifest annotate ghcr.io/jmgirard/rocker-bayes:latest ghcr.io/jmgirard/rocker-bayes:4.4.2-arm64 --arch arm64
docker manifest push ghcr.io/jmgirard/rocker-bayes:latest
```
