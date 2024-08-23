## Mandatory Tutorial  
> In this step-by-step tutorial, you will be guided from the initial configuration to the completion of the project, ensuring that all **_mandatory_** requirements are met.  

> First, we'll begin by building a [Virtual Machine](https://github.com/pin3dev/42_Inception/wiki/Host) (VM) that will serve as the primary host for the Inception project. This VM will provide the environment in which we'll configure each Docker service image, ensuring that all system components work together efficiently.

> Next, we'll configure each [Docker image](https://github.com/pin3dev/42_Inception/wiki/Dockers) individually for the essential services, including [Nginx](https://github.com/pin3dev/42_Inception/wiki/Nginx), [MariaDB](https://github.com/pin3dev/42_Inception/wiki/Mariadb), and [WordPress](https://github.com/pin3dev/42_Inception/wiki/Wordpress) with [PHP-FPM](https://github.com/pin3dev/42_Inception/wiki/PHP-FPM). Each service will be isolated within its own container, but all will be interconnected via an internal network, enabling secure and efficient communication between them.

> Additionally, we'll automate the maintenance of these services using Docker Compose. This will ensure that all containers are efficiently managed and maintained with minimal manual intervention. To further streamline this process, the Docker Compose commands will be integrated into the [Makefile](https://github.com/pin3dev/42_Inception/wiki/Makefile), offering a simple and standardized way to execute commands, thereby enhancing both ease of use and consistency across the project.

> To guarantee that the project adheres to the predefined standards, we'll incorporate several key refinements. [External communication](https://github.com/pin3dev/42_Inception/wiki/External-Port) will be restricted to port 443, while [internal communication](https://github.com/pin3dev/42_Inception/wiki/Internal-Ports-%26-Network) will occur through predefined ports, ensuring a secure and organized flow of data between services.

> We'll also establish [persistent volumes](https://github.com/pin3dev/42_Inception/wiki/Volumes) to store critical data, preventing data loss in the event of a container restart. To protect [sensitive information](https://github.com/pin3dev/42_Inception/wiki/Sensitive-Data), environment variables will be employed to mask credentials and other confidential data. This will be managed through the creation of a temporary [.env file](https://github.com/pin3dev/42_Inception/wiki/.env), securely storing these variables during deployment.

> By following these steps, you will ensure that your project is secure, reliable, and compliant with best practices in Docker and system administration.


   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Remarks)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Host)  