### Push Container image
1. Tag container with local image.
```
docker tag [docker image name] gcr.io/[project id]/[docker image name]
```
2. Confirm tag name
```
docker images
```
3. Push into gcloud
```
gcloud docker -- push gcr.io/[project id]/[docker image name]
```
