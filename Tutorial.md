## Mandatory Tutorial  
> In this step-by-step tutorial, you will be guided from the initial configuration to the completion of the project, ensuring that all **_mandatory_** requirements are met.  

> First, we'll start by building a Virtual Machine (VM) that will serve as the main host for the Inception project. This VM will be the environment where we'll configure each Docker service image, ensuring that all components of the system work together efficiently.

> Next, we'll configure each Docker image individually for the required services, such as Nginx, MariaDB, and WordPress. Each service will be isolated in its own container, but all will be connected to an internal network, allowing them to communicate with each other.

> Additionally, we'll implement automation for the maintenance of these services using Docker Compose. This will ensure that all containers are managed and maintained automatically, simplifying the process of restarting and updating the services.

> Finally, we'll configure all the services to work harmoniously as a single integrated system. External communication will be controlled, allowing access to the service exclusively through port 443, with security ensured by using TLS certificates in Nginx.

> This tutorial will detail each step of this process, from creating the VM to the final configuration of the services, ensuring that you have a robust, secure, and efficient infrastructure.

   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Remarks)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Host)  