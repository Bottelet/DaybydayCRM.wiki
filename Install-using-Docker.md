To install CRM on docker, first you need to have installed Docker. For installation follow its official [documentation](https://docs.docker.com/engine/installation/) (if you are a linux user you should also install [docker-compose](https://docs.docker.com/compose/install/)).

On the project path where [CRM](https://github.com/Bottelet/Flarepoint-crm) is cloned, run `docker-compose up` to build, create and start containers defined. If it is the first time you are using those images, it will first download the images from hub which may take some time. So it is time to grab a cup of coffee.

If nothing goes wrong you should see a couple of containers are running on your machine. To see them you can type:
`docker ps`

To browse the CRM, you can go to [localhost:80](http://localhost:80/)

For example, to connect to MySQL here is the credentials:
```
host: localhost
username: root
password: root
database: daybyday
```
In your `environment file` insert your configuration
```
DB_HOST=localhost
DB_DATABASE=daybyday
DB_USERNAME=root
DB_PASSWORD=root

CACHE_DRIVER=redis
REDIS_HOST=redis
REDIS_PASSWORD=null
REDIS_PORT=6379

```

To get credentials of other services you may want to see [docker-compose.yml](https://github.com/Bottelet/Flarepoint-crm/blob/master/docker-compose.yml) and docker files under [.docker](https://github.com/Bottelet/Flarepoint-crm/tree/master/.docker)


### Debugging
Sometimes you may need to bash into a specific container for debugging purposes. To do that:

```
docker ps
```

```
docker exec -it {CONTAINER_ID} bash
```
You can also use `docker-compose exec {CONTAINER_NAME} bash`