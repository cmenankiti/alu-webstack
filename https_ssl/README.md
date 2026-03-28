# HTTPS SSL - Infrastructure Security

This project focuses on securing web infrastructure by configuring **DNS records**, implementing **SSL/TLS Termination** using HAProxy and Certbot, and enforcing **HTTPS redirection** to ensure all traffic to **cmenankiti.tech** is encrypted.

## Concepts Covered
* **DNS Management:** Mapping subdomains to specific infrastructure IPs.
* **SSL/TLS Termination:** Decrypting traffic at the load balancer to reduce CPU load on backend servers.
* **Domain Redirection:** Using HTTP 301 status codes to enforce secure connections.
* **Bash Automation:** Scripting DNS audits using `dig` and `awk`.

---

## Files & Tasks

### 0. World Wide Web
A Bash script that audits the domain zone and displays information about subdomains. It ensures the infrastructure is correctly mapped before deploying security certificates.

* **File:** `0-world_wide_web`
* **Usage:**
    ```bash
    ./0-world_wide_web cmenankiti.tech
    ./0-world_wide_web cmenankiti.tech web-01
    ```
* **Requirements:** Uses a Bash function and `awk` to parse `dig` output for `A` records.

### 1. HAProxy SSL Termination
Configuring HAProxy (v1.5+) to handle encrypted traffic on Port 443. This setup decrypts requests at the load balancer and passes them to the backend Nginx servers via Port 80.

* **File:** `1-haproxy_ssl_termination`
* **Key Configuration:**
    * HAProxy listening on port **443**.
    * SSL certificate generated via **Certbot**.
    * Combined `.pem` file located at `/etc/haproxy/certs/`.

### 2. No Loophole in Your Website Traffic
Enforcing a "Secure by Default" policy by automatically redirecting all unencrypted HTTP traffic (Port 80) to HTTPS (Port 443).

* **File:** `2-redirect_http_to_https`
* **Implementation:**
    * Returns a **301 Moved Permanently** status.
    * **Logic:** `http-request redirect scheme https code 301 if !{ ssl_fc }`

---

## Setup Instructions

### 1. DNS Records
Configure the following **A records** in the `.tech` domain management panel:

| Subdomain | Points to | Destination |
| :--- | :--- | :--- |
| `www` | lb-01 IP | Load Balancer |
| `lb-01` | lb-01 IP | Load Balancer |
| `web-01` | web-01 IP | Web Server 01 |
| `web-02` | web-02 IP | Web Server 02 |

### 2. SSL Certificate Generation
On the **lb-01** server, run the following to generate and prepare the certificate for HAProxy:

```bash
# Generate cert using Certbot standalone mode
sudo certbot certonly --standalone -d www.cmenankiti.tech

# Combine Fullchain and Privkey for HAProxy requirements
sudo mkdir -p /etc/haproxy/certs
sudo bash -c "cat /etc/letsencrypt/live/www.cmenankiti.tech/fullchain.pem /etc/letsencrypt/live/www.cmenankiti.tech/privkey.pem > /etc/haproxy/certs/www.cmenankiti.tech.pem"

# Secure the certificate file
sudo chmod 600 /etc/haproxy/certs/www.cmenankiti.tech.pem
