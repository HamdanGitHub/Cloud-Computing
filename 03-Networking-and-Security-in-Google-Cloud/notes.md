# Networking & Security in Google Cloud – Notes

## 1. Cloud Networking Fundamentals

Cloud networking allows different cloud resources to communicate with each other through virtual networks.

Important concepts:

- **IP Address:** Identifies a device or resource on a network.
- **Public IP:** Allows communication over the internet.
- **Private IP:** Used for communication within private networks.
- **Subnet:** Divides a network into smaller IP address ranges.
- **Firewall:** Controls incoming and outgoing network traffic.

## 2. Virtual Private Cloud (VPC)

A VPC is a virtual network that provides networking for Google Cloud resources.

Types of VPC networks:

- **Auto Mode:** Automatically creates subnets in available regions.
- **Custom Mode:** Allows users to manually create and configure subnets.

Important commands:

```bash
# List VPC networks
gcloud compute networks list

# Create a custom VPC network
gcloud compute networks create privatenet \
--subnet-mode=custom

# Create a subnet
gcloud compute networks subnets create privatesubnet-1 \
--network=privatenet \
--region=us-west1 \
--range=172.16.0.0/24

# List subnets
gcloud compute networks subnets list
```

## 3. Firewall Rules

Firewall rules control network traffic entering or leaving VM instances.

Common protocols:

- ICMP – Used for network connectivity testing (ping).
- TCP – Used by services such as SSH and HTTP.
- UDP – Used by services such as DNS.

Example:

```bash
# Create a firewall rule
gcloud compute firewall-rules create allow-ssh \
--direction=INGRESS \
--priority=1000 \
--network=privatenet \
--action=ALLOW \
--rules=tcp:22 \
--source-ranges=0.0.0.0/0

# List firewall rules
gcloud compute firewall-rules list

# Describe a firewall rule
gcloud compute firewall-rules describe allow-ssh
```

## 4. Compute Engine Networking

VM instances can be connected to different VPC networks through their network interfaces.

Important commands:

```bash
# List VM instances
gcloud compute instances list

# Describe a VM
gcloud compute instances describe VM_NAME \
--zone=ZONE

# Create a VM
gcloud compute instances create VM_NAME \
--zone=us-west1-a \
--machine-type=e2-micro \
--subnet=SUBNET_NAME
```

## 5. Network Connectivity

Connectivity between VM instances depends on their network configuration and firewall rules.

Important points:

- Instances in the same VPC can communicate using internal IP addresses when firewall rules allow it.
- Instances in separate VPC networks cannot communicate through internal IP addresses by default.
- Public IP addresses can allow communication over the internet when firewall rules permit it.
- VPC networks are isolated by default.

Testing connectivity:

```bash
# Ping another VM using its external IP
ping -c 3 EXTERNAL_IP

# Ping another VM using its internal IP
ping -c 3 INTERNAL_IP
```

## 6. Multiple Network Interfaces

A VM can have multiple network interfaces (NICs) connected to different VPC networks.

This allows the VM to communicate with multiple networks directly.

Important requirements:

- Subnet IP ranges must not overlap.
- The VM machine type must support the required number of network interfaces.
- Each network interface must connect to a valid subnet.

## 7. Cloud Load Balancing

Load balancing distributes incoming traffic across multiple backend resources.

Main types:

- Network Load Balancer
- Application Load Balancer (HTTP/HTTPS)

Benefits:

- Improves application availability.
- Distributes traffic.
- Supports scalability.
- Helps prevent a single server from handling all requests.

## 8. Monitoring and Logging

Google Cloud provides tools to monitor resources and troubleshoot problems.

- **Cloud Monitoring:** Monitors resource performance and health.
- **Cloud Logging:** Collects and stores logs.
- **Tracing:** Helps understand request execution.
- **Debugging:** Helps identify application problems.

## 9. Important Commands Summary

```bash
# List networks
gcloud compute networks list

# List subnets
gcloud compute networks subnets list

# List firewall rules
gcloud compute firewall-rules list

# List VM instances
gcloud compute instances list

# List zones
gcloud compute zones list

# Check active project
gcloud config get-value project

# Check active account
gcloud config get-value account
```

## Key Takeaways

- VPC networks provide private networking for Google Cloud resources.
- Subnets define IP address ranges within networks.
- Firewall rules control network traffic.
- Separate VPC networks are isolated by default.
- Multiple network interfaces allow a VM to connect to different networks.
- Load balancing distributes traffic between backend resources.
- Monitoring and logging help maintain cloud infrastructure.

