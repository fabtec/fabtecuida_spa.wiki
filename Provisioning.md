Setup one instance for serving SPA static files using a node.js server inside dokku-docker container with heroku-like deployment interaction.

### Procedure

1) Create instance in cloud provider.

2) Install [Docker](https://docs.docker.com/engine/install/ubuntu/):

```
# ubuntu
apt-get update
apt-get install -y \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
apt-key fingerprint 0EBFCD88
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
apt-get update
apt-get install -y docker-ce
```

3) Install [Dokku](http://dokku.viewdocs.io/dokku/getting-started/installation/#1-install-dokku):

```
wget https://raw.githubusercontent.com/dokku/dokku/v0.20.4/bootstrap.sh;
sudo DOKKU_TAG=v0.20.4 bash bootstrap.sh
```

4) Setup Dokku:

```
# create dokku app
dokku apps:create fabtecuida_spa
dokku apps:list
dokku config fabtecuida_spa

# set default ports
dokku proxy:ports fabtecuida_spa
dokku proxy:ports-add fabtecuida_spa http:80:80
dokku proxy:ports-remove fabtecuida_spa http:24728:5000
dokku proxy:ports fabtecuida_spa

# add env vars
dokku config:set fabtecuida_spa REACT_APP_API_HOST=http://52.91.182.173
dokku config fabtecuida_spa
```
