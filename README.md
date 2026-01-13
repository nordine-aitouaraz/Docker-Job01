# Job 01

## Installation

![alt text](images/installation.png)

## Info

docker info
![alt text](images/docker-info.png)

## Conteneurs

docker ps
![alt text](images/docker-ps.png)

## Images

docker images
![alt text](images/docker-image.png)

## Run

docker run
![alt text](images/dokcer-run.png)

## Stop

docker stop
![alt text](images/docker-stop.png)

## Pull

docker pull
![alt text](images/docker-pull.png)

## Verification

![alt text](images/docker-verif.png)

## Welcome

![alt text](images/dokcer-wel.png)

## Gestion

### Stop

docker stop id
![alt text](images/dokcer-stop-id.png)

### Rm force

docker rm -f id
![alt text](images/docker-rm.png)

### Rmi

docker rmi id
![alt text](images/docker-rmi.png)

## Nettoyage

Supprimer images
docker rmi $(docker images -a -q)

Supprimer conteneur
docker rm id

Supprimer plusieurs
docker rm id1 id2

Prune
docker container prune

Force rm
docker rm -f id
