## Commands
### Run
 Root path
```
docker-compose build
docker-compose up 
```
### Single service
```
docker-compose stop nginx-reverse-proxy 
docker-compose start nginx-reverse-proxy 
docker-compose down nginx-reverse-proxy
```
### Logs
```
docker-compose logs -f nginx-reverse-proxy
docker-compose logs -f springboot-api-a
```
### Delete/Clean
```
docker-compose down
docker rm -f $(docker ps -a -q)
docker image prune -a
```

## Local environment 
 Run on localhost:8080
```
docker-compose -f ./docker-compose.local.yml up 
docker-compose -f ./docker-compose.local.yml down
```