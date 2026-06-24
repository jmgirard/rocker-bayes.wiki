# Build Instructions

This is just a reminder/convenience for the developer.

## Step 0: Enable Multi-arch Builder (once per machine)

```
docker buildx create --use
```

## Step 1: Build for amd64 and arm64 (once per version)

```
docker buildx build --no-cache --platform linux/amd64,linux/arm64 -f noble.Dockerfile -t jmgirard/rocker-bayes:latest -t jmgirard/rocker-bayes:noble --push .
docker buildx build --no-cache --platform linux/amd64,linux/arm64 -f resolute.Dockerfile -t jmgirard/rocker-bayes:resolute --push .
```
