# Build Inception

## Nginx
- **Initial Configuration for NGINX Container**
    - Create the *compose file* ***docker-compose.yml*** in the path described below via the terminal:

      ```bash
      mkdir -p rootInception/srcs/requirements/docker-compose.yml
      ```
    - Create the *Docker image configuration file* **Dockerfile** for NGINX in the path described below via the terminal:

      ```bash
      mkdir -p rootInception/srcs/requirements/nginx/Dockerfile
      ```
    - Fill in the ***docker-compose.yml*** so that when executed, it can compose the NGINX container as shown below:

      ```yaml
      version: "3.8"
    
      services:
        nginx:
          build: requirements/nginx/.
          container_name: nginx
          ports:
            - "80:80"
      ```
    - Fill in the ***Dockerfile*** for NGINX so that it can configure a Docker image  
       ```Dockerfile
       FROM debian:bullseye 
       RUN apt update && apt upgrade -y && apt install -y nginx
       ENTRYPOINT ["nginx", "-g", "daemon off;"]
       ```
    <aside>
    👉🏼 These are the minimum configurations for NGINX to run inside the container. We now need to test if NGINX is running correctly and if we can access it through the browser on our host/physical machine.
    </aside>

    - Execute the command that will create the NGINX container and start it, as described below, via the terminal:

    ```bash
    docker compose up --build
    ```
    - Enter the URL `http://127.0.0.1/` or `http://localhost` in your preferred browser to test NGINX.

    <aside>
    👉🏼 Upon confirming the address with ENTER, the browser is expected to display a default NGINX welcome page, confirming that the test passed and that NGINX is now running in the container.
    </aside>

## Wordpress

- **Initial Configuration for PHP-FPM (FastCGI) Container**
    - Create the *Docker image configuration file* ***Dockerfile*** for WordPress in the path described below via the terminal, considering the current directory as the parent of `rootInception`:

    ```bash
    mkdir -p rootInception/srcs/requirements/wordpress/Dockerfile
    ```
    - Fill in the ***Dockerfile*** for WordPress so that it can configure a Docker image that will be executed later as shown below:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y php-fpm vim
    ENTRYPOINT ["tail", "-f", "/dev/null"]
    ```

    <aside>
    👉🏼 The final `tail -f` command will be used only initially while we build the machine, and it will be discarded later according to future modifications since this command is prohibited by the project requirements.
    </aside>

    <aside>
    👉🏼 PHP-FPM is a FastCGI, meaning it is responsible for executing `.php` files and transforming the output of these files into HTML pages in response to a request made to them by a server, such as NGINX.
    </aside>

    - Update the ***docker-compose.yml*** file by adding a service for WordPress, so that when executed, it can compose the WordPress container as well, as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        ports:
          - "80:80"
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
    ```

    <aside>
    👉🏼 These are the minimum configurations for PHP-FPM to run inside the container. We now need to start the WordPress container, enter it, and copy the content of some default files created during the PHP-FPM installation in the system, which should be modified for the project's functionality.
    </aside>

    <aside>
    👉🏼 This file copying step can be done in two ways: automatically or manually. I will proceed with the automatic mode, but if it becomes difficult to understand how everything works, I suggest doing it manually.
    
    [#2 Manual Mode: Entering the Container](Tutorial%20bffd43eb6fe24ff8ab757896313b0c02/#2%20Manual%20Mode%20Entering%20the%20Container%202e0db8ea3299498d8e0e618f822f1860.md)
    </aside>

- **#1 Automatic Mode: Configuration File Copies from the Host**
    - Execute the copy command via the container manager compose, to copy the default file from the WordPress container to the host, as described below:

    ```bash
    docker cp wordpress:/etc/php/7.4/fpm/pool.d/www.conf ./srcs/requirements/wordpress/conf/.
    docker cp nginx:/etc/nginx/sites-available/default ./srcs/requirements/nginx/conf/.
    ```

    <aside>
    👉🏼 Rename the copied `default` file to `nginx.conf`.
    </aside>

    <aside>
    👉🏼 The command above will only work if the `wordpress` and `nginx` containers are running.
    </aside>

    <aside>
    👉🏼 The execution of this command follows the structure below:

    <aside>
    ‼️ `docker cp` `<container_name>` `:` `<original_file_path>` `<copy_file_path>`.
    </aside>

    - To check the names of the running containers for WordPress, execute the `docker ps` command in the terminal, and a list of containers will appear. In the `NAMES` section, you will see the names of the running containers.
        - If for some reason your containers started without a predefined name, a random name will be assigned to them. Below are tips on how to identify each container (in this case, for the tutorial):
            1. wordpress: the container where the `COMMAND` section is `"tail -f /dev/null"` will be the WordPress container.
            2. nginx: the container where the `COMMAND` section is `"nginx -g daemon; "` will be the NGINX container.
    - Pay attention to the WordPress version, as it may change according to the installation made when creating the Docker image with the Dockerfile:
        - docker cp wordpress:/etc/php/`version`/fpm/pool.d/www.conf
    - Be mindful of the path where the `<copy_file>` will be stored; it should be considered starting from the `/rootInception` directory.
    </aside>

- **Customize PHP-FPM (FastCGI) and NGINX Configuration**
    - Uncomment the configuration in the `default(nginx.conf)` file copied from the NGINX container that allows NGINX to pass `.php` scripts to FastCGI:

    ```nginx
    location ~ \.php$ { #Line to be uncommented
        include snippets/fastcgi-php.conf; #Line to be uncommented
        fastcgi_pass 127.0.0.1:9000;   #Line to be uncommented
    } #Line to be uncommented
    ```

    - Replace the unix socket configured by default in the `default(nginx.conf)` file copied from the NGINX container with the TCP socket of the WordPress container on port 9000:

    ```nginx
    fastcgi_pass 127.0.0.1:9000;   #Original line
    fastcgi_pass wordpress:9000;   #Replaced line
    ```

    - Replace the `fastcgi-php.conf` configuration file in the `default(nginx.conf)` file copied from the NGINX container, which typically requires more specific configurations, with the more generic `fastcgi_params` file that works with most FastCGI setups:

    ```nginx
    include snippets/fastcgi-php.conf;   #Original line
    include fastcgi_params;   #Replaced line
    ```

    - Add the default index definitions to be used when serving directories, and the full path of the PHP script that PHP-FPM should execute in the `default(nginx.conf)` file copied from the NGINX container:

    ```nginx
    fastcgi_index index.php; #Default index definition
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name; #Path definition
    ```

    - Add to the `default(nginx.conf)` file copied from the NGINX container, so that the NGINX server can consider `.php` files:

    ```nginx
    index index.html index.htm index.nginx-debian.html; #Original line
    index index.php index.html index.htm index.nginx-debian.html; #Line with addition
    ```

    - Add to the ***Dockerfile*** of NGINX the command to copy the modified `nginx.conf` configuration file into the `/etc/nginx/sites-available/` directory in the NGINX container, replacing the default file:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y nginx
    COPY conf/nginx.conf /etc/nginx/sites-available/default #Added line
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Find a way to automatically remove comments from the `www.conf` file.
    - Replace the socket where the PHP-FPM backend will listen in the `www.conf` file copied from the WordPress container so that PHP-FPM accepts requests from FastCGI on the localhost of the WordPress container on port 9000:

    ```nginx
    listen = /run/php/php7.4-fpm.sock #Original file line
    listen = wordpress:9000 #Replaced file line
    ```

    - Add the command to create the `/run/php` directory, used by the PHP-FPM backend to store temporary and state files necessary for its proper functioning, and the command to change the ownership of the directory to `www-data`, the default user used by PHP-FPM in the ***Dockerfile*** of WordPress:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y php7.4-fpm 
    RUN mkdir -p /run/php && chown -R www-data:www-data /run/php #Added line
    ENTRYPOINT ["

tail", "-f", "/dev/null"]
    ```

    <aside>
    👉🏼 The temporary files created by PHP-FPM and stored in the `/run/php` directory can include:

    1. `/run/php/php-fpm.pid`: This file contains the Process ID (PID) of the main PHP-FPM process. It is used to monitor and manage the running PHP-FPM process.
    2. `/run/php/php7.4-fpm.sock`: If PHP-FPM is configured to use Unix sockets instead of TCP ports, the socket will be created in this directory. Unix sockets are used for efficient communication between PHP-FPM and web servers like NGINX or Apache.
    </aside>

    - Add the command to copy the modified `www.conf` configuration file into the `/etc/php/7.4/fpm/pool.d/` directory in the WordPress container to replace the original file with the customized one in the ***Dockerfile*** of WordPress:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y php7.4-fpm 
    RUN mkdir -p /run/php && chown -R www-data:www-data /run/php
    COPY conf/www.conf /etc/php/7.4/fpm/pool.d/. #Added line
    ENTRYPOINT ["tail", "-f", "/dev/null"]
    ```

    - Replace the entire prohibited `tail -f` command line in the ***Dockerfile*** of WordPress with the `php-fpm7.4` execution command that will run the PHP-FPM backend immediately after the container is created from the Docker image:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y php7.4-fpm 
    RUN mkdir -p /run/php && chown -R www-data:www-data /run/php
    COPY conf/www.conf /etc/php/7.4/fpm/pool.d/.
    
    ENTRYPOINT ["tail", "-f", "/dev/null"] #Command before
    ENTRYPOINT ["php-fpm7.4", "-F"] #Command after
    ```

- **Docker Compose File Update**
    - Add a volume to the ***docker-compose.yml*** file responsible for gathering the website data to be accessed by the NGINX server container and PHP-FPM in the WordPress container. Link the directory where the volume will be stored with the `var/www/html` directories of each container:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        ports:
          - "80:80"
        volumes: #Added
          - .web:/var/www/html #Added
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        volumes: #Added
          - .web:/var/www/html #Added
    ```

    <aside>
    👉🏼 The directory structure created by the docker-compose.yml file will be modified, adding the `rootInception/srcs/web/` directory if it does not exist, and considering it if it does exist. This directory will be responsible for storing the volume to be shared by the `wordpress` and `nginx` containers.
    </aside>

    <aside>
    👉🏼 The project requirements specify that the volume directory should be located at `/home/login/data/` within the host. For this reason, the `.web` directory will be renamed to the required path later on.
    </aside>

- **Test NGINX and PHP-FPM Interaction**
    - Test the `web` volume created by creating an `index.html` and `index.php` file with the indicated contents below:

    ```html
    <h1> It works </h1> 
    ```

    ```php
    <?php phpinfo(); ?>
    ```

    <aside>
    👉🏼 For the test to work, clear all created Docker images and recreate them from the updated Dockerfile and docker-compose file configurations. Below are reminders for Docker and Docker compose commands:

    - `docker compose up <docker_image_name>`: Runs the container from the specified image.
    - `docker compose build <docker_image_name>`: Runs the docker-compose.yml and builds Docker images.
    - `docker compose up --build`: Executes the build and up commands sequentially, building and starting all containers described in the docker-compose.yml file.
    - `docker stop <container_name>`: Pauses the execution of the specified container.
    - `docker stop $(docker ps -aq)`: Pauses ALL running containers.
    - `docker-compose down`: Pauses and removes existing containers and associated networks.
    - `docker rm <container_name>`: Removes the paused container specified.
    - `docker rm $(docker ps -aq)`: Removes all containers.
    - `docker rmi -f <docker_image_name>`: Removes the specified image.
    - `docker image prune -a`: Removes all unused images.
    - `docker ps`: Displays a list of running containers.
    - `docker ps -a`: Displays a list of created containers, running or paused.
    - `docker images`: Displays a list of created images so far.
    - `docker network ls`: Displays a list of created networks so far.
    - `docker network rm <network_name>`: Removes the specified network.
    - `docker network inspect <network_name>`: Displays details about the network.
    - `docker network prune`: Removes ALL obsolete/unused networks.
    - `docker exec -it <container_name> <command>`: Executes the specified command within the running container without needing to access the container.
    </aside>

    - Enter the URL `http://127.0.0.1/` in your preferred browser to test the volume and its sharing with NGINX and PHP.

    <aside>
    👉🏼 Upon confirming the address with ENTER, the browser is expected to display a default page with PHP-FPM information. Since the `.php` file will be prioritized by NGINX over `.html`, you can also test this priority by deleting the `index.php` file from the `.web/` directory and reloading the browser. If it now displays the content of `index.html`, everything is configured correctly.
    </aside>

## Mariadb

- **Initial Configuration for MariaDB Container**
    - Create the *Docker image configuration file* ***Dockerfile*** for MariaDB in the path described below via the terminal, considering the current directory as the parent of `rootInception`:

    ```bash
    mkdir -p rootInception/srcs/requirements/mariadb/Dockerfile
    ```
    - Update the ***docker-compose.yml*** file by adding a service for MariaDB so that when executed, it can compose the MariaDB container as well, as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        ports:
          - "80:80"
        volumes:
          - .web:/var/www/html
          
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        volumes:
          - .web:/var/www/html
          
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
    ```

    - Fill in the ***Dockerfile*** for MariaDB so that it can configure a Docker image that will be executed later as shown below:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y mariadb-server
    ENTRYPOINT ["mysqld_safe"]
    ```

    <aside>
    👉🏼 These are the minimum configurations for MariaDB to run inside the container. We now need to start the MariaDB container, enter it, and copy the content of some default files created during the MariaDB installation in the system, which should be modified for the project's functionality.
    </aside>

- **Test Service with MariaDB**
    - Execute the command that will create and start the containers, as described below, via the terminal:

    ```bash
    docker compose up --build
    ```

    <aside>
    👉🏼 For the test to work, clear all created Docker images and recreate them from the updated Dockerfile and docker-compose file configurations.
    </aside>

- **#1 Automatic Mode: Configuration File Copy from Host**
    - Execute the copy command via the container manager compose, to copy the default file from the MariaDB container to the host, as described below:

    ```bash
    docker cp mariadb:/etc/mysql/mariadb.conf.d/50-server.cnf ./srcs/requirements/mariadb/conf/.
    ```

    <aside>
    👉🏼 The command above will only work if the `mariadb` container is running. After copying the file to the host, you can pause the container, delete it, and remove the created image.
    </aside>

    - Find a way to automatically remove comments from the `50-server.cnf` file.

- **Customize MariaDB Configuration**
    - Uncomment/Change the security and permission settings in the `50-server.cnf` file copied from the MariaDB container that specify that MariaDB should run as the `root` user in the system:

    ```mysql
    user                    = mysql #Original line
    user                    = root #Modified line
    ```

    <aside>
    👉🏼 The `datadir` and `tmpdir` configurations may be commented out and might need to be uncommented. Below is an explanation of what they do:

    - tmpdir → Specifies the directory where the MariaDB server stores its temporary files.
    - datadir → Specifies the

 directory where the MariaDB server stores its database files.
    </aside>

    - Change the security setting that specifies the `IP` address and `Network` where the MariaDB database server listens for connections from localhost to the local network in the `50-server.cnf` file copied from the MariaDB container:

    ```mysql
    bind-address                    = 127.0.0.1 #Original line
    bind-address                    = mariadb #Modified line
    ```

    - Add the command to copy the modified `50-server.cnf` configuration file into the `/etc/mysql/mariadb.conf.d/` directory in the MariaDB container to replace the original file with the customized one in the ***Dockerfile*** for MariaDB:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y mariadb-server
    COPY conf/50-server.cnf /etc/mysql/mariadb.conf.d/.
    ENTRYPOINT ["mysqld_safe"]
    ```

    - Add the command to create the `/run/mysqld` directory, which will be responsible for storing temporary files and important files for running MariaDB, such as the PID file and connection socket in the ***Dockerfile*** for MariaDB:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y mariadb-server
    COPY conf/50-server.cnf /etc/mysql/mariadb.conf.d/.
    RUN mkdir /run/mysqld
    ENTRYPOINT ["mysqld_safe"]
    ```

    <aside>
    👉🏼 To verify the need for the `/run/mysqld` directory, while the MariaDB container is running, you can check the contents of the `/etc/mysql/mariadb.cnf` file with the `docker exec -it mariadb cat /etc/mysql/mariadb.cnf` command and verify that there is a line describing that the connection socket file will be stored at the path **`/run/mysqld/mysqld.sock`**, which makes it necessary to have the `/run/mysqld` directory, which (probably) is not created automatically during the MariaDB installation.
    </aside>

    <aside>
    👉🏼 At this stage, you can test the functionality of the containers by rebuilding the images and starting them all. Finally, you can enter the MariaDB container with the `docker exec -it mariadb /bin/bash` command and enter the MariaDB CLI through the `mysql -u root -p` command to navigate the data and verify the creation of the database and tables. The commands below can be used:
    
    - `SHOW DATABASES;`: Displays all databases currently existing.
    - `USE <database_name>`: Accesses the specified database in the CLI.
    - `SHOW TABLES;`: Displays all tables that make up the currently accessed database.
    - `DESCRIBE <table_name>;`: Displays all items in the specified table.
    </aside>

- **WordPress Installation and Configuration**

    <aside>
    👉🏼 Some tools will be necessary for the communication between the WordPress program and the MariaDB database to be possible:

    - `mysqli`: A PHP extension, similar to a “library” to be “included” in PHP files, responsible for allowing PHP programs to execute MariaDB commands. Necessary because WordPress is a PHP program, and this allows WordPress to make modifications and searches in the database.
    - `wp-config.php`: A configuration file read during the WordPress initialization, responsible for configuring the operation in connection with the database. Therefore, it is necessary to create this file in a customized way before creating the WordPress Docker image.
    </aside>

    - Add the `mysqli` installation command, which will be used to allow access and modification commands to MariaDB by PHP files, and `curl`, which will be used to download the WordPress CLI from the internet, for later installation, in the ***Dockerfile*** for WordPress:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y \
    php7.4-fpm \
    php7.4-mysqli \
    curl
    RUN mkdir -p /run/php && chown -R www-data:www-data /run/php
    COPY conf/www.conf /etc/php/7.4/fpm/pool.d/.
    ENTRYPOINT ["php-fpm7.4", "-F"]
    ```

    - Create the bash script `wp-install.sh` in the `/srcs/requirements/wordpress/tools/` directory, which will be responsible for installing the WordPress CLI, downloading the main WordPress files, creating and configuring the `wp-config.php` file, and installing WordPress:

    ```bash
    #!/bin/bash
    cd /var/www/html
    curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar
    chmod +x wp-cli.phar
    sleep 5
    ./wp-cli.phar core download --allow-root
    ./wp-cli.phar config create --dbname=wordpress --dbuser=wpuser --dbpass=password --dbhost=mariadb --allow-root
    ./wp-cli.phar core install --url=localhost --title=inception --admin_user=ivbatist --admin_password=123456789 --admin_email=ivbatist@inception.com --allow-root
    ./wp-cli.phar user create guest guest@inception.com --role=subscriber --user_pass=123456789 --allow-root
    
    php-fpm7.4 -F
    ```

    <aside>
    👉🏼 The parameters passed to create the [wp-install.sh](http://wp-install.sh) file and create a WordPress account should later be passed through environment variables.
    </aside>

    - Add the copy command for the `wp-install.sh` script from the `/srcs/requirements/wordpress/tools/` directory to the current `/srcs/requirements/wordpress/` directory, change the execution permissions of the script, and change the final execution command from php-fpm to the script execution in the ***Dockerfile*** for WordPress:

    ```dockerfile
    FROM debian:bullseye
    RUN apt update && apt upgrade -y && apt install -y \
    php7.4-fpm \
    php7.4-mysqli \
    curl
    RUN mkdir -p /run/php && chown -R www-data:www-data /run/php
    COPY conf/www.conf /etc/php/7.4/fpm/pool.d/.
    COPY ./tools/wp-install.sh .
    RUN chmod +X wp-install.sh
    ENTRYPOINT ["./wp-install.sh"]
    ```

    <aside>
    👉🏼 At this stage, you can test the WordPress configuration's functionality by rebuilding the images and starting all the containers. Finally, accessing the address [`http://localhost`](http://localhost) should display a static, styled page created by WordPress.
    </aside>

- **Configuration Refinement (External Port)**
    - Change the ***docker-compose.yml*** file so that the NGINX container only accepts external connections on port `443`, as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        ports:
          - "443:443"
        volumes:
          - .web:/var/www/html
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        volumes:
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
    ```

    <aside>
    👉🏼 Port 443 is used for `https://` connections, which, unlike the standard `http://` connections on port 80, require a valid SSL/TLS certificate to establish server/port connections.
    </aside>

    - Add the command to create a directory for storing the certificates at the path `/etc/nginx/certs`, another command to generate self-signed SSL/TLS certificates via openssl, which are sufficient for testing environments, and another command to install openssl, which will be used to generate the certificates, in the ***Dockerfile*** for the NGINX container, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y nginx openssl
    RUN mkdir -p /etc/nginx/certs #Added line
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/certs/nginx-selfsigned.key -out /etc/nginx/certs/nginx-selfsigned.crt -subj "/C=BR/ST=Pernambuco/L=Recife/O=42Porto/OU=Cadet/CN=ivbatist.42.fr" #Added line
    COPY conf/nginx.conf /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    <aside>
    👉🏼 If it is necessary to change the permission modes of the self-signed certificate files generated so that NGINX can read these files and connect with port 443, add the command below:

    ```dockerfile
    RUN chmod 600 /etc/nginx/certs/nginx-selfsigned.key && chmod 644 /etc/nginx/certs/nginx-selfsigned.crt
    ```
    </aside>

    <aside>
    👉🏼 The directory where the certificates will be stored does not have a standard, but it is good practice to use the path `/etc/nginx/c

erts` or `/etc/nginx/ssl`.
    </aside>

    <aside>
    👉🏼 The parameters passed for filling out the certificate, such as country, state, etc., should later be replaced with environment variables.
    </aside>

    - Change where NGINX listens for requests from port 80 to port 443, add the path to the generated certificate files so that NGINX has authorization to connect on port 443, and restrict the TLS protocols that can be used for the connection in the `nginx.conf` configuration file for the NGINX server:

    ```nginx
    server {
        #listen 80 default_server; #Commented line
        #listen [::]:80 default_server; #Commented line
        
        #Added lines below
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;
        
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_certificate /etc/nginx/certs/nginx-selfsigned.crt;
        ssl_certificate_key /etc/nginx/certs/nginx-selfsigned.key;
        [...]
    }
    ```

    <aside>
    👉🏼 At this stage, you can test the connection on port 443 by rebuilding the images and starting all the containers. Finally, entering the URL [`https://localhost`](https://localhost) in the browser and confirming that the page continues to appear.
    </aside>

    <aside>
    👉🏼 At this stage, you can also test the SSL/TLS secure connection on port 443 with the commands below:

    - `docker exec -it nginx nginx -s reload` or `docker-compose restart nginx`: Restarts the NGINX service to apply the configuration file modification changes directly or via Docker compose.
    - `openssl s_client -connect [localhost:443](http://localhost:443)` or `openssl s_client -connect <your_domain>[:443](http://localhost:443)`: Exposes certificate details and supported protocols for the connection made.
        - The command will display a lot of information. Look for the lines below to see connection details:

            ```
            Protocol  : TLSv1.3
            Cipher    : TLS_AES_256_GCM_SHA384
            ```
    </aside>

    <aside>
    👉🏼 It is common to see a `NET::ERR_CERT_AUTHORITY_INVALID` warning stating that the connection is not private. To avoid this type of alert, we can add the self-signed certificate to the system's trusted certificates storage as described below:

    ### On MacOS

    1. Open **Keychain Access**.
    2. Import the self-signed certificate.
    3. Set the certificate as always trusted.

    ### On Windows

    1. Open **Certificates (Local Computer)**.
    2. Import the self-signed certificate into **Trusted Root Certification Authorities**.

    ### On Linux

    1. Add the certificate to the trusted certificates directory, such as `/usr/local/share/ca-certificates/`.
    2. Update the certificate storage:

        ```bash
        sudo cp nginx-selfsigned.crt /usr/local/share/ca-certificates/
        sudo update-ca-certificates
        ```
    </aside>

- **Configuration Refinement (Internal Ports and Network)**
    - Add the definition of internal port exposure, exposing port `3306` of the `mariadb` container for access by the WordPress container, and exposing port `9000` of the `wordpress` container for access by the NGINX container, as well as a specific `bridge` type network definition, which is a common, secure, and easy-to-configure network type in the ***docker-compose.yml*** file:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        ports:
          - "443:443"
        volumes:
          - .web:/var/www/html
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        expose:
            - "9000"
        volumes:
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        expose:
            - "3306"
    ```

    - Add the network definition to the ***docker-compose.yml*** file, which if not defined, will be automatically created by the compose, and by default is configured with a `bridge` type driver, a common, secure, and easy-to-configure network type, and include all services/containers in this network as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        networks:
          - inception
        ports:
          - "443:443"
        volumes:
          - .web:/var/www/html
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        networks:
          - inception
        expose:
          - "9000"
        volumes:
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        networks:
          - inception
        expose:
          - "3306"
    networks:
      inception:
        driver: bridge
    ```

    <aside>
    👉🏼 The internal port exposure done through the docker-compose.yml file as above is sufficient for internal functionality. However, it is a *good practice* to add the port exposure to each container's Dockerfile with the `EXPOSE` directive followed by the port number to be exposed.
    </aside>

    <aside>
    👉🏼 At this stage, you can test the host connection functionality on defined ports by rebuilding the images and starting all the containers. Then, run the commands below:

    - `docker exec -it nginx nc -zv wordpress 9000`: Expected output:

        ```
        Connection to wordpress 9000 port [tcp/*] succeeded!
        ```

        <aside>
        ℹ️ Attempts to connect to the WordPress container through port 9000 from the NGINX container.
        </aside>

    - `docker exec -it wordpress nc -zv mariadb 3306`: Expected output:

        ```
        Connection to mariadb (172.18.0.4) 3306 port [tcp/mysql] succeeded!
        ```

        <aside>
        ℹ️ Attempts to connect to the MariaDB container through port 3306 from the WordPress container.
        </aside>

    - Possible error:

        ```bash
        OCI runtime exec failed: exec failed: unable to start container process: exec: "nc": executable file not found in $PATH: unknown
        ```

        - `docker exec -it <container_origin> apt-get update && apt-get apt-get install netcat`

            <aside>
            ℹ️ Installs netcat in the origin container for "ping" testing.
            </aside>

            <aside>
            ‼️ After installation, the command that caused the error should be run again, and the expected output should be achieved.
            </aside>
    </aside>

    - Add the definition to automatically restart the container in case of execution failure in the ***docker-compose.yml*** file, as shown below:

    ```yaml
    version: "3.8"
    
    services:
      nginx:
        build: requirements/nginx/.
        container_name: nginx
        restart: on-failure
        networks:
          - inception
        ports:
          - "443:443"
        volumes:
          - .web:/var/www/html
      wordpress:
        build: requirements/wordpress/.
        container_name: wordpress
        restart: on-failure
        networks:
          - inception
        expose:
          - "9000"
        volumes:
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        restart: on-failure
        networks:
          - inception
        expose:
          - "3306"
    networks:
      inception:
        driver: bridge
    ```

- **Configuration Refinement (Dependencies)**
    - Add the definition of dependency and startup order for each container in the ***docker-compose.yml*** file as applied below:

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
          - .web:/var/www/html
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
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        restart: on-failure
        networks:
          - inception
        expose:
          - "3306"
    networks:
      inception:
        driver: bridge
    ```

    <aside>
    👉🏼 After defining dependencies, the container startup order will change. If no dependencies are declared, the order followed will always be the order written in the docker-compose.yml file.
    </aside>

    <aside>
    👉🏼 Dependencies:

    - nginx: Needs PHP-FPM to process `.php` requests. Since PHP-FPM is in the WordPress container, nginx will depend on WordPress starting first.
    - wordpress: Needs MariaDB to manage the database present in the DB volume. Since MariaDB is in the MariaDB container, WordPress will

 depend on MariaDB starting first.
    - mariadb: …
    </aside>

- **Configuration Refinement (DB Volume)**
    - Add a volume to the ***docker-compose.yml*** file responsible for gathering the database data to be accessed by the MariaDB container. Link the directory where the volume will be stored with the `/var/lib/mysql` directory in each container:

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
          - .web:/var/www/html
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
          - .web:/var/www/html
      mariadb:
        build: requirements/mariadb/.
        container_name: mariadb
        restart: on-failure
        networks:
          - inception
        expose:
          - "3306"
        volumes:
          - .db:/var/lib/mysql
    networks:
      inception:
        driver: bridge
    ```

    <aside>
    👉🏼 The directory structure created by the docker-compose.yml file will be modified, adding the `rootInception/srcs/db/` directory if it does not exist, and considering it if it does exist. This directory will be responsible for storing the volume to be accessed by MariaDB.
    </aside>

    <aside>
    👉🏼 The project requirements specify that the volume directory should be located at `/home/login/data/` within the host. For this reason, the `.db` directory will be renamed to the required path later on.
    </aside>

    - Create a script file `mariadb-run.sh` in the `rootInception/srcs/requirements/mariadb/tools/` path that will be executed last in the Dockerfile of the MariaDB container. This file will be responsible for configuring the necessary files and directories to initialize the database, and finally, running MariaDB in the terminal. The file should be filled as described below:

    ```bash
    #!/bin/bash
    mysql_install_db 
    mysqld
    ```

    - Add the command to copy the script created above to the local directory and change the permissions so that it can be executed at the end of the Dockerfile in the ***Dockerfile*** for MariaDB, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y mariadb-server
    COPY conf/50-server.cnf /etc/mysql/mariadb.conf.d/.
    COPY conf/init.sql /etc/mysql/init.sql
    RUN mkdir /run/mysqld
    COPY tools/mariadb-run.sh .
    RUN chmod +x ./mariadb-run.sh
    ENTRYPOINT ["./mariadb-run.sh"]
    ```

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

- **Configuration Refinement (Domain)**
    - Change the domain name to be considered by the server in the `nginx.conf` configuration file of the NGINX container, changing `server_name` from _ to the domain specified in the project requirements, as shown below:

    ```nginx
    server_name _; #Line before
    server_name ivbatist.42.fr; #Line after
    ```

    - Change the previously defined URL for localhost in the WordPress creation script `wp-install.sh` to the domain specified in the project requirements, as shown below:

    ```bash
    ./wp-cli.phar core install --url=localhost --title=inception --admin_user=ivbatist --admin_password=1234567890 --admin_email=ivbatist@inception.com --allow-root
    ./wp-cli.phar core install --url=ivbatist.42.fr --title=inception --admin_user=ivbatist --admin_password=1234567890 --admin_email=ivbatist@inception.com --allow-root
    ```

    - Add the following to the host/VM in the `/etc/hosts` file, informing your operating system that all traffic to `ivbatist.42.fr` should be treated as traffic to `localhost` (127.0.0.1):

    ```yaml
    127.0.0.1       ivbatist.42.fr
    ```

    <aside>
    👉🏼 This command should be included in the Makefile to evaluate whether this line is present in the original file and add it if not.
    </aside>

- **Configuration Refinement (Env File and Sensitive Data)**

    <aside>
    👉🏼 The YAML file of Docker compose automatically loads the values from the `.env` file if it is in the same directory as the `.yml` file. These values/variables can be passed to the Dockerfiles called by the YAML as arguments or as environment variables. For environment variables, all values from the `.env` file can be passed at once or one by one.
    </aside>

    <aside>
    👉🏼 Values in the YAML file:

    - Arguments (build: args:): Responsible for passing `key=value` from the YAML file to the Dockerfile of the specific service/container, to be used only during the Docker image build time. Example: Dockerfile.
        - It can be accessed by the Dockerfile via the `ARG` instruction.
    - Environment Variables (environment): Responsible for passing `key=value` from the YAML file to the Dockerfile of the specific service/container, to be used as environment variables, only during container runtime, after the Docker image is created. Example: Bash Scripts, SQL Scripts…
        - It can be received and redeclared by the Dockerfile via the `ENV` instruction.
    - Environment Variables (env_file): Responsible for passing all `key=value` from the file passed as an argument from the YAML to the Dockerfile of the specific service/container, to be used as environment variables, only during container runtime, after the Docker image is created. Example: Bash Scripts, SQL Scripts…
        - It can be received and redeclared by the Dockerfile via the `ENV` instruction.
    </aside>

    - Add the declaration to consider all content from the `.env` file as environment variables for runtime in the WordPress service/container to be used in the secondary `wp_install.sh` file called by the Dockerfile in the ***docker-compose.yml*** file:

    ```yaml
    [...]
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
        env_file:
          - .env
    [...]
    ```

    - Change the sensitive values for the WordPress installation and profile creation to be replaced with environment variables in the ***wp-install.sh*** file for WordPress, as shown below:

    ```bash
    #!/bin/bash
    [...]
    ./wp-cli.phar config create --dbname=${DB_NAME} --dbuser=${DB_USER} --dbpass=${DB_PASSWORD} --dbhost=${DB_HOST} --allow-root
    ./wp-cli.phar core install --url=${WP_DOMAIN} --title=${WP_TITLE} --admin_user=${WP_ADMIN_USER} --admin_password=${WP_ADMIN_PASSWORD} --admin_email=${WP_ADMIN_EMAIL} --allow-root
    ./wp-cli.phar user create ${WP_GUEST_USER} ${WP_GUEST_EMAIL} --role=subscriber --user_pass=${WP_GUEST_PASSWORD} --allow-root
    [...]
    ```

    - Add the declaration to consider all content from the `.env` file as environment variables for runtime in the MariaDB service/container to be used in the creation of the secondary `init.sql` file in the ***docker-compose.yml*** file:



    ```yaml
    [...]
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
        env_file:
          - .env
    [...]
    ```

    - Change the sensitive values for profile and database creation with MariaDB to be replaced with environment variables in the ***init.sql*** file for MariaDB, as shown below:

    ```sql
    CREATE DATABASE IF NOT EXISTS ${DB_NAME};
    CREATE USER IF NOT EXISTS '${DB_USER}'@'%' IDENTIFIED BY '${DB_PASSWORD}';
    GRANT ALL PRIVILEGES ON *.* TO '${DB_USER}'@'%' IDENTIFIED BY '${DB_PASSWORD}' WITH GRANT OPTION;
    FLUSH PRIVILEGES;
    ```

    - Modify the content of the ***init.sql*** file, and add this content as an echo command in the ***mariadb-run.sh*** script, so that this script can create the ***init.sql*** file in the specified path, using the Docker environment variables, in the ***mariadb-run.sh*** file for MariaDB:

    ```bash
    #!/bin/bash
    echo "CREATE DATABASE IF NOT EXISTS $DB_NAME;" > /etc/mysql/init.sql
    echo "CREATE USER IF NOT EXISTS '$DB_USER'@'%' IDENTIFIED BY '$DB_PASSWORD';" >> /etc/mysql/init.sql
    echo "GRANT ALL PRIVILEGES ON *.* TO '$DB_USER'@'%' IDENTIFIED BY '$DB_PASSWORD' WITH GRANT OPTION;" >> /etc/mysql/init.sql
    echo "FLUSH PRIVILEGES;" >> /etc/mysql/init.sql
    sleep 5
    mysql_install_db 
    mysqld
    ```

    <aside>
    👉🏼 At this point, the `/conf/init.sql` file that existed earlier can be deleted.
    </aside>

    - Remove the line that copied the init.sql file to the specified path inside the container in the ***Dockerfile*** for MariaDB, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    RUN apt update && apt upgrade -y && apt install -y mariadb-server
    COPY conf/50-server.cnf /etc/mysql/mariadb.conf.d/.
                                                #Deleted line -> COPY conf/init.sql /etc/mysql/init.sql
    RUN mkdir /run/mysqld
    COPY tools/mariadb-run.sh .
    RUN chmod +x ./mariadb-run.sh
    ENTRYPOINT ["./mariadb-run.sh"]
    ```

    - Add the declaration to consider some contents of the `.env` file as arguments for build time to be used in the creation of the secondary certificate files `ssl` and server configurations in `nginx.conf` in the NGINX service/container, in the ***docker-compose.yml*** file:

    ```yaml
    [...]
      nginx:
        build: 
          context: requirements/nginx/.
          args:
            - CRED_PATH
            - CRED_CERT
            - CRED_KEY
            - COUNTRY
            - STATE
            - LOCALITY
            - ORGANIZATION
            - ORG_UNIT
            - COMMON_NAME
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
    [...]
    ```

    - Add the command to receive the arguments passed by the YAML file so that they can be used internally, in the ***Dockerfile*** for NGINX, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    ARG CRED_PATH CRED_CERT CRED_KEY COUNTRY STATE LOCALITY ORGANIZATION ORG_UNIT COMMON_NAME
    RUN apt update && apt upgrade -y && apt install -y nginx openssl
    RUN mkdir -p ${CRED_PATH}
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${CRED_PATH}/${CRED_KEY} -out ${CRED_PATH}/${CRED_CERT} -subj "/C=${COUNTRY}/ST=${STATE}/L=${LOCALITY}/O=${ORGANIZATION}/OU=${ORG_UNIT}/CN=${COMMON_NAME}"
    COPY conf/nginx.conf /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Modify the sensitive values for the SSL certificate storage directory, as well as all the data necessary for certificate creation and the final certificate files, to be replaced with environment variables in the ***Dockerfile*** for NGINX, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    ARG CRED_PATH CRED_CERT CRED_KEY COUNTRY STATE LOCALITY ORGANIZATION ORG_UNIT COMMON_NAME
    RUN apt update && apt upgrade -y && apt install -y nginx openssl
    RUN mkdir -p ${CRED_PATH}
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${CRED_PATH}/${CRED_KEY} -out ${CRED_PATH}/${CRED_CERT} -subj "/C=${COUNTRY}/ST=${STATE}/L=${LOCALITY}/O=${ORGANIZATION}/OU=${ORG_UNIT}/CN=${COMMON_NAME}"
    COPY conf/nginx.conf /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Modify the sensitive values for the SSL certificate storage files and the server/domain name of the site to be replaced with environment variables in the ***nginx.conf*** configuration file for NGINX:

    ```nginx
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_certificate ${CRED_PATH}/${CRED_CERT}; #Value before: /etc/nginx/certs/nginx-selfsigned.crt;
    ssl_certificate_key ${CRED_PATH}/${CRED_KEY}; #Value before: /etc/nginx/certs/nginx-selfsigned.key;
    
    root /var/www/html;
    
    # Add index.php to the list if you are using PHP
    index index.php index.html index.htm index.nginx-debian.html;
    
    server_name ${COMMON_NAME}; #Value before: ivbatist.42.fr;
    ```

    - Change the copy command of the `conf/nginx.conf` file, which previously went directly to the final configuration directory of NGINX, to copying this same file to a temporary `/tmp` directory, which will be used during the modification of masked values before copying to the final directory in the ***Dockerfile*** for NGINX, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    ARG CRED_PATH CRED_CERT CRED_KEY COUNTRY STATE LOCALITY ORGANIZATION ORG_UNIT COMMON_NAME
    RUN apt update && apt upgrade -y && apt install -y nginx openssl
    RUN mkdir -p ${CRED_PATH}
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${CRED_PATH}/${CRED_KEY} -out ${CRED_PATH}/${CRED_CERT} -subj "/C=${COUNTRY}/ST=${STATE}/L=${LOCALITY}/O=${ORGANIZATION}/OU=${ORG_UNIT}/CN=${COMMON_NAME}"
    COPY conf/nginx.conf ./tmp/nginx.conf #Line before -> COPY conf/nginx.conf /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Add the command to modify the masked data in the `nginx.conf` file with the values of the variables received from the YAML file in the ***Dockerfile*** for NGINX, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    ARG CRED_PATH CRED_CERT CRED_KEY COUNTRY STATE LOCALITY ORGANIZATION ORG_UNIT COMMON_NAME
    RUN apt update && apt upgrade -y && apt install -y nginx openssl
    RUN mkdir -p ${CRED_PATH}
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${CRED_PATH}/${CRED_KEY} -out ${CRED_PATH}/${CRED_CERT} -subj "/C=${COUNTRY}/ST=${STATE}/L=${LOCALITY}/O=${ORGANIZATION}/OU=${ORG_UNIT}/CN=${COMMON_NAME}"
    COPY conf/nginx.conf ./tmp/nginx.conf #Line before -> COPY conf/nginx.conf /etc/nginx/sites-available/default
    RUN envsubst '$CRED_PATH $CRED_KEY $CRED_CERT $COMMON_NAME' < /tmp/nginx.conf > /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Add the command to install the program responsible for running the `envsubst` command in the NGINX Docker container, as shown below:

    ```dockerfile
    FROM debian:bullseye 
    ARG CRED_PATH CRED_CERT CRED_KEY COUNTRY STATE LOCALITY ORGANIZATION ORG_UNIT COMMON_NAME
    RUN apt update && apt upgrade -y && apt install -y nginx openssl gettext-base
    RUN mkdir -p ${CRED_PATH}
    RUN openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout ${CRED_PATH}/${CRED_KEY} -out ${CRED_PATH}/${CRED_CERT} -subj "/C=${COUNTRY}/ST=${STATE}/L=${LOCAL

ITY}/O=${ORGANIZATION}/OU=${ORG_UNIT}/CN=${COMMON_NAME}"
    COPY conf/nginx.conf ./tmp/nginx.conf
    RUN envsubst '$CRED_PATH $CRED_KEY $CRED_CERT $COMMON_NAME' < /tmp/nginx.conf > /etc/nginx/sites-available/default
    ENTRYPOINT ["nginx", "-g", "daemon off;"]
    ```

    - Create an `.env` file in the same `/srcs` directory as the `docker-compose.yml`, and fill it with the variables used and their values:

    ```
    CRED_PATH=/etc/nginx/certs
    CRED_CERT=nginx-selfsigned.crt
    CRED_KEY=nginx-selfsigned.key
    
    COUNTRY=BR
    STATE=Pernambuco
    LOCALITY=Recife
    ORGANIZATION=42Porto
    ORG_UNIT=Cadet
    COMMON_NAME=ivbatist.42.fr
    
    DB_NAME=dbsite
    DB_USER=dbuser
    DB_PASSWORD=123456789
    DB_HOST=mariadb
    
    WP_DOMAIN=ivbatist.42.fr
    WP_TITLE=inception
    WP_ADMIN_USER=ivbatist
    WP_ADMIN_PASSWORD=1234567890
    WP_ADMIN_EMAIL=ivbatist@inception.com
    WP_GUEST_USER=guest
    WP_GUEST_PASSWORD=123456789
    WP_GUEST_EMAIL=guest@inception.com
    ```

   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Host)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Nginx)