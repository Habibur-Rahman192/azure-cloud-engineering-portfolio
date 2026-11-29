<a id="azure-vnet-peering-routing-and-internal-load-balancing"></a>

# Azure VNet Peering, Routing and Internal Load Balancing (AZ-104 Week 5)

> A hands-on Azure lab where I explored VNet peering, user-defined routes, an internal Standard Load Balancer and the Azure tools I used to troubleshoot them.

---

<a id="table-of-contents"></a>

## Table of Contents

- [Why I Built This Lab](#why-i-built-this-lab)
- [What I Wanted to Learn](#what-i-wanted-to-learn)
- [Lab Environment](#lab-environment)
- [Architecture](#architecture)
- [Implementation](#implementation)
  - [Step 1 - Peer the Two Virtual Networks](#step-1)
  - [Step 2 - Deploy the Backend VMs](#step-2)
  - [Step 3 - Check VM Placement with Resource Graph](#step-3)
  - [Step 4 - Test Connectivity Across the Peering](#step-4)
  - [Step 5 - Create a Route Table](#step-5)
  - [Step 6 - Block Traffic with a Temporary Route](#step-6)
  - [Step 7 - Remove the Route and Confirm Recovery](#step-7)
  - [Step 8 - Start Web Servers on VM02 and VM03](#step-8)
  - [Step 9 - Create the Internal Load Balancer and Backend Pool](#step-9)
  - [Step 10 - Review the Network Security Group Rules](#step-10)
  - [Step 11 - Troubleshoot the Load Balancer Frontend](#step-11)
  - [Step 12 - Fix the Backend Port and Test Distribution](#step-12)
  - [Step 13 - Failover Test: Shut Down VM03](#step-13)
  - [Step 14 - Failover Test: Stop the Web Service on VM03](#step-14)
  - [Step 15 - Use Connection Troubleshoot in Network Watcher](#step-15)
  - [Step 16 - Check the Cost and Review the Public Load Balancer](#step-16)
- [Challenges During the Lab](#challenges-during-the-lab)
- [Key Takeaways](#key-takeaways)
- [Skills Practiced](#skills-practiced)

---

<a id="why-i-built-this-lab"></a>

## Why I Built This Lab

This is Week 5 of my 18-week AZ-104 study plan. I work as a Service Desk Analyst and I want to move into a Cloud Engineer role. Networking is one of the areas I wanted to get hands-on with, not just read about.

I wanted to see what happens when two networks are connected, when traffic is blocked on purpose, and when a load balancer sits in front of two servers. I also wanted real fault-finding practice, because things went wrong during the lab and I had to work out why.

The goal was simple:

> Connect two virtual networks, break and restore traffic on purpose, then put a load balancer in front of two web servers and prove it works.

<a id="what-i-wanted-to-learn"></a>

## What I Wanted to Learn

- Why address ranges must not overlap if two VNets are going to be peered
- How VNet peering works, and why it is not transitive
- How user-defined routes override Azure's system routes
- How to read effective routes on a network interface
- How an internal Standard Load Balancer is built: frontend, backend pool, health probe and rule
- How health probes decide which backend gets traffic
- How to troubleshoot a connection one layer at a time
- How to keep lab costs under control

<a id="lab-environment"></a>

## Lab Environment

| Component | Configuration |
|---|---|
| Subscription | `AZ104-subscription` |
| Region | `UK South` |
| Resource group | `rg-az104-lab-uksouth` |
| Management VNet | `vnet-az104-lab` (`10.10.0.0/16`) |
| Management subnet | `snet-management` (`10.10.1.0/24`) |
| Workload VNet | `vnet-az104-peer` (`10.20.0.0/16`) |
| Workload subnet | `snet-workload` (`10.20.1.0/24`) |
| Network security group | `nsg-az104-lab` (associated with both subnets) |
| Route table | `rt-az104-lab` (associated with `snet-management`) |
| Test VM | `vm-az104-lin01` (`10.10.1.4`) |
| Backend VMs | `vm-az104-lin02` (`10.20.1.4`) and `vm-az104-lin03` (`10.20.1.5`) |
| VM operating system | Ubuntu Server 24.04 LTS, no public IP addresses, SSH key authentication |
| Load balancer | `LB-az104-int` (internal, Standard SKU) |
| Frontend IP | `FE-az104-int` (`10.20.1.10`) |
| Backend pool | `BE-az104-linux` |
| Health probe | `probe-tcp-80` (TCP, port 80) |
| Load-balancing rule | `rule-http-80` (TCP, frontend port 80, backend port 80) |
| Monthly budget | `£10` |

<a id="architecture"></a>

## Architecture

```text
Resource group: rg-az104-lab-uksouth (UK South)

vnet-az104-lab (10.10.0.0/16)             vnet-az104-peer (10.20.0.0/16)
+-----------------------------+           +----------------------------------+
| snet-management             |           | snet-workload                    |
| 10.10.1.0/24                |  peering  | 10.20.1.0/24                     |
|                             | <-------> |                                  |
| vm-az104-lin01 (10.10.1.4)  |           | LB-az104-int frontend 10.20.1.10 |
| test client                 |           |   |-- vm-az104-lin02 10.20.1.4   |
| route table: rt-az104-lab   |           |   |-- vm-az104-lin03 10.20.1.5   |
+-----------------------------+           +----------------------------------+

nsg-az104-lab is associated with both subnets.
```

VM01 is the test client. It sends requests to the load balancer frontend, and the load balancer chooses between VM02 and VM03.

<a id="implementation"></a>

## Implementation

<a id="step-1"></a>

### Step 1 - Peer the Two Virtual Networks

I planned two address ranges that do not overlap: `10.10.0.0/16` for management and `10.20.0.0/16` for the workload. I created `vnet-az104-peer` with `snet-workload` and peered it with `vnet-az104-lab`.

**Screenshot**

![VNet peering showing Connected and Fully Synchronized](./01-vnet-peering-connected-fully-synchronized.png)

**What I Learned**

Overlapping address ranges stop VNets being peered, so the planning has to happen first. Peering is also non-transitive: if A is peered with B and B with C, A cannot reach C unless I peer them directly.

---

<a id="step-2"></a>

### Step 2 - Deploy the Backend VMs

I deployed `vm-az104-lin02` and `vm-az104-lin03` into `snet-workload` with no public IP addresses and SSH key authentication. The first VM size I tried was not available to my subscription, so I went through the size picker to find one that was.

**Screenshot**

![VM creation error saying the size is not available in UK South for this subscription](./02-vm02-create-size-not-available-for-subscription.png)

![VM size picker showing Copilot suggested sizes](./03-vm-size-picker-copilot-suggestions.png)

![VM size picker with the B-series sizes listed as not available](./04-vm-size-picker-b-series-not-available.png)

**Observation**

The error was `NotAvailableForSubscription` for `Standard_D2s_v3` in UK South. The B-series sizes I searched for were also in the "Size not available" group, and some were marked as retiring soon.

---

<a id="step-3"></a>

### Step 3 - Check VM Placement with Resource Graph

Once the VMs were deployed, I used Resource Graph Explorer to list each VM with its VNet and subnet. It was a quick way to confirm everything was in the network I expected.

**Screenshot**

![Resource Graph results listing the three VMs with their VNet and subnet](./05-resource-graph-vms-by-vnet-and-subnet.png)

**Result**

VM01 is in `vnet-az104-lab` and `snet-management`. VM02 and VM03 are in `vnet-az104-peer` and `snet-workload`.

---

<a id="step-4"></a>

### Step 4 - Test Connectivity Across the Peering

The backend VMs have no public IP addresses, so I used Azure Run Command to run tests from VM01. I checked whether VM01 could reach port 22 on VM02 across the peering.

```bash
nc -vz -w 5 10.20.1.4 22
```

**Screenshot**

![VM01 netcat test to VM02 port 22 succeeded](./06-vm01-nc-port-22-to-vm02-succeeded.png)

**Result**

The connection to `10.20.1.4` on port 22 succeeded. This only tests that the port is open. I did not log in to the VM.

---

<a id="step-5"></a>

### Step 5 - Create a Route Table

I created a route table called `rt-az104-lab` in UK South and associated it with `snet-management`. I left "Propagate gateway routes" set to No.

**Screenshot**

![Create Route Table page for rt-az104-lab](./07-create-route-table-rt-az104-lab.png)

![Route table associated with snet-management](./08-route-table-associated-with-snet-management.png)

**Why This Matters**

A route table does nothing until it is associated with a subnet. Every VM in that subnet then follows its routes.

---

<a id="step-6"></a>

### Step 6 - Block Traffic with a Temporary Route

I added a route called `Block-10.20.1.0` with the destination `10.20.1.0/24` and the next hop type `None`. Then I checked the effective routes on VM01 and repeated the port test.

```bash
nc -zv 10.20.1.4 22
```

**Screenshot**

![Route Block-10.20.1.0 with next hop type None](./09-route-block-10-20-1-0-24-next-hop-none.png)

![VM01 effective routes showing the user route above the default routes](./10-vm01-effective-routes-with-user-route.png)

![VM01 netcat test to VM02 port 22 timed out](./11-vm01-nc-port-22-to-vm02-timed-out.png)

**What I Learned**

The effective routes list shows the user route as the source for `10.20.1.0/24` with next hop `None`. The port test then timed out, so the route stopped the traffic even though the peering was still connected.

---

<a id="step-7"></a>

### Step 7 - Remove the Route and Confirm Recovery

I removed the temporary route and tested again. This time I used a plain bash check instead of `nc`.

```bash
timeout 3 bash -c '</dev/tcp/10.20.1.4/22' && echo OPEN || echo CLOSED
```

**Screenshot**

![VM01 TCP check to VM02 port 22 returned OPEN](./12-vm01-tcp-port-22-to-vm02-open.png)

![VM01 effective routes with no user route listed](./13-vm01-effective-routes-no-user-route.png)

**Result**

The check returned `OPEN`. The later effective routes screenshot shows only default routes, and `rt-az104-lab` is still associated with the NIC's subnet.

---

<a id="step-8"></a>

### Step 8 - Start Web Servers on VM02 and VM03

To give the load balancer something to balance, I started a simple Python web server on each backend VM. Each server returns the hostname of its VM.

```bash
cd /tmp
hostname > index.html
setsid nohup python3 -m http.server 80 >/dev/null 2>&1 &
sleep 1; curl -s http://localhost
```

Then I tested both backends directly from VM01.

```bash
echo "=== VM02 ==="
curl http://10.20.1.4

echo "=== VM03 ==="
curl http://10.20.1.5
```

**Screenshot**

![VM02 Run Command output returning vm-az104-lin02](./14-vm02-python-http-server-started.png)

![VM03 Run Command output returning vm-az104-lin03](./15-vm03-python-http-server-started.png)

![VM01 reaching both backends directly](./16-vm01-curl-vm02-and-vm03-directly.png)

**Key Detail**

Returning the hostname makes it easy to see which VM answered a request later. The direct tests show that VM01 can reach both backends without the load balancer.

---

<a id="step-9"></a>

### Step 9 - Create the Internal Load Balancer and Backend Pool

I created `LB-az104-int` as an internal Standard Load Balancer with the frontend IP `10.20.1.10` in `snet-workload`. I added a backend pool called `BE-az104-linux` containing the NICs of VM02 and VM03, and set up a TCP health probe on port 80.

**Screenshot**

![Add backend pool page with VM02 and VM03 selected](./17-lb-backend-pool-create-vm02-and-vm03.png)

![Backend pool listing both VMs with a rules count of 0](./18-lb-backend-pool-rules-count-0.png)

**Observation**

Both VMs show as running in the pool, but the rules count is 0. That means no load-balancing rule was using the pool yet.

---

<a id="step-10"></a>

### Step 10 - Review the Network Security Group Rules

I checked where `nsg-az104-lab` was applied and which rules it had. Traffic from the load balancer health probe and from the management network has to be allowed on port 80.

**Screenshot**

![nsg-az104-lab associated with snet-management and snet-workload](./19-nsg-az104-lab-associated-subnets.png)

![vm-az104-lin03-nsg attached to the VM03 network interface](./20-vm03-nsg-attached-to-network-interface.png)

![nsg-az104-lab inbound and outbound security rules](./21-nsg-az104-lab-security-rules.png)

**Key Detail**

The NSG is associated with two subnets and no network interfaces. It has an inbound rule allowing TCP 80 from the `AzureLoadBalancer` service tag, an inbound rule allowing TCP 80 from `10.10.0.0/16`, and an outbound rule allowing port 80. The VMs also have their own NSGs on their network interfaces, so there are two layers to check.

---

<a id="step-11"></a>

### Step 11 - Troubleshoot the Load Balancer Frontend

VM01 could reach VM02 and VM03 directly, but it could not reach the load balancer frontend at `10.20.1.10`. I worked through the layers in order: peering, NSG associations and rules, then the web servers listening on port 80. Those all checked out, so I moved on to the load balancer itself.

I also tried pinging the frontend IP from VM02. It showed 100 percent packet loss.

**Screenshot**

![Ping from VM02 to the frontend IP with 100 percent packet loss](./22-vm02-ping-lb-frontend-100-percent-loss.png)

![Backend pool now showing a rules count of 1](./23-lb-backend-pool-rules-count-1.png)

![Load-balancing rule with port 80 and backend port 69](./24-lb-rule-backend-port-69.png)

**What I Learned**

Ping was not a useful test here, because the load balancer rule handles TCP traffic on a port. The real fault was in the rule: the frontend port was 80 but the backend port was 69, so the load balancer was forwarding to a port nothing was listening on.

---

<a id="step-12"></a>

### Step 12 - Fix the Backend Port and Test Distribution

I changed the backend port on `rule-http-80` from 69 to 80, so it matches the port the Python servers use. I did not capture a screenshot of the saved rule, so the evidence for the fix is in the test results below. First I checked the health status, then I sent requests from VM01.

```bash
curl http://10.20.1.10
```

For a bigger sample I sent 30 requests and counted the answers.

```bash
for i in $(seq 1 30); do curl -s --max-time 3 http://10.20.1.10; done | sort | uniq -c
```

**Screenshot**

![Load-balancing rule health status with both backends Up](./25-lb-rule-health-both-backends-up.png)

![VM01 request to the frontend IP returning vm-az104-lin03](./26-vm01-curl-lb-frontend-returns-lin03.png)

![30 requests through the load balancer answered by both backends](./27-vm01-curl-30-requests-both-backends-respond.png)

**Result**

Both backends answered through `10.20.1.10`: 28 responses came from `vm-az104-lin02` and 2 from `vm-az104-lin03`. The split is not even. The load balancer chooses a backend using a hash of the connection details, so it is not strict round robin, and a small sample from one client can lean one way.

---

<a id="step-13"></a>

### Step 13 - Failover Test: Shut Down VM03

To test failover, I shut down VM03 and left VM02 running. Then I sent six requests from VM01 to the frontend IP.

```bash
for i in 1 2 3 4 5 6; do curl -s --max-time 3 http://10.20.1.10; done
```

**Screenshot**

![Load-balancing rule health status listing only vm-az104-lin02](./28-lb-rule-health-vm03-off-only-lin02-listed.png)

![Six requests through the load balancer all answered by vm-az104-lin02](./29-vm01-curl-six-requests-all-lin02.png)

**Observation**

The health panel only listed `vm-az104-lin02`, which was Up. The panel says no information is shown for a VM that is not operational. All six requests were answered by VM02.

---

<a id="step-14"></a>

### Step 14 - Failover Test: Stop the Web Service on VM03

For a second failover test I kept VM03 powered on and stopped only its Python web server. I confirmed port 80 was no longer listening, then checked the health status from the Azure portal.

```bash
sudo kill 1156
echo "=== Checking port 80 ==="
sudo ss -ltnp | grep ':80' || echo "HTTP service stopped"
echo "=== Testing local HTTP ==="
curl --connect-timeout 3 http://localhost
```

The number `1156` was the process ID of the Python server on that VM. After that I tried a request loop from VM01.

```bash
for i in {1..10}; do
  echo "Request $i:"
  curl -s --connect-timeout 5 http://10.20.1.10
  echo ""
  sleep 2
done
```

**Screenshot**

![VM03 port 80 no longer listening and local curl refused](./30-vm03-http-service-stopped-connection-refused.png)

![Load-balancing rule health status with VM02 Up and VM03 Down](./31-lb-rule-health-lin02-up-lin03-down.png)

![Request loop from VM01 answered by vm-az104-lin02](./32-vm01-curl-loop-brace-range-printed-literally.png)

**Why This Matters**

VM03 was still powered on, but the health probe marked it Down with a TCP probe timeout, and the request I sent was answered by VM02. This shows the probe checks the service, not just whether the VM is running. The loop printed `Request {1..10}:` once instead of counting, because the shell used by Run Command did not expand the range. I used `seq` for the later test.

---

<a id="step-15"></a>

### Step 15 - Use Connection Troubleshoot in Network Watcher

I used Connection troubleshoot in Network Watcher to test from VM01 to VM02 and then to VM03. It runs a connectivity test, NSG checks, a next hop check and a port check. I also had a read-only look at Connection Monitor.

**Screenshot**

![Connection troubleshoot from VM01 to VM02 with every test passing](./33-connection-troubleshoot-vm01-to-vm02-reachable.png)

![Connection troubleshoot from VM01 to VM03 showing Unreachable and No Connection](./34-connection-troubleshoot-vm01-to-vm03-unreachable.png)

![Connection troubleshoot from VM01 to VM03 showing Reachable](./35-connection-troubleshoot-vm01-to-vm03-reachable.png)

**Observation**

In the unreachable run, the NSG checks passed and the next hop was `VirtualNetworkPeering` with a system route. Only the connectivity test and the destination port check failed. That pattern points to the destination port or the service, not to routing or the NSG. It lines up with VM03's web service being stopped. The third run, against VM03 again, shows Reachable.

---

<a id="step-16"></a>

### Step 16 - Check the Cost and Review the Public Load Balancer

I did not deploy a Public Load Balancer. I read how one works and checked the pricing page instead, so I would not pay for a resource I did not need or expose the lab to the internet.

**Screenshot**

![Standard Load Balancer pricing, regional tier](./36-standard-load-balancer-pricing.png)

**Key Detail**

The pricing page lists `£0.019` per hour for the first 5 rules, plus `£0.004` per GB of data processed. My own calculation is about £13.70 for 30 days if the load balancer is left running, which is more than my £10 monthly budget. That is why I time-box load balancer labs.

---

<a id="challenges-during-the-lab"></a>

## Challenges During the Lab

- The VM size I first picked was not available to my subscription in UK South, so I had to find another size.
- VM01 could reach both backends directly but not the load balancer frontend. The cause was the backend port set to 69 instead of 80.
- I tried to test the frontend with ping, which does not work for a load balancer rule.
- The VMs have their own NSGs as well as the subnet NSG, so there are two places to check.
- My first request loop did not run properly because Run Command did not expand `{1..10}`.
- The 30-request test was uneven (28 and 2), and I had to understand why before deciding it was working.

Each of these made me slow down, test one layer at a time and look at the evidence before changing anything.

<a id="key-takeaways"></a>

## Key Takeaways

This lab showed me how many separate pieces have to line up before traffic reaches a server in Azure.

The biggest lessons I took away were:

- Plan address ranges before building, because overlapping ranges block peering
- Peering is non-transitive
- A user-defined route with next hop `None` overrides the default route and stops traffic
- A load balancer rule has two ports, and a wrong backend port breaks traffic even when the health probe is Up
- The health probe checks the service on its port, not just whether the VM is on
- A load balancer picks a backend using a hash, so results from a small test can look uneven
- Network Watcher shows which layer is failing: routing, NSG or the destination port
- Pricing is worth checking before deploying, because a load balancer can cost more than my monthly budget

<a id="skills-practiced"></a>

## Skills Practiced

<a id="networking"></a>

### Networking

- Planning non-overlapping address ranges
- Creating and checking VNet peering
- System routes, user-defined routes and effective routes
- Network security groups at subnet and NIC level

<a id="load-balancing"></a>

### Load Balancing

- Internal Standard Load Balancer
- Frontend IP, backend pool, health probe and load-balancing rule
- Testing failover with a stopped VM and a stopped service

<a id="troubleshooting"></a>

### Troubleshooting

- Working through layers in order
- Finding a wrong backend port in a rule
- Reading Connection troubleshoot results

<a id="linux-and-command-line"></a>

### Linux and Command Line

- Python `http.server`, `curl`, `nc` and `ss`
- Shell loops and counting results with `sort` and `uniq`

<a id="azure-tools"></a>

### Azure Tools

- Azure Portal
- Azure Run Command
- Resource Graph Explorer
- Network Watcher

<a id="cost-awareness"></a>

### Cost Awareness

- Reading the pricing page before deploying
- Avoiding resources I did not need
