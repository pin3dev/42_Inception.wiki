## Build Inception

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
    - Update your existing package list with the command:

        ```bash
        sudo apt update
        ```
    - Install some prerequisite packages that allow apt to use packages over HTTPS with the command:

        ```bash
        sudo apt install apt-transport-https ca-certificates curl software-properties-common
        ```
    - Add the GPG key for Docker’s official repository to your system with the command:

        ```bash
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
        ```
    - Add the Docker repository to APT sources with the command:

        ```bash
        sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
        ```
    - Update the package database with Docker packages from the newly added repository:

        ```bash
        sudo apt update
        ```
    - Make sure you are about to install from the Docker repository instead of the default Ubuntu repository with the command:

        ```bash
        apt-cache policy docker-ce
        ```

        > Expected output
        > 
        > ```
        > docker-ce:
        >   Installed: (none)
        >   Candidate: 5:19.03.9~3-0~ubuntu-focal
        >   Version table:
        >      5:19.03.9~3-0~ubuntu-focal 500
        >         500 https://download.docker.com/linux/ubuntu focal/stable amd64 Packages
        > 
        > ```
        > 
    - Install Docker with the command:

        ```bash
        sudo apt install docker-ce
        ```
    - Verify that the service is active with the command:

        ```bash
        sudo systemctl status docker
        ```

        > Expected output:
        > 
        > ```
        > ● docker.service - Docker Application Container Engine
        >      Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
        >      Active: active (running) since Tue 2020-05-19 17:00:41 UTC; 17s ago
        > TriggeredBy: ● docker.socket
        >        Docs: https://docs.docker.com
        >    Main PID: 24321 (dockerd)
        >       Tasks: 8
        >      Memory: 46.4M
        >      CGroup: /system.slice/docker.service
        >              └─24321 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
        > ```
        >

    - Configure the non-root user to allow them to run Docker with the command:

        ```bash
        sudo usermod -aG docker ${USER}
        ```
    - Restart the VM with the command:

        ```bash
        sudo reboot
        ```
    - Verify that the user has been added to the docker group correctly with the command:

        ```bash
        groups ${USER}
        ```

- **Install Docker-compose on the VM**
    - Install Docker-compose on the VM with the following command:

        ```bash
        sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
        ```
    - Change the execution permissions so that compose can be used by the non-root user:

        ```bash
        sudo chmod +x /usr/local/bin/docker-compose
        ```
    - Verify that Docker-compose was installed correctly on the VM with the command:

        ```bash
        docker-compose --version
        ```

## Build Inception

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