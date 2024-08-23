## 🖥️ Inception Project Architecture

### The Host: Your Virtual Machine (VM)

> In the Inception project, your host environment is a Virtual Machine (VM). This VM acts as the physical server or host machine where your Docker containers will run. The VM simulates a real server environment, providing the necessary resources (CPU, memory, network interfaces) for the Docker containers to operate.

### What are Docker Containers?

> Docker is a platform that allows you to package and run applications in isolated environments called containers. Each container is lightweight, includes the application and its dependencies, and runs independently from other containers. Containers share the same OS kernel but operate in separate user spaces, ensuring isolation from each other and the host system.

### Network Isolation and Docker Networking

> Network isolation is a critical aspect of this project. Docker creates its own network layer, allowing containers to communicate with each other while keeping them isolated from the host's network and other Docker networks.  
> In the Inception project, Docker Compose is used to create and manage this isolated network. By default, Docker Compose will create a bridge network where all your containers can communicate internally using service names, without exposing those services directly to the host machine's network.

### How Network Requests Work

> When a request is made from outside the VM (for example, from your web browser), it must pass through several layers before reaching the appropriate service inside the Docker containers. Here’s how the process works:

1. **_Incoming Request to the Host VM_**:  
   > > > The first point of contact for an incoming HTTP or HTTPS request (e.g., accessing `https://yourdomain.com`) is the host VM. The VM listens on its public IP address or domain name, and the request is directed to port 443 (for HTTPS).

2. **_Port Forwarding to Docker_**:  
    > > > The VM is configured to forward incoming requests on port 443 to the Nginx container running inside Docker. This is achieved through Docker's port mapping feature, which forwards traffic from a specific port on the host (443 in this case) to the corresponding port in the container (also 443 for Nginx).

3. **_Nginx Handles the Request_**:  
    > > > Nginx is a web server and reverse proxy that listens for incoming web traffic. When the request reaches the Nginx container via port 443, Nginx processes the request based on its configuration. This configuration will include rules on how to handle requests, such as directing them to the WordPress container or serving static content.

4. **_Routing the Request to WordPress_**:
    > > - **WordPress Application**: If the request is for the website (e.g., accessing a WordPress page), Nginx routes the request to the WordPress container. The WordPress container is running an instance of WordPress, which is a PHP-based content management system (CMS).
    > > - **PHP Processing**: Inside the WordPress container, the PHP interpreter is responsible for processing the WordPress code. When a request is received, WordPress executes PHP scripts to generate dynamic content. This could involve fetching data from the database, processing user input, or generating HTML to send back to the client.

5. **_Database Interaction with MariaDB_**:
   > > - **Querying the Database**: If WordPress requires data from the database (e.g., loading a blog post or user information), it sends a query to the MariaDB container. The MariaDB container is running the MariaDB database server, which manages all the data for the WordPress site.
   > > - **Returning Data**: MariaDB processes the query and returns the requested data to the WordPress container, where PHP continues processing and prepares the response.

6. **_Response Back to the Client_**:
   > > - After WordPress, with the help of PHP, has fully processed the request and possibly retrieved data from MariaDB, it sends the generated content (such as an HTML page) back to the Nginx container.
   > > - **Nginx then forwards this response through the Docker network, back to the host VM, and finally out to the client’s browser.**

### 🔂 Summary of the Flow:

- **Request**: Client → Host VM (port 443) → Nginx (Docker container) → WordPress (Docker container) → PHP processes → MariaDB (Docker container).
- **Response**: MariaDB → PHP (WordPress) → Nginx → Host VM → Client.

<p align="center">
  <img src="https://github.com/pin3dev/42_Cursus/blob/474160c4eb47d0f801339f7d2578f8b8882b816a/assets/Inception/Tutorial/Inception_Flow.gif" width="600" height="600" />
</p>

### Docker Network Isolation:

> All internal communication between containers happens within Docker's isolated network. Containers can only access each other via their internal Docker-assigned IPs or by service names defined in Docker Compose.  
Only specific ports (like 443 for HTTPS) are exposed to the host VM, ensuring that services within Docker containers are not directly accessible from the outside unless explicitly configured.

This architecture ensures that your services are securely isolated, can communicate effectively within their own network, and are accessible from outside in a controlled and secure manner.

   [⏮️ *Previous*](https://github.com/pin3dev/42_Inception/wiki/Problem)  
   [*Next* ⏭️](https://github.com/pin3dev/42_Inception/wiki/Tutorial) 