# Build a Secure Google Cloud Network – Notes

## 1. Custom VPC Networks

A custom VPC network allows users to manually configure subnets and their IP address ranges.

Example:

```bash
# Create managementnet
gcloud compute networks create managementnet \
--subnet-mode=custom

# Create privatenet
gcloud compute networks create privatenet \
--subnet-mode=custom
```

## 2. Create Subnets

Subnets divide a VPC network into smaller IP address ranges.

```bash
# Create management subnet
gcloud compute networks subnets create managementsubnet-1 \
--network=managementnet \
--region=us-west1 \
--range=10.130.0.0/20

# Create private subnet 1
gcloud compute networks subnets create privatesubnet-1 \
--network=privatenet \
--region=us-west1 \
--range=172.16.0.0/24

# Create private subnet 2
gcloud compute networks subnets create privatesubnet-2 \
--network=privatenet \
--region=asia-east1 \
--range=172.20.0.0/20
```

## 3. Firewall Rules

Firewall rules control network traffic entering or leaving a VPC network.

Common protocols:

- ICMP: Network connectivity testing.
- TCP: Communication for SSH, HTTP and RDP.
- UDP: Connectionless communication.

Create a firewall rule:

```bash
gcloud compute firewall-rules create managementnet-allow-icmp-ssh-rdp \
--direction=INGRESS \
--priority=1000 \
--network=managementnet \
--action=ALLOW \
--rules=icmp,tcp:22,tcp:3389 \
--source-ranges=0.0.0.0/0
```

Create another firewall rule:

```bash
gcloud compute firewall-rules create privatenet-allow-icmp-ssh-rdp \
--direction=INGRESS \
--priority=1000 \
--network=privatenet \
--action=ALLOW \
--rules=icmp,tcp:22,tcp:3389 \
--source-ranges=0.0.0.0/0
```

## 4. Verify Networks and Firewall Rules

```bash
# List VPC networks
gcloud compute networks list

# List subnets
gcloud compute networks subnets list \
--sort-by=NETWORK

# List firewall rules
gcloud compute firewall-rules list \
--sort-by=NETWORK
```

## 5. Create VM Instances

VM instances can be connected to different VPC networks through their subnets.

```bash
# Create managementnet VM
gcloud compute instances create managementnet-vm-1 \
--zone=us-west1-a \
--machine-type=e2-micro \
--subnet=managementsubnet-1

# Create privatenet VM
gcloud compute instances create privatenet-vm-1 \
--zone=us-west1-a \
--machine-type=e2-micro \
--subnet=privatesubnet-1
```

## 6. Test Network Connectivity

The ping command is used to test whether one machine can communicate with another.

```bash
# Test external IP connectivity
ping -c 3 EXTERNAL_IP

# Test internal IP connectivity
ping -c 3 INTERNAL_IP
```

Important observations:

- VM instances in the same VPC can communicate using internal IP addresses when firewall rules permit.
- Different VPC networks are isolated by default.
- External IP connectivity depends on firewall rules and network configuration.

## 7. Multiple Network Interfaces

Multiple network interfaces allow a VM to connect directly to different VPC networks.

Example configuration:

- NIC 1: privatenet
- NIC 2: managementnet
- NIC 3: mynetwork

Example command structure:

```bash
gcloud compute instances create vm-appliance \
--zone=us-west1-a \
--machine-type=e2-standard-4 \
--network-interface=network=privatenet,subnet=privatesubnet-1 \
--network-interface=network=managementnet,subnet=managementsubnet-1 \
--network-interface=network=mynetwork,subnet=mynetwork
```

Note: Multiple network interfaces require non-overlapping subnet IP ranges and a machine type that supports the requested number of interfaces.

## 8. Important Concepts

- Custom VPC networks provide manual network configuration.
- Subnets define IP address ranges.
- Firewall rules control network traffic.
- Different VPC networks are isolated by default.
- Internal IP addresses support private network communication.
- Multiple NICs allow a VM to connect to multiple networks.

## Key Takeaways

A secure cloud network requires proper VPC design, subnet configuration, firewall rules and controlled communication between resources.

