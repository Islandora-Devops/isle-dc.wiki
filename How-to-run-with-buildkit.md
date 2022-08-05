## buildkit
Build it where ever you want. It stores the containers in your Docker images cache.

If there is no `.env` file, copy the `sample.env` file to `.env` and modify that.

## .env file
Replace these values in your `.env` file.
```env
REPOSITORY=local
TAG=latest
```

Now that the `.env` file, pull in these env changes. Run the `make env` if you already have a running isle-dc. Otherwise build with make up or local.  
```shell
make up
```
