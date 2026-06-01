https://imgur.com/YOUR_UPLOADED_IMAGE_LINK

### Why additional elements are added:
* **3 Firewalls**: Added to secure the network by controlling inbound and outbound traffic. One protects the load balancer, and the other two protect Server 1 and Server 2 individually, blocking unauthorized ports and services.
* **SSL Certificate**: Added to establish encrypted HTTPS communication between the user's browser and the web stack, ensuring data confidentiality, integrity, and authenticity.
* **3 Monitoring Clients**: Installed on all three servers (load balancer, Server 1, Server 2) to collect metrics, logs, and trace data to monitor the health and performance of each individual host.

### Specifics about this infrastructure:
* **What are firewalls for**: Firewalls act as network security barriers that monitor, filter, and block incoming and outgoing network traffic based on configured security rules. They prevent unauthorized access, mitigate brute-force and DDoS attacks, and restrict communication only to allowed ports (e.g., ports 80/443 for web traffic).
* **Why the traffic is served over HTTPS**: Serving traffic over HTTPS ensures that communication is encrypted via SSL/TLS. This prevents eavesdropping, tampering, and man-in-the-middle attacks, protecting sensitive user data (like passwords, credit cards, or session cookies) while in transit.
* **What monitoring is used for**: Monitoring is used to observe the health, availability, performance, and capacity of the infrastructure in real-time. It provides visibility into resource usage (CPU, RAM, disk, network), tracks error rates, and generates automatic alerts to notify engineers of failures before they impact users.
* **How the monitoring tool collects data**: The monitoring client (agent/collector) runs as a daemon/service on each server. It periodically queries system-level statistics (via system APIs or files like `/proc`), reads application log files (such as Nginx access/error logs), collects database metrics, and pushes this aggregated data to a central monitoring service (e.g., Sumo Logic, Datadog) via an API client.
* **How to monitor web server QPS (Queries Per Second)**: To monitor QPS on the web server (Nginx), you can:
  1. Enable the Nginx stub status module (`stub_status`) to get real-time statistics on active connections and requests processed.
  2. Configure the monitoring client/agent to query this endpoint periodically or parse the Nginx access log file (e.g., counting lines written to `access.log` per second).
  3. Aggregate these values in the monitoring dashboard to graph requests per second over time and set up alerts if QPS drops below a healthy threshold or spikes excessively.

### Issues with this infrastructure:
* **Why terminating SSL at the load balancer level is an issue**: Terminating SSL at the load balancer means the traffic is decrypted at the load balancer and sent as unencrypted HTTP through the internal network to the backend servers. If an attacker gains access to the private network, they can sniff the unencrypted HTTP traffic containing sensitive user data.
* **Why having only one MySQL server capable of accepting writes is an issue**: The Primary database node remains the only node capable of executing writes. If this Primary database fails, the entire application becomes read-only, and users cannot perform actions like registering, posting, or updating their profiles, making it a single point of failure (SPOF) for writes.
* **Why having servers with all the same components (database, web server, and application server) might be a problem**: 
  * **Resource Contention**: The web server, application server, and database all compete for the same server resources (CPU, RAM, Disk I/O). A slow database query can exhaust memory, causing Nginx or the application to crash.
  * **Scalability Limitations**: Different components scale differently. The web server and application server can scale out horizontally (adding more instances), while databases are harder to scale and usually require more vertical scale (RAM, CPU). Having them on the same server makes it impossible to scale them independently, leading to inefficient resource utilization.
