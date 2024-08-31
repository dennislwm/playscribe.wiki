# Schedule a pipeline to build Docker image

1. Edit the `.github/workflows/dockerhub.yml` file.

```diff
on:
  push:
    branches: [ main ]
    paths: [ Dockerfile, .github/workflows/dockerhub.yml ]
+ schedule: [ cron:  '1 0 * * 5' ]  # At 01:00 on Friday
```

2. Run the `git` add, commit and push to update the file in GitHub repository.

3. If the CD pipeline fails, you may receive a notification based on your [settings](https://github.com/settings/notifications).

# Pushing a container image to `ghcr.io`

1. Navigate to your GitHub account > Create a new personal access [token](https://github.com/settings/tokens/new?scopes=write:packages).
  - `read:packages`: scope to download container images and read their metadata.
  - `write:packages`: scope to download and upload container images, and read and write their metadata.
  - `delete:packages`: scope to delete container images.

2. Save your token as an environment variable.

```sh
export GHCR_PAT=<your-token>
```

3. Open a shell terminal, and enter the command below to login.

```sh
echo $GHCR_PAT | docker login ghcr.io -u <username> --password-stdin
```

4. Add a new tag to your local container image, i.e. `docker tag <image> ghcr.io/<username>/<image>:<tag>`.

```sh
docker tag playscribe:latest ghcr.io/<username>/playscribe:arm64-v1.4.0
```

5. Push the container image to the remote registry.

```sh
docker push ghcr.io/<username>/playscribe:arm64-v1.4.0
```

6. Verify that your image has been pushed to the remote [registry](https://github.com/users/dennislwm/packages/container/package/playscribe).