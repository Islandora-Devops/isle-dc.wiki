These are from issues that have come up from Islandora.slack.com _#isle_ _#support_ channels.

## A container fails to start or exits after building?
Instead of running `make up` again try running the docker specifically on the container and don't use the `-d` detached mode switch.

```shell
docker run islandora/drupal:latest -p 80:80 drupal
```

## Traefik won't start?
If the following error message comes up, it's likely a port conflict.
![port_conflict](https://user-images.githubusercontent.com/2738244/178299605-0e0e1b9f-0d0c-49b4-ac08-207da115850a.png)

Check to see if there is anything listening to the ports that Traefik needs. An existing instance of Traefik could be the issue.
```shell
sudo lsof -i -P -n | grep LISTEN
```
Look for a port 80 conflict. if there is one you can stop it and check again.

![results_ports_cropped](https://user-images.githubusercontent.com/2738244/178301139-3796362b-5e9c-43f5-a626-e0df7fc96f64.png)

## Helpful Applications
[isle-dc_debug_info.sh](https://gist.github.com/DonRichards/f23d333517db7a8da09df2a5641b36ec#file-isle-dc_debug_info-sh) : Script to gather all information needed to diagnose most issues related to the building of isle-dc

[Docker Logs 101](https://sematext.com/guides/docker-logs): A Complete Guide for Docker Logging
