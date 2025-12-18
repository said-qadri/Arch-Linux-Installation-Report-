# WireGuard VPN Deployment Using Docker (Project 3)

**Student Name:** Said Qadri  
**Course:** CYB-3533 – System Administration  
**Project:** Secure WireGuard VPN Deployment  

---

## 1. Project Description

This project focuses on deploying a secure Virtual Private Network (VPN) using WireGuard in a cloud-based Linux environment. The VPN server was deployed using Docker and Docker Compose to simplify configuration and improve portability. The project includes configuring the server, generating VPN peers, securely connecting a mobile client, and validating encrypted communication through public IP verification. The lab demonstrates real-world skills in cloud infrastructure management, containerization, and secure network design.

---

## 2. System Architecture Overview

The VPN setup follows a client-server architecture. A WireGuard server runs inside a Docker container on a cloud-hosted Ubuntu server. A mobile device acts as a VPN client (peer) and establishes an encrypted tunnel to the server. Once connected, all client traffic is routed through the VPN server before accessing the public internet. This architecture ensures confidentiality, integrity, and secure data transmission over untrusted networks.

---

## 3. Cloud Infrastructure Setup

A virtual machine was provisioned on DigitalOcean using Ubuntu 24.04 LTS. The server was allocated one virtual CPU, 1 GB of RAM, and adequate disk storage to support Docker and WireGuard services. After deployment, Secure Shell (SSH) was used to remotely access and manage the system. The public IPv4 address assigned to the server was used as the WireGuard endpoint, allowing VPN clients to connect from external networks.

---

## 4. Operating System Preparation

Before deploying WireGuard, the operating system was updated to ensure all packages and dependencies were current. This step reduced the risk of compatibility or security issues. System updates were followed by verification that required networking services were running correctly. Preparing the OS in advance ensured a stable environment for container deployment.

---

## 5. Docker and Docker Compose Installation

Docker Engine was installed to enable containerized application deployment. Docker Compose was also installed to manage multi-container configurations and simplify service orchestration. After installation, both Docker and Docker Compose were verified by checking their versions and ensuring the Docker daemon was running. Using Docker allowed WireGuard to be deployed without manually installing kernel modules on the host system.

---

## 6. WireGuard Deployment Strategy

WireGuard was deployed using the LinuxServer WireGuard Docker image, which provides a pre-configured and well-maintained environment for running WireGuard in a container. This approach simplified the deployment process by automating key generation, peer management, and network configuration. The containerized setup also improves portability and makes future redeployment easier.

---

## 7. Docker Compose Configuration

A `docker-compose.yml` file was created to define the WireGuard service. The configuration included environment variables for user permissions, time zone, server public IP address, VPN port (UDP 51820), and the number of VPN peers. A persistent configuration directory was mounted to the container to ensure that cryptographic keys and peer configurations were not lost when the container restarted. The service was also configured to automatically restart unless manually stopped.

---

## 8. VPN Service Startup

After completing the Docker Compose configuration, the WireGuard service was launched in detached mode. During startup, Docker pulled the required image layers and initialized the VPN interface. The container began listening for incoming VPN connections on the configured UDP port. A container status check confirmed that the VPN service was active and running correctly.

---

## 9. Peer Configuration Generation

When the WireGuard container started for the first time, it automatically generated configuration files for each defined peer. Each peer configuration included a unique private key, a corresponding public key, an internal VPN IP address, and server connection information. These configuration files were reviewed to ensure accuracy and correctness before being used by client devices.

---

## 10. Secure Transfer of Peer Configuration

To configure a client device, the peer configuration file was securely transferred from the cloud server to a local system using Secure Copy Protocol (SCP). An initial file path issue was identified and corrected, after which the transfer completed successfully. Secure file transfer ensured that sensitive cryptographic material was not exposed during the process.

---

## 11. Mobile Client Configuration

The WireGuard mobile application was installed on a smartphone to act as a VPN client. Instead of manually entering configuration values, a QR code was generated on the server and scanned by the mobile application. This method automatically imported all required keys and settings, reducing the chance of configuration errors and improving setup efficiency.

---

## 12. VPN Tunnel Activation

Once the configuration was imported, the VPN tunnel was enabled on the mobile device. Activating the tunnel established an encrypted connection between the client and the server. From this point forward, all network traffic from the mobile device was securely tunneled through the WireGuard VPN server.

---

## 13. VPN Verification and Testing

To verify correct VPN functionality, a public IP address lookup was performed while the VPN tunnel was active. The reported IP address matched the public IPv4 address of the cloud server rather than the local network or cellular provider. This confirmed that traffic was successfully routed through the VPN tunnel.

---

## 14. Log Analysis and Validation

Additional validation was performed by reviewing WireGuard container logs and configuration directories. The logs displayed successful interface initialization, peer handshakes, and encrypted data transfers. These log entries provided evidence that the VPN tunnel was operating securely and reliably.

---

## 15. Troubleshooting and Lessons Learned

Several challenges were encountered during the project, including locating configuration directories inside the container and correcting file path issues during configuration transfer. These challenges were resolved through directory inspection and careful command execution. This process improved understanding of container file systems, VPN configuration workflows, and troubleshooting techniques.

---

## 16. Security Considerations

WireGuard provides modern cryptographic security with minimal attack surface. Running WireGuard inside a Docker container further isolates the VPN service from the host system. Using SSH key-based authentication and secure file transfer practices helped maintain the overall security of the deployment.

---

## 17. Conclusion

This project successfully demonstrated the deployment of a secure WireGuard VPN using Docker in a cloud environment. A mobile client was connected to the VPN, encrypted communication was verified, and logs confirmed stable operation. The lab provided valuable hands-on experience with cloud infrastructure, Docker-based deployments, secure networking, and system administration best practices.

---
