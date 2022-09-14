# DRAFT
This is a draft intended for feedback.

## buildkit
Build it where ever you want. It stores the containers in your local machine's Docker images cache.
> "Each instruction in your Dockerfile results in a new image layer being created and added to your local image cache. That image then becomes the parent for the image created by the next instruction"

In other words, the buildkit creates several new Docker images on top of the ones it had already downloaded from Dockerhub. These new docker images are cached locally. When Isle-dc spins up it will use the container's image that matches the **repository** specified in the .env file.

The origin repository is likely going to be `demo` or `local`. Demo uses the image from Dockerhub, whereas `local` uses the locally cached docker images.

It uses Gradle and allows the user to build once or continuously build as changes are made with `./gradlew build --continuous`. See [isle-buildkit](https://github.com/Islandora-Devops/isle-buildkit) for more information.

If there is no `.env` file, copy the `sample.env` file to `.env` and modify that.

## .env file
Inside of the isle-dc directory is a "[sample.env](https://github.com/Islandora-Devops/isle-dc/blob/development/sample.env)" file. Copy it to a file named ".env" if you haven't already and change these values.
```env
REPOSITORY=local
TAG=latest
```

Now that the `.env` file, pull in these env changes. Run the `make env` if you already have a running isle-dc. Otherwise, build with `make up` or local.  
```shell
make up
```
