https://imgur.com/YOUR_UPLOADED_IMAGE_LINK

### Why additional elements are added:
* **HAproxy Load Balancer**: Added to distribute incoming client traffic across multiple servers (Server 1 and Server 2), improving performance, increasing capacity, and providing redundancy at the web/app server layer.
* **Server 2**: Added to distribute the load and ensure redundancy. If Server 1 goes down, Server 2 can still handle requests, avoiding total downtime for the web and application servers.
* **MySQL Primary-Replica cluster**: Added to provide database redundancy and allow read-scaling. Writes go to the primary node, while reads can be distributed to the replica.

### Load Balancer:
* **Distribution Algorithm (Round Robin)**: The load balancer is configured with the Round Robin algorithm. This algorithm distributes client requests sequentially and evenly across the backend servers in a cyclic order (e.g., Request 1 to Server 1, Request 2 to Server 2, Request 3 to Server 1, etc.).
* **Active-Active vs Active-Passive**: 
  * The load balancer enables an **Active-Active** setup for the backend web/application servers because both Server 1 and Server 2 are actively receiving and processing traffic at the same time.
  * In an **Active-Active** setup, all nodes in the cluster actively handle requests.
  * In an **Active-Passive** setup, only one node (Active) handles traffic while the other node (Passive/Standby) remains idle, monitoring the active node and taking over only if the active node fails.

### Database:
* **Primary-Replica (Master-Slave) Cluster**: In a Primary-Replica cluster, the Primary node handles all write/update operations and updates its own database. These database changes are then replicated asynchronously (or semi-synchronously) to the Replica node(s), keeping them synchronized.
* **Primary vs Replica in regard to the application**:
  * **Primary (Master)**: The application performs all write operations (e.g., `INSERT`, `UPDATE`, `DELETE`) on this node.
  * **Replica (Slave)**: The application performs only read operations (e.g., `SELECT`) on this node. The Replica is read-only and does not accept write commands from the application.

### Issues with this infrastructure:
* **SPOF (Single Point of Failure)**: The load balancer (HAproxy) is a single point of failure. If HAproxy crashes or fails, no incoming traffic can reach the servers, causing the entire website to go offline. Also, the Primary database node is a SPOF for writes; if it fails, the application cannot save any new data.
* **Security Issues**:
  * **No Firewall**: There are no firewalls blocking unauthorized ports or scanning malicious traffic, making the servers vulnerable to attacks.
  * **No HTTPS**: Traffic between the client browser and the load balancer is sent unencrypted over HTTP. Sensitive data (like passwords or session tokens) can be easily intercepted using man-in-the-middle attacks.
* **No Monitoring**: There is no monitoring client or service tracking server health, performance, or errors, making it difficult to detect failures, analyze traffic spikes, or get alerted to issues in real-time.
