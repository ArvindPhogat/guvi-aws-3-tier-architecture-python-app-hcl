# 01. VPC & Core Networking Architecture

## Overview
The foundation of the three-tier architecture is a custom Virtual Private Cloud (VPC) provisioned in the **Asia Pacific (Mumbai) — `ap-south-1`** region (`vpc-0d5364775e5b6b765`). The network is segmented across two Availability Zones (**`ap-south-1a`** and **`ap-south-1b`**) into three distinct logical tiers: **Public (Web)**, **Private Application**, and **Private Database**.

## 1. VPC Configuration

| Parameter | Value | Description |
| :--- | :--- | :--- |
| **VPC ID / Name** | `vpc-0d5364775e5b6b765` (`project-wbs`) | Custom isolated virtual network |
| **Region** | `ap-south-1` (Mumbai) | Primary AWS deployment region |
| **IPv4 CIDR Block** | `10.0.0.0/16` | Provides 65,536 total IPv4 addresses |
| **Tenancy** | Default | Shared hardware tenancy |
| **DNS Resolution** | Enabled | Enables Amazon-provided DNS server resolution |
| **DNS Hostnames** | Enabled | Assigns public/private DNS hostnames to EC2 instances |

## 2. Subnet CIDR Allocation Plan
The `10.0.0.0/16 or we can use /19` CIDR block is segmented into six `/24` subnets (three per Availability Zone). Each `/24` subnet contains **256 total IPv4 addresses**, with **251 usable IP addresses** after accounting for the 5 IP addresses reserved by AWS in every subnet.

| Subnet Name | Subnet ID | Tier | Availability Zone | IPv4 CIDR | Usable IPs | Auto-Assign Public IP |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `public-web-1a` | `subnet-0f4f54cc670b293a5` | Public (Web / ALB) | `ap-south-1a` | `10.0.0.0/24` | 251 | Enabled |
| `public-web-1b` | `subnet-0cc293d7c0189f297` | Public (Web / ALB) | `ap-south-1b` | `10.0.1.0/24` | 251 | Enabled |
| `private-app-1a` | `subnet-0ffd85bad817aaae1` | Private (App / Internal ALB) | `ap-south-1a` | `10.0.2.0/24` | 251 | Disabled |
| `private-app-1b` | `subnet-0f70e6b3a0ddaf5c5` | Private (App / Internal ALB) | `ap-south-1b` | `10.0.3.0/24` | 251 | Disabled |
| `private-db-1a` | `subnet-0907c03544c4b23b9` | Private (Database) | `ap-south-1a` | `10.0.4.0/24` | 251 | Disabled |
| `private-db-1b` | `subnet-059ac9e53ba3d4aed` | Private (Database) | `ap-south-1b` | `10.0.5.0/24` | 251 | Disabled |

## 3. Gateways & Address Translation

| Resource Type | Resource Name / ID | Placement / Attachment | Purpose |
| :--- | :--- | :--- | :--- |
| **Internet Gateway (IGW)** | `igw-project-wbs` (`igw-0e203da2598bc59e9`) | Attached to `vpc-0d5364775e5b6b765` | Enables bidirectional internet traffic for the Internet-facing ALB (`web-public-alb`) and outbound NAT traffic. |
| **Elastic IP (EIP)** | NAT Elastic IP | Allocated in `ap-south-1` | Provides a static public IPv4 address for the NAT Gateway. |
| **NAT Gateway** | NAT Gateway (`ap-south-1`) | Deployed in public subnet (`ap-south-1a`) | Allows private application instances (`app-server-1a`) to initiate outbound internet connections (e.g., `dnf` updates, `pip` packages, SSM endpoints) while blocking unsolicited inbound internet traffic. |

## 4. Route Tables & Subnet Associations
Three dedicated route tables enforce traffic isolation between tiers:

### 4.1 Public Route Table (`rt-public-web` — `rtb-0dcd412d0063cf2d3`)
- **Associated Subnets:** `public-web-1a` (`10.0.0.0/24`), `public-web-1b` (`10.0.1.0/24`)

| Destination | Target | Status | Purpose |
| :--- | :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Active | Internal VPC communication |
| `0.0.0.0/0` | `igw-project-wbs` (`igw-0e203da2598bc59e9`) | Active | Routes internet-bound traffic via the Internet Gateway |

### 4.2 Private Application Route Table (`rt-private-app` — `rtb-091d2a5e35b7768d8`)
- **Associated Subnets:** `private-app-1a` (`10.0.2.0/24`), `private-app-1b` (`10.0.3.0/24`)

| Destination | Target | Status | Purpose |
| :--- | :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Active | Internal VPC communication |
| `0.0.0.0/0` | NAT Gateway | Active | Routes outbound internet traffic through the NAT Gateway |

### 4.3 Private Database Route Table (`rt-private-db` — `rtb-06f74779adbe3f796`)
- **Associated Subnets:** `private-db-1a` (`10.0.4.0/24`), `private-db-1b` (`10.0.5.0/24`)

| Destination | Target | Status | Purpose |
| :--- | :--- | :--- | :--- |
| `10.0.0.0/16` | `local` | Active | Strictly isolated to internal VPC traffic only (no internet route) |

## 5. Verification Checklist
-
