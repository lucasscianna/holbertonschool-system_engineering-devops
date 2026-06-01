# Web Infrastructure Design

This directory contains the design diagrams and detailed explanations for the web infrastructure tasks.

## Tasks Overview

### [0. Simple Web Stack](0-simple_web_stack)
A single-server infrastructure (LAMP stack) hosting `www.foobar.com` on IP `8.8.8.8`.
* **Components**: Nginx (Web Server), Application Server, MySQL Database.
* **Issues**: SPOF, downtime during maintenance, lack of scalability.

### [1. Distributed Web Infrastructure](1-distributed_web_infrastructure)
A three-server infrastructure with a load balancer for redundancy and scale.
* **Components**: HAproxy Load Balancer (Round Robin, Active-Active), 2 Web/App Servers, MySQL Primary-Replica cluster.
* **Issues**: Load balancer is a SPOF, no firewall, no HTTPS, no monitoring.

### [2. Secured and Monitored Web Infrastructure](2-secured_and_monitored_web_infrastructure)
A secured three-server web infrastructure serving encrypted traffic and monitored.
* **Components**: 3 Firewalls, SSL Certificate for HTTPS, 3 Sumo Logic Monitoring Clients.
* **Issues**: SSL terminated at the load balancer (unencrypted internal traffic), single write database node, resource contention (all components on the same server).

### [3. Scale Up](3-scale_up)
A fully decoupled, scaled-up web infrastructure.
* **Components**: Clustered active-active HAproxy load balancers, separated dedicated servers for Nginx, the application, and the MySQL database.
* **Benefits**: Independent scaling of each tier, elimination of load balancer SPOF.
