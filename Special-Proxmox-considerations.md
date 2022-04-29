Add a domain name in the .env file `DOMAIN=islandora.traefik.me`
```shell
make -B docker-compose.yml
make build
make up
```

Link the public DNS entry with the local IP address of the VM. This can be done by editing the "**/etc/host**" on most machines.
1. Open terminal.
1. Use the nano command line text editor or a different one you have available to open the hosts file. The command with nano is as follows (the command will require your Linux user password)   
1. `sudo nano /etc/hosts`
1. Add the appropriate changes in the hosts file.

Example:
127.0.0.1 islandora.traefik.me
Use the Control and 'x' key combination to save the changes.

Original Content came from this [Google Discussion: ISLE on Proxmox VM](https://groups.google.com/g/islandora/c/5WkjcW_WcFk/m/F5xZBRKpAAAJ)