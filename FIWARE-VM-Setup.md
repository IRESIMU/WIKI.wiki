
# Install tools for mongo to debug why is not exposed the port and to connect and execute command 
The fiware one is quite old (a 2020 LTS one) so we have to use a more recent one 
```
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list

wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -

sudo apt-get update

sudo apt-get install -y mongodb-mongosh



```
# Restart images after restart
```

https://fiware-tutorials.readthedocs.io/en/latest/docker-ubuntu.html

docker network create fiware_default

docker run -d --name=mongo-db --network=fiware_default   --expose=27017 mongo:4.2 --bind_ip_all

docker run -d --name fiware-orion -h orion --network=fiware_default   -p 1026:1026  fiware/orion -dbhost mongo-db


```
