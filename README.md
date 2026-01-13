# Job 01

## Installation

![alt text](installation.png)

## Info

docker info
![alt text](docker-info.png)

## Conteneurs

docker ps
![alt text](docker-ps.png)

## Images

docker images
![alt text](docker-image.png)

## Run

docker run
![alt text](dokcer-run.png)

## Stop

docker stop
![alt text](docker-stop.png)

## Pull

docker pull
![alt text](docker-pull.png)

## Verification

![alt text](docker-verif.png)

## Welcome

![alt text](dokcer-wel.png)

## Gestion

### Stop

docker stop id
![alt text](dokcer-stop-id.png)

### Rm force

docker rm -f id
![alt text](docker-rm.png)

### Rmi

docker rmi id
![alt text](docker-rmi.png)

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
