https://imgur.com/YOUR_UPLOADED_IMAGE_LINK

### Why additional elements are added:
* **Second Load Balancer (HAproxy)**: Added to form a High Availability (HA) load balancer cluster with the existing load balancer. This eliminates the load balancer as a Single Point of Failure (SPOF). A tool like Keepalived or Corosync/Pacemaker is used to manage a Virtual IP (VIP) shared between the active and passive/active load balancers. If one fails, the other immediately assumes the VIP and handles all incoming traffic without service interruption.
* **Dedicated Web Server (Nginx)**: By hosting Nginx on its own dedicated server, we isolate the task of receiving HTTP/HTTPS requests, terminating SSL, and serving static files. It no longer competes with the application or database for CPU, RAM, and Disk I/O, allowing it to handle much higher volumes of traffic.
* **Dedicated Application Server**: Separating the application server (e.g., Gunicorn/Node.js) onto its own server ensures that heavy application code execution and processing of business logic do not slow down the web server or the database. We can scale the application layer horizontally by adding more application servers as compute demands increase.
* **Dedicated Database Server (MySQL)**: Running the database on its own dedicated server is critical for performance and data integrity. Databases are highly resource-intensive, requiring optimized RAM caching and fast disk operations (I/O). Placing MySQL on its own host prevents resource starvation from web/app processes and allows fine-tuning of the operating system specifically for database performance.

### Splitting Components (Web Server, Application Server, Database):
* **Web Server vs. Application Server**: 
  * The web server handles HTTP requests, serving static files directly (HTML, CSS, JS, images) and managing client connections.
  * The application server executes the backend application codebase, handles dynamic business logic, and communicates with the database to generate responses.
* **Benefits of Splitting Components**:
  * **Independent Scaling**: Each tier of the application (presentation, application, data) can be scaled independently. If database load increases, we can upgrade the database server or add read replicas. If web traffic increases, we can add more web servers.
  * **Improved Security**: We can apply stricter firewall rules. For example, the database server can be placed in a private subnet, allowing incoming database connections ONLY from the application server's IP address, completely hiding it from the public internet.
  * **Fault Isolation**: A memory leak or high CPU usage in the application server will not cause the web server or database server to crash, ensuring higher overall system reliability and uptime.
