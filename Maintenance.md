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
