


# Restart images after restart
```
docker run --name mongodb -d mongo:4.2

docker run -d --name orion1 --link mongodb:mongodb -p 1026:1026 fiware/orion -dbhost mongodb

```