# AWS CloudWatch Monitoring: EC2 Telemetry & Custom Dashboards

## Table of Contents
- [Introduction to Cloud Infrastructure Monitoring](#-introduction-to-cloud-infrastructure-monitoring)
- [Project Overview](#-project-overview)
- [Objective](#-objective)
- [Lab Specifications & Environment Baseline](#️-lab-specifications--environment-baseline)
- [Telemetry & Monitoring Architecture (ASCII Diagram)](#-telemetry--monitoring-architecture)
- [Step-by-Step Implementation](#-step-by-step-implementation)
  - [Phase 1: AWS Console Access & EC2 Target Provisioning](#phase-1-aws-console-access--ec2-target-provisioning)
  - [Phase 2: Security Group Rules & Automated Apache Bootstrapping](#phase-2-security-group-rules--automated-apache-bootstrapping)
  - [Phase 3: CloudWatch Service Navigation & Custom Dashboard Creation](#phase-3-cloudwatch-service-navigation--custom-dashboard-creation)
  - [Phase 4: Configuring CPU & Network Telemetry Widgets](#phase-4-configuring-cpu--network-telemetry-widgets)
  - [Phase 5: Live Telemetry Validation & Resource Cleanup](#phase-5-live-telemetry-validation--resource-cleanup)
- [Operational Takeaways & Monitoring Best Practices](#-operational-takeaways--monitoring-best-practices)
- [Disclaimer](#️-disclaimer)

---

## Introduction to Cloud Infrastructure Monitoring
**Amazon CloudWatch** is the native observability and monitoring service for AWS cloud resources and applications. By default, EC2 instances automatically emit host-level hypervisor metrics—such as CPU utilization, disk read/write operations, and network packet/byte throughput—to CloudWatch at 5-minute intervals (or 1-minute intervals when Detailed Monitoring is enabled).

Building centralized **Custom Dashboards** allows systems and security engineers to correlate compute load with network traffic spikes in real time, establish operational baselines, and detect anomalies such as cryptomining (sustained CPU spikes) or unauthorized data exfiltration (abnormal outbound network volume).

## Project Overview
This lab demonstrates how to deploy a monitored Linux virtual machine in AWS and build a dedicated CloudWatch observability dashboard from scratch. Using the **AWS Management Console**, an **Amazon Linux 2023** EC2 instance (`cloudwatch-vm`) is launched with an automated Apache HTTP web server script. Once running, a custom CloudWatch dashboard (`EC2-monitoring`) is configured with isolated telemetry widgets tracking CPU utilization, byte-level network throughput, and packet-level traffic before safely stopping and cleaning up all lab resources.

## Objective
1. Provision an Amazon Linux 2023 EC2 instance (`t3.micro`) configured with inbound SSH, HTTP, and HTTPS firewall rules.
2. Automate web server installation (`httpd`) during boot using EC2 User Data.
3. Build a custom Amazon CloudWatch dashboard (`EC2-monitoring`) filtered by a specific EC2 Instance ID.
4. Configure separate Number widgets for `CPUUtilization`, `NetworkIn`/`NetworkOut`, and `NetworkPacketsIn`/`NetworkPacketsOut`.
5. Execute proper cloud cost and resource hygiene by stopping the EC2 instance and deleting the CloudWatch dashboard after validation.

## Lab Specifications & Environment Baseline
* **Cloud Platform:** Amazon Web Services (AWS)
* **Region / Availability Zone:** `us-west-2` (US West - Oregon) / `us-west-2a`
* **EC2 Instance Name:** `cloudwatch-vm`
* **EC2 Instance ID:** `i-0be161a57444331e5`
* **Operating System:** Amazon Linux 2023 (Kernel 6.18, 64-bit x86, Free Tier eligible)
* **Compute Sizing:** `t3.micro` (2 vCPUs, 1 GiB Memory)
* **Security Group Rules:** Inbound TCP 22 (SSH), TCP 80 (HTTP), TCP 443 (HTTPS) from `0.0.0.0/0`
* **CloudWatch Dashboard Name:** `EC2-monitoring`
* **Monitored Metrics Namespace:** `AWS/EC2` -> `Per-Instance Metrics`

---

## Telemetry & Monitoring Architecture

```text
+---------------------------------------------------------------------------------------------------+
|                           AWS EC2 & CLOUDWATCH TELEMETRY ARCHITECTURE                             |
+---------------------------------------------------------------------------------------------------+

  [ EC2 Compute Instance: cloudwatch-vm ]                  [ Amazon CloudWatch Engine ]
  | Instance ID: i-0be161a57444331e5    |                  | Namespace: AWS/EC2       |
  | OS: Amazon Linux 2023 (t3.micro)    |                  | Region: us-west-2        |
  | Service: Apache httpd (Port 80/443) |                  +-------------+------------+
  +------------------+------------------+                                |
                     |                                                   |
                     |--- (1) Emits Hypervisor Metrics Every 5 Mins ---->|
                     |        - CPUUtilization (%)                       |
                     |        - NetworkIn / NetworkOut (Bytes)           |
                     |        - NetworkPacketsIn / NetworkPacketsOut     |
                     |                                                   v
                     |                                 +----------------------------------+
                     |                                 | Custom Dashboard: EC2-monitoring |
                     |                                 |----------------------------------|
                     |                                 | [Widget 1] CPUUtilization        |
                     |                                 | [Widget 2] NetworkIn/Out (Bytes) |
                     |                                 | [Widget 3] NetworkPacketsIn/Out  |
                     |                                 +-----------------+----------------+
                     |                                                   |
                     +<------------ (2) Teardown & Cleanup --------------+
                                    - Stop / Terminate EC2 Instance
                                    - Delete CloudWatch Dashboard
```

---

## Step-by-Step Implementation

### Phase 1: AWS Console Access & EC2 Target Provisioning

Signed into the AWS Management Console (`us-west-2` / Oregon region) and verified the **Console home** service overview.
<br>

![AWS Console Home](images/01-login-aws-dashboard.png)

Entered **EC2** into the global console search bar and selected **EC2 (Virtual Servers in the Cloud)**.
<br>

![Search EC2 Service](images/02-search-ec2.png)

Opened the **EC2 Instances** inventory dashboard and clicked **Launch instances** to start provisioning a new virtual machine.
<br>

![Open EC2 Instances Page](images/03-open-ec2-instance-page.png)

Assigned the instance name **`cloudwatch-vm`** and selected **Amazon Linux 2023 kernel-6.18 AMI** (`ami-026e6df3cef2faa3c`, 64-bit x86, Free tier eligible) as the operating system image.
<br>

![Configure Instance Name and OS](images/04-config-ec2-instance-select-os.png)

Selected the **`t3.micro`** instance type (2 vCPUs, 1 GiB memory) and navigated to the **Key pair (login)** section to associate an SSH key pair for remote terminal access.
<br>

![Select Instance Type and Key Pair](images/05-select-key-pair.png)

---

### Phase 2: Security Group Rules & Automated Apache Bootstrapping

Under **Network settings**, created a new Security Group (`launch-wizard-2`) with auto-assigned public IP enabled and allowed inbound **SSH (TCP 22)**, **HTTPS (TCP 443)**, and **HTTP (TCP 80)** traffic from anywhere (`0.0.0.0/0`).
<br>

![Configure Network Security Group](images/06-config-nsg.png)

Expanded **Advanced details** and added a Bash bootstrapping script inside **User data** to automatically update OS packages, install Apache (`httpd`), and start/enable the web service on boot:

```bash
#!/bin/bash
# Apache HTTP Server Installation Script on AWS EC2

echo "Updating system packages..."
sudo yum update -y

echo "Installing Apache HTTP Server..."
sudo yum install httpd -y

echo "Starting Apache service..."
sudo systemctl start httpd

echo "Enabling Apache service..."
sudo systemctl enable httpd
```

Clicked **Launch instance** to deploy the server.
<br>

![User Data Bash Script](images/07-bash-program-install-httpd.png)

Verified successful launch initiation via the green confirmation banner showing the newly generated Instance ID: **`i-0be161a57444331e5`**.
<br>

![Instance Launch Confirmation](images/08-instance-launched.png)

Returned to the **EC2 Instances** dashboard and confirmed `cloudwatch-vm` (`i-0be161a57444331e5`) was in the **Running** state within Availability Zone `us-west-2a` with Public IPv4 `44.249.51.68` and Private IPv4 `172.31.36.110`.
<br>

![EC2 Instance Dashboard Running](images/09-ec2-instance-dashboard.png)

---

### Phase 3: CloudWatch Service Navigation & Custom Dashboard Creation

Queried **CloudWatch** in the global AWS search bar and opened the **CloudWatch (Monitor Resources and Applications)** console.
<br>

![Search CloudWatch](images/10-search-cloudwatch.png)

Selected **Dashboards** from the left navigation pane and clicked **Create dashboard** under the Custom Dashboards tab.
<br>

![Open CloudWatch Dashboards](images/11-open-cloudwatch-dashboard.png)

Named the dashboard **`EC2-monitoring`** in the creation modal and clicked **Create dashboard** to open the widget workspace.
<br>

![Create EC2-monitoring Dashboard](images/12-create-cloudwatch-dashboard.png)

In the **Add widget** wizard, selected **CloudWatch** as the data source, **Metrics** as the data type, **Metrics Console** as the experience, and **Number** as the visualization type to display live metric values clearly.
<br>

![Configure CloudWatch Widget Type](images/13-config-cloudwatch.png)

---

### Phase 4: Configuring CPU & Network Telemetry Widgets

Selected the **EC2** namespace (43 metrics available in Oregon) inside the metric browser.
<br>

![Select EC2 Metric Namespace](images/14-select-service-to-monitor.png)

Opened **Per-Instance Metrics** and filtered by the specific EC2 Instance ID **`i-0be161a57444331e5`** (`cloudwatch-vm`), isolating all 23 telemetry metrics emitted by the target VM.
<br>

![Filter Metrics by EC2 Instance ID](images/15-search-ec2-instance-id.png)

Demonstrated multi-metric selection by checking five core metrics simultaneously (`CPUUtilization`, `NetworkPacketsOut`, `NetworkPacketsIn`, `NetworkOut`, and `NetworkIn`) to preview combined rendering before splitting them into clean, single-purpose widgets.
<br>

![Preview Bulk Metric Selection](images/16-can-select-bulk-or.png)

Repeated the widget creation workflow to build a dedicated network throughput widget tracking **`NetworkOut`** (`371 byte`) and **`NetworkIn`** (`372 byte`) for `cloudwatch-vm`.
<br>

![Configure Network Bytes Widget](images/17-repeat-steps-monitor-other-components.png)

Positioned the standalone **`CPUUtilization`** (`0.2 %`) Number widget across the top row of the **`EC2-monitoring`** dashboard.
<br>

![CPUUtilization Widget on Dashboard](images/18-all-monitoring-components.png)

Placed the **`NetworkIn, NetworkOut`** byte-throughput widget below the CPU panel so compute load and bandwidth utilization can be read independently.
<br>

![Separate CPU and Network Byte Widgets](images/19-seperate-components.png)

Created a third widget isolating packet-level network metrics (**`NetworkPacketsOut`** at `4.6` and **`NetworkPacketsIn`** at `4.6`) for `cloudwatch-vm`.
<br>

![Configure Network Packets Widget](images/20-seperate-components-2.png)

---

### Phase 5: Live Telemetry Validation & Resource Cleanup

Verified the complete **`EC2-monitoring`** dashboard displaying all three organized telemetry widgets (`CPUUtilization`, `NetworkIn/NetworkOut`, and `NetworkPacketsIn/NetworkPacketsOut`) on a single screen.
<br>

![Complete EC2-monitoring Dashboard](images/21-monitor-cpu-network.png)

After validating live telemetry collection, navigated back to the **EC2 Instances** console, selected `cloudwatch-vm` (`i-0be161a57444331e5`), and opened the **Instance state** menu to stop/terminate the virtual machine.
<br>

![EC2 Instance State Cleanup Menu](images/22-terminate-stop-instance.png)

Confirmed instance shutdown via the green banner: *"Successfully initiated stopping of i-0be161a57444331e5"*, halting ongoing EC2 compute charges.
<br>

![EC2 Instance Stopping Confirmation](images/23-instance-stopped.png)

Returned to the **`EC2-monitoring`** dashboard (which recorded final active telemetry spikes of `38.7 %` CPU utilization, `29.6 kB` outbound network traffic, and `1.31 K` inbound packets during shutdown) and clicked **Delete** in the **Delete this dashboard** confirmation modal to leave a clean AWS environment.
<br>

![Delete CloudWatch Dashboard](images/24-delete-cloudwatch-monitoring.png)

---

## Operational Takeaways & Monitoring Best Practices
* **Granular Widget Separation:** Separating CPU percentage, byte throughput, and packet counts into distinct widgets prevents unit scaling distortion and makes it easier to spot specific anomalies (such as high packet rates with low byte counts, which can indicate SYN floods or port scanning).
* **Resource Tagging & ID Filtering:** Filtering metrics by exact `InstanceId` (`i-0be161a57444331e5`) ensures dashboards remain accurate even when multiple instances share similar names in multi-server environments.
* **Proactive Alerting:** In production workflows, CloudWatch metric dashboards are paired with **CloudWatch Alarms** and **Amazon SNS** topics to automatically notify engineers via email or Slack when `CPUUtilization` exceeds threshold baselines (e.g., `> 80%` for 5 consecutive minutes).
* **Clean Teardown Hygiene:** Always stop or terminate test EC2 instances and delete unused custom dashboards after lab exercises to avoid unnecessary monthly AWS billing.

---

## Disclaimer
This lab was performed in an authorized personal AWS account strictly for cloud infrastructure monitoring, observability training, and educational documentation. All compute instances and monitoring dashboards were cleaned up immediately after testing.
