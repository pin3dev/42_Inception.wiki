
      > - `docker compose up <docker_image_name>`: Runs the container from the specified image.
      > - `docker compose build <docker_image_name>`: Runs the docker-compose.yml and builds Docker images.
      > - `docker compose up --build`: Executes the build and up commands sequentially, building and starting all containers described in the docker-compose.yml file.
      > - `docker stop <container_name>`: Pauses the execution of the specified container.
      > - `docker stop $(docker ps -aq)`: Pauses ALL running containers.
      > - `docker-compose down`: Pauses and removes existing containers and associated networks.
      > - `docker rm <container_name>`: Removes the paused container specified.
      > - `docker rm $(docker ps -aq)`: Removes all containers.
      > - `docker rmi -f <docker_image_name>`: Removes the specified image.
      > - `docker image prune -a`: Removes all unused images.
      > - `docker ps`: Displays a list of running containers.
      > - `docker ps -a`: Displays a list of created containers, running or paused.
      > - `docker images`: Displays a list of created images so far.
      > - `docker network ls`: Displays a list of created networks so far.
      > - `docker network rm <network_name>`: Removes the specified network.
      > - `docker network inspect <network_name>`: Displays details about the network.
      > - `docker network prune`: Removes ALL obsolete/unused networks.
      > - `docker exec -it <container_name> <command>`: Executes the specified command within the running container without needing to access the container.  

      > - `SHOW DATABASES;`: Displays all databases currently existing.
      > - `USE <database_name>`: Accesses the specified database in the CLI.
      > - `SHOW TABLES;`: Displays all tables that make up the currently accessed database.
      > - `DESCRIBE <table_name>;`: Displays all items in the specified table.

   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Integration-Nginx-%26-PHP-FPM)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Mariadb) 