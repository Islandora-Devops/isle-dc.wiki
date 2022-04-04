Tested this on a Linode Ubuntu 20.10 server. Once you have a URL pointing to the server (by [adding the A & AAAA records](https://www.linode.com/community/questions/18012/use-google-domains-name-servers-with-an-a-record-pointing-out-to-linodes-public-)) 

Create a new server and ssh into it. 
```bash
# Install Docker and docker related tools.
sudo apt update
sudo apt install apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL [url]/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu/ $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl enable containerd
sudo curl -L "https://github.com/docker/compose/releases/download/1.23.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# Backup bashrc just in case there's an issue and then update it.
cp ~/.bashrc ~/.bashrc_bak
echo "alias docker-compose='/usr/local/bin/docker-compose'" >> ~/.bashrc
source ~/.bashrc

# Install apps needed for the makefile to run.
sudo apt install make git

# You can change this to whatever you need.
echo "Pick a directory, doesn't completely matter where"
mkdir -p /var/www/
cd /var/www/

git clone https://github.com/Islandora-Devops/isle-dc
cd isle-dc

echo "Temp to use the PR's content to get LetsEncrypt. Remove the following 2 lines once the PR is merged."
git fetch origin pull/228/head:acme-update
git checkout acme-update

cp sample.env .env
echo "Change YourUniversitysDomain.edu you your domain"
sed --in-place='' 's/DOMAIN=.*$/DOMAIN=YourUniversitysDomain.edu/g' .env

echo "To get Letsencrypt to sign SSL certs"
sed --in-place='' 's/USE_ACME=false/USE_ACME=true/g' .env
sed --in-place='' 's/ACME_EMAIL=.*$/ACME_EMAIL=YOUR_EMAIL@unioversity.edu/g' .env
echo "ACME_SERVER=https://acme-v02.api.letsencrypt.org/directory" >> .env
echo "TRAEFIK_LOG_LEVEL=ERROR" >> .env

echo "This is a tmp fix for a known error."
sed --in-place='' 's/TAG=.*$/TAG=1.0.0-alpha-15/g' .env
sed --in-place='' 's/DRUPAL_INSTALL_PROFILE=.*$/DRUPAL_INSTALL_PROFILE=standard/g' .env

# This builds and runs isle-dc.
make -B docker-compose.yml
# Change this to whichever "up" variant you prefer. make up|local|etc.
# See https://github.com/Islandora-Devops/isle-dc#local-development for more information.
make up
```
Navigate to your URL/Domain to check that this build script worked as expected.


These instructions are missing stuff like security. This is just a set of minimal instructions needed to get "isle-dc" running within a Linode server. This probably could apply to any fresh Ubuntu server built on Godaddy, Rackspace, AWS, etc. 