# The important make commands to "build" isle-dc

| MAKE commands 	| Description                                                                                	|
|---------------	|--------------------------------------------------------------------------------------------	|
| demo          	| Make a local site from the install-profile and TODO then add demo content                  	|
| local         	| Make a local site with codebase directory bind mounted, modeled after sandbox.islandora.ca 	|
| up            	| Brings up the containers or builds demo if no containers were found.                       	|
| starter       	| Make a local site with codebase directory bind mounted, using starter site.                	|
| starter_dev   	| Make a local site with codebase directory bind mounted, using cloned starter site.         	|

✍ **Note** Note that some of these simply build upon another command.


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

1. $(MAKE) download-default-certs ENVIRONMENT=local
1. $(MAKE) -B docker-compose.yml ENVIRONMENT=local
1. $(MAKE) pull ENVIRONMENT=local
1. mkdir -p $(CURDIR)/codebase
1. if [ -z "$$(ls -A $(QUOTED_CURDIR)/codebase)" ]; then \
1. docker container run --rm -v $(CURDIR)/codebase:/home/root $(REPOSITORY)/nginx:$(TAG) with-contenv bash -lc 'git clone -b main https://github.com/islandora-devops/islandora-sandbox /tmp/codebase; mv /tmp/codebase/* /home/root;'; \
1. $(MAKE) set-files-owner SRC=$(CURDIR)/codebase ENVIRONMENT=local
1. docker-compose up -d --remove-orphans
1. docker-compose exec -T drupal with-contenv bash -lc 'composer install; chown -R nginx:nginx .'
1. $(MAKE) remove_standard_profile_references_from_config drupal-database update-settings-php ENVIRONMENT=local
1. docker-compose exec -T drupal with-contenv bash -lc "drush si -y islandora_install_profile_demo --account-pass $(shell cat secrets/live/DRUPAL_DEFAULT_ACCOUNT_PASSWORD)"
1. $(MAKE) delete-shortcut-entities && docker-compose exec -T drupal with-contenv bash -lc "drush pm:un -y shortcut"
1. docker-compose exec -T drupal with-contenv bash -lc "drush en -y migrate_tools"
1. $(MAKE) hydrate ENVIRONMENT=local
1. -docker-compose exec -T drupal with-contenv bash -lc 'mkdir -p /var/www/drupal/config/sync && chmod -R 775 /var/www/drupal/config/sync'
1. #docker-compose exec -T drupal with-contenv bash -lc 'chown -R `id -u`:nginx /var/www/drupal'
1. #docker-compose exec -T drupal with-contenv bash -lc 'drush migrate:rollback islandora_defaults_tags,islandora_tags'
1. curl -k -u admin:$(shell cat secrets/live/DRUPAL_DEFAULT_ACCOUNT_PASSWORD) -H "Content-Type: application/json" -d "@build/demo-data/homepage.json" https://${DOMAIN}/node?_format=json
1. curl -k -u admin:$(shell cat secrets/live/DRUPAL_DEFAULT_ACCOUNT_PASSWORD) -H "Content-Type: application/json" -d "@build/demo-data/browse-collections.json" https://${DOMAIN}/node?_format=json
1. $(MAKE) login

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


⛔❌⭐🖐🛑🤫❗❓☝