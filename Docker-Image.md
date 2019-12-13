To push the front-end to our [Docker Hub public repository](https://hub.docker.com/repository/docker/onchealthit/lantern-front-end), run:

```
docker build -t <image name> .
docker tag <image name> onchealthit/lantern-front-end
docker push onchealthit/lantern-front-end
```

You can also combine steps one and two by running:
```
docker build -t onchealthit/lantern-front-end .
```