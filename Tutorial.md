## Mandatory Tutorial  
> In this step-by-step tutorial, you will be guided from the initial configuration to the completion of the project, ensuring that all **_mandatory_** requirements are met.  

> First, we'll start by building a [Virtual Machine](https://github.com/pin3dev/42_Inception/wiki/Host) (VM) that will serve as the main host for the Inception project. This VM will be the environment where we'll configure each Docker service image, ensuring that all components of the system work together efficiently.

> Next, we'll configure each [Docker image](https://github.com/pin3dev/42_Inception/wiki/Dockers) individually for the required services, such as [Nginx](https://github.com/pin3dev/42_Inception/wiki/Nginx), [MariaDB](https://github.com/pin3dev/42_Inception/wiki/Mariadb), and [WordPress](https://github.com/pin3dev/42_Inception/wiki/Wordpress) with [PHP-FPM](https://github.com/pin3dev/42_Inception/wiki/PHP-FPM). Each service will be isolated in its own container, but all will be connected to an internal network, allowing them to communicate with each other.

> Additionally, we'll automate the maintenance of these services using Docker Compose, ensuring that all containers are efficiently managed and maintained with minimal manual intervention. To further streamline this process, the Docker Compose commands will be integrated into the [Makefile](https://github.com/pin3dev/42_Inception/wiki/Makefile), providing a simple and standardized way to execute commands, enhancing both ease of use and consistency across the project.

> To ensure the project adheres to the predefined standards, we'll incorporate several key refinements. [External communication](https://github.com/pin3dev/42_Inception/wiki/External-Port) will be controlled exclusively through port 443, while [internal communication](https://github.com/pin3dev/42_Inception/wiki/Internal-Ports-%26-Network) will occur via predefined ports, ensuring secure and organized data flow between services.

> We'll also create [persistent volumes](https://github.com/pin3dev/42_Inception/wiki/Volumes) to store critical data, preventing loss in the event of a container restart. To safeguard [sensitive information](https://github.com/pin3dev/42_Inception/wiki/Sensitive-Data), environment variables will be used to mask credentials and other confidential data. This will be managed through the creation of a temporary [.env](https://github.com/pin3dev/42_Inception/wiki/.env) file, securely storing these variables during deployment.

> These steps will help ensure that your project is secure, reliable, and compliant with best practices in Docker and system administration.


   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Remarks)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Host)  