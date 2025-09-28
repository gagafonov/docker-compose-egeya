# about
the deployment is based on and inspired by the project https://github.com/pluseg/e2-docker

the deployment is based on the Apache web server, but does not support TLS (for example, issuing LE certificates). personally, i implemented support through a reverse proxy at a higher level.

for simplicity, all data is stored in persistent docker storage (because storing data on disk requires matching user and group IDs on the host machine and in the container).

mySQL is started without binary logs, since they are generally not needed for the single-version of the database.

# installation
1. copy .env.example to .env
2. fill in the database passwords and virtual host name in .env
3. run deployment by
   ```
   docker compose up -d
   ```
4. go to <VIRTUAL_HOST>:8080 and set the database settings: host - mysql, username and password from .env

# rebuild
rebuild and run deployment by
```
docker compose up -d --build
```