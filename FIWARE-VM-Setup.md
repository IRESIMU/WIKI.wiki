


# Restart images after restart
```

https://fiware-tutorials.readthedocs.io/en/latest/docker-ubuntu.html

docker network create fiware_default

docker run -d --name=mongo-db --network=fiware_default   --expose=27017 mongo:4.2 --bind_ip_all

docker run -d --name fiware-orion -h orion --network=fiware_default   -p 1026:1026  fiware/orion -dbhost mongo-db


```