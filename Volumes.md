- **Configuration Refinement (Volumes)**
    - Change the volume directories to the one specified in the project requirements with the `home/login/data` structure and add the volume configuration in the ***docker-compose.yml*** file, as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        restart: on-failure
        depends_on:
          - wordpress
        networks:
          - inception
        ports:
          - "443:443"
        volumes:
          - v_web:/var/www/html
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        restart: on-failure
        depends_on:
          - mariadb
        networks:
          - inception
        expose:
          - "9000"
        volumes:
          - v_web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        restart: on-failure
        networks:
          - inception
        expose:
          - "3306"
        volumes:
          - v_db:/var/lib/mysql
    volumes:
      v_web:
        driver: local
        driver_opts:
          type: none
          o: bind
          device: ./home/ivbatist/data/wordpress
      v_db:
        driver: local
        driver_opts:
          type: none
          o: bind
          device: ./home/ivbatist/data/mariadb
    networks:
      inception:
        driver: bridge
    ```

    <aside>
    👉🏼 The directory structure defined as the device in the volume configuration must already exist to start the volumes correctly.
    </aside>



   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/DB-Volume)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Domain)