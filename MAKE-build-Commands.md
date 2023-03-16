# The important make commands to "build" isle-dc
⭐ These breakdowns are subject to change. These are accurate as of March 16, 2023. ⭐

| MAKE commands 	| Description                                                                                	|
|---------------	|--------------------------------------------------------------------------------------------	|
| demo          	| Make a local site from the install-profile and TODO then add demo content                  	|
| local         	| Make a local site with codebase directory bind mounted, modeled after sandbox.islandora.ca 	|
| up            	| Brings up the containers or builds demo if no containers were found.                       	|
| starter       	| Make a local site with codebase directory bind mounted, using starter site.                	|
| starter_dev   	| Make a local site with codebase directory bind mounted, using cloned starter site.         	|

✍ **Note** Note that some of these simply build upon another command.

---

### demo
```shell
make demo
```
❗ This one is likely to soon change to the equivalent of `starter_dev`. The community is moving away from defaults and install profiles (previous methods of deploying Islandora 2.x).

1. Runs `make local`
1. Runs `make demo_content`
1. Runs a command that displays a URL to set the admin password in the UI.


### local
```shell
make local
```

1. Downloads the defaults certs
1. Generates the docker-compose.yml file
1. Fetches the docker images specified in the docker-compose.yml file using the container image release tag set in the `.env` file
1. Creates the `codebase/` directory if it doesn't exist.
1. Clones it down from github.com/islandora-devops/islandora-sandbox
1. Sets the file permissions needed for Drupal to run for the codebase directory.
1. Starts the containers
1. Run `composer install` from within the Drupal container.
1. Updates the settings.php file
1. Installs the Islandora Install profile (islandora_install_profile_demo).
1. Installs the Migrate tools
1. Hydrate the site. See "[Hydrate](/Islandora-Devops/isle-dc/wiki/MAKE-build-Commands/_edit#hydrate)" below. 
1. Creates the directory for the configs to be exporter/imported (/var/www/drupal/config/sync) and sets the permissions.
1. Creates the Home page from demo-data/homepage.json
1. Sets a page for browse-collections/ in the same manner.
1. Runs a command that displays a URL to set the admin password in the UI.

### up
```shell
make up
```



### starter
```shell
make starter
```

### starter_dev
```shell
make starter_dev 
```

## Definitions

### Hydrate
Hydrating a Drupal docker container refers to the process of initializing the container with the necessary data and settings to run a Drupal site. This typically involves:

Setting up the database: The container needs to be configured to connect to a database, either by using an existing database or by creating a new one.

Copying Drupal files: The container needs to have the necessary Drupal files, including the core code and any custom modules, themes, or libraries.

Configuring Drupal settings: The container needs to be configured with the necessary settings to run a Drupal site, including site name, site email, default language, and other site-specific settings.

Importing data: If you're migrating an existing Drupal site to a container, you may need to import the existing data into the container.

Hydrating a Drupal docker container is typically done when creating a new container or when updating an existing container with new data or settings. This ensures that the container is properly configured and ready to run a Drupal site.

⛔❌⭐🖐🛑🤫❗❓☝