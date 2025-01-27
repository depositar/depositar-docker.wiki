## Install Docker

Install Docker by following the following instructions: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

To verify a successful Docker installation, run `docker run hello-world` and `docker version`. These commands should output versions for client and server.

## Build the ckan-base image

    $ git clone https://github.com/depositar/ckan-docker-base.git
    $ ./ckan-docker-base/build.sh build depositar base

## Build the ckan-solr image

    $ git clone https://github.com/depositar/ckan-solr.git
    $ docker build -t depositar/ckan-solr -f ckan-solr/solr-8/Dockerfile.spatial ckan-solr/solr-8

## Build the depositar service

    $ git clone https://github.com/depositar/depositar-docker.git
    $ cd depositar-docker
    $ cp .env.example .env
    $ docker compose build
    $ docker compose up

The depositar should be running at https://localhost:8443 (please ignore certificate warnings).

There is a sysadmin user: `ckan_admin` (PW: `test1234`) by default.

## Tear down the depositar service

    $ docker compose down -v

(use `-v` to delete the named volumes)