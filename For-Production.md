Anything developers should be mindful of in a production environment. [Security tips](/Islandora-Devops/isle-dc/wiki/Security-Tips) for production has its own section. Feel free to add any info that might be useful.

## Volumes 💾
Docker volumes are easily destroyed and can be done mistakenly. Assume this will eventually happen. Map any persistent data to named volumes through "Bind Mounts". Not all containers may have this setup and enabled so check it and make the necessary changes.

## Dockerfile
- Check out [Gotchas in Writing Dockerfile](https://kimh.github.io/blog/en/docker/gotchas-in-writing-dockerfile-en)
- And this on [Docker – Data Volumes and Data Containers](https://droidrant.com/docker-data-volumes/)