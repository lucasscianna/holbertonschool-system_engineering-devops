https://imgur.com/YOUR_UPLOADED_IMAGE_LINK

### Specifics about this infrastructure:

* **What is a server**: A server is a physical or virtual machine that hosts software applications and data, processing requests and delivering data to other computers (clients) over a network (like the Internet or a local network).
* **What is the role of the domain name**: The domain name (e.g., `foobar.com`) provides a human-readable and easy-to-remember alias for the server's IP address (e.g., `8.8.8.8`). Instead of memorizing numerical IP addresses, users can use the domain name.
* **What type of DNS record www is in www.foobar.com**: The `www` in `www.foobar.com` can be configured as a CNAME (Canonical Name) record pointing to the root domain (`foobar.com`), or directly as an A record (Address record) mapping the host `www` directly to the server's IPv4 address (`8.8.8.8`).
* **What is the role of the web server**: The web server (e.g., Nginx) is responsible for receiving HTTP/HTTPS requests from clients, serving static content (like HTML, CSS, JS, and images), and forwarding dynamic requests to the application server (acting as a reverse proxy).
* **What is the role of the application server**: The application server executes the backend application logic (written in Python, Ruby, PHP, etc.), processes dynamic requests, communicates with the database, and returns the generated content back to the web server.
* **What is the role of the database**: The database (e.g., MySQL) stores, manages, and retrieves persistent data (such as user profiles, posts, products, and configurations) required by the application.
* **What the server is using to communicate with the computer of the user requesting the website**: The server communicates with the user's computer using the HTTP/HTTPS protocol, which runs on top of a TCP/IP connection.

### Issues with this infrastructure:

* **SPOF (Single Point of Failure)**: Since there is only one server running all components, any failure (hardware crash, power loss, database crash, or web server crash) will make the entire website completely unavailable.
* **Downtime when maintenance needed**: Doing maintenance tasks (like deploying new code, database schema migrations, or upgrading/restarting the web or app server) requires taking the services down temporarily, resulting in downtime for users.
* **Cannot scale if too much incoming traffic**: A single server has limited CPU, RAM, disk space, and network bandwidth. It cannot handle high volumes of traffic or concurrent requests (high QPS), causing slow responses or crashes due to resource exhaustion.
