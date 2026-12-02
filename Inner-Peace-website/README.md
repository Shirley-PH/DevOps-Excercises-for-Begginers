# AWS Deployment: Inner Peace Website

This project demonstrates how to deploy a static website on Amazon EC2, create a reusable EC2 image and launch template, and distribute traffic with an Application Load Balancer (ALB).

The website template is based on the Inner Peace template by Tooplate. An Apache HTTP Server, also known as Apache2 or HTTPD, is used to serve the files.

## AWS architecture

The deployment uses the following AWS resources:

1. An EC2 instance for the initial website deployment.
2. An Amazon Machine Image (AMI) containing the configured EC2 instance.
3. A launch template that uses the AMI to create additional EC2 instances.
4. A target group that identifies the EC2 instances serving the website.
5. An Application Load Balancer that receives public traffic and forwards it to healthy instances.
6. Security groups that control network traffic to and from the EC2 instances and load balancer.

## Prerequisites

- An AWS account with permission to create EC2 instances, AMIs, launch templates, security groups, target groups, and load balancers.
- Access to the AWS Management Console.
- A key pair if SSH access to the EC2 instances is required.
- The EC2 instances must be in a subnet with internet access for downloading the website template.
- The AWS region and virtual private cloud (VPC) must be selected consistently during setup.

## Step 1: Create and configure an EC2 instance

### 1. Launch an EC2 instance

1. Open the EC2 service in the AWS Management Console.
2. Select **Launch instance**.
3. Enter a name for the instance, such as `Inner-Peace-Web`.
4. Select a supported Linux Amazon Machine Image.
5. Choose an instance type, such as `t2.micro` or `t3.micro`, where eligible for the AWS Free Tier.
6. Select or create a key pair if SSH access is needed.
7. Configure the network and select a VPC and subnet.
8. Create or select a security group that allows:
   - SSH on port 22 from your approved IP address, if SSH access is required.
   - HTTP on port 80 from the Application Load Balancer security group.

Do not expose SSH to the entire internet unless it is required for an authorized and controlled administrative workflow.

### 2. Run the deployment script

The following script detects whether the EC2 instance uses a Red Hat-based or Debian-based package manager. It installs Apache, downloads the website template, copies the files to the Apache web directory, starts the service, and removes temporary files.

Paste the script into the **User data** section when launching the EC2 instance. AWS runs user data only during the first instance initialization.

```bash
#!/bin/bash

set -e

URL="https://www.tooplate.com/zip-templates/2143_inner_peace.zip"
ART_NAME="2143_inner_peace"
TEMPDIR="/tmp/webfiles"

if command -v dnf >/dev/null 2>&1; then
    PACKAGE_MANAGER="dnf"
    PACKAGES="httpd wget unzip"
    SERVICE="httpd"
elif command -v yum >/dev/null 2>&1; then
    PACKAGE_MANAGER="yum"
    PACKAGES="httpd wget unzip"
    SERVICE="httpd"
else
    PACKAGE_MANAGER="apt"
    PACKAGES="apache2 wget unzip"
    SERVICE="apache2"

    sudo apt-get update
fi

echo "Installing required packages..."
if [ "$PACKAGE_MANAGER" = "apt" ]; then
    sudo apt-get install -y $PACKAGES
else
    sudo $PACKAGE_MANAGER install -y $PACKAGES
fi

echo "Starting and enabling Apache..."
sudo systemctl enable --now "$SERVICE"

echo "Downloading and deploying the website..."
mkdir -p "$TEMPDIR"
cd "$TEMPDIR"

wget -O "$ART_NAME.zip" "$URL"
unzip -q "$ART_NAME.zip"
sudo rm -rf /var/www/html/*
sudo cp -r "$ART_NAME"/* /var/www/html/

echo "Restarting Apache..."
sudo systemctl restart "$SERVICE"

echo "Cleaning temporary files..."
rm -rf "$TEMPDIR"

sudo systemctl status "$SERVICE" --no-pager
sudo ls -la /var/www/html/
```

For a Windows local machine, use PowerShell or the AWS Systems Manager **Session Manager** instead of the script's Bash commands.

After the instance has finished initializing, copy its public IPv4 address and open:

```text
http://<EC2-PUBLIC-IP-ADDRESS>
```

If the website is not available:

- Confirm that the Apache service is running.
- Confirm that the EC2 instance security group allows inbound HTTP traffic on port 80.
- Confirm that the EC2 instance has a public IPv4 address or is reachable through your configured network path.
- Check the EC2 instance system log and Apache service status.

The initial website should look similar to the following:

![Deployed Inner Peace website](Inner-place-html.png)

## Step 2: Create an AMI

An Amazon Machine Image (AMI) creates a reusable snapshot of an EC2 instance, including its configuration and installed applications.

1. Open the EC2 **Instances** page.
2. Select the configured EC2 instance.
3. Open **Actions**.
4. Under **Image and templates**, select **Create image**.
5. Enter an image name and, optionally, a description.
6. Configure the image settings and select **Create image**.

To check the AMI status:

1. Open **EC2 > Images > AMIs**.
2. Confirm that the new AMI has the status `Available`.

Do not create instances from an AMI until it is available.

## Step 3: Create a launch template

A launch template stores the instance configuration so that additional EC2 instances can be created consistently.

1. Open **EC2 > Launch Templates**.
2. Select **Create launch template**.
3. Enter a launch template name and description.
4. Select the AMI created in the previous step.
5. Select an instance type.
6. Select or create a key pair if SSH access is required.
7. Select the appropriate network settings and security group.
8. Add the required tags.
9. Review the configuration and select **Create launch template**.

Launch template security settings are stored in the template. If the security group is changed later, verify that new instances use the intended updated configuration.

### Launch instances from the template

1. Select the launch template.
2. Open **Actions** and select **Launch instance from template**.
3. Review the template settings and make any required changes.
4. Launch the instance.

The new instances will appear on the EC2 **Instances** page after initialization. This example uses two instances named `web001` and `web002`.

![Two EC2 instances created from the launch template]({289068C6-E335-4986-8DF2-C347E1F0D648}.png)

## Step 4: Create a target group

A target group identifies where the Application Load Balancer sends traffic.

1. Open **EC2 > Target Groups**.
2. Select **Create target group**.
3. For the target type, select **Instances**.
4. Enter a target group name, such as `InnerPeaceTG`.
5. Keep the protocol as HTTP and set the port to `80`.
6. Select the VPC used by the EC2 instances.
7. Configure the health check settings:
   - Protocol: HTTP
   - Port: Traffic port
   - Health check path: `/`
   - Healthy threshold: `2` for this example

The `/` health check path is suitable because Apache serves the website from `/var/www/html`, and the default document is located at `/var/www/html/index.html`.

8. Select **Next**.
9. Select `web001` and `web002` from the available instances.
10. Set the port to `80`.
11. Select **Include as pending below**.
12. Select **Create target group**.

Wait until the targets report a healthy status. The health check must reach the website successfully before the load balancer can send traffic to an instance.

## Step 5: Create an Application Load Balancer

An Application Load Balancer distributes incoming HTTP requests across multiple healthy EC2 instances. It provides a single DNS name instead of requiring users to access individual EC2 public IP addresses.

1. Open **EC2 > Load Balancers**.
2. Select **Create load balancer**.
3. Select **Application Load Balancer**.
4. Enter a load balancer name, such as `Inner-Peace-ALB`.
5. Select **Internet-facing**.
6. Select at least two Availability Zones and one subnet for each selected zone.
7. Create or select a security group that allows inbound HTTP traffic on port `80` from IPv4 and IPv6 sources, where required.
8. Configure the listener:
   - Protocol: HTTP
   - Port: `80`
   - Default action: Forward to `InnerPeaceTG`
9. Review the settings and select **Create load balancer**.

Do not confuse the listeners with the target group:

- The load balancer listener receives traffic on port 80.
- The target group forwards traffic to the EC2 instances on port 80.
- HTTPS requires a certificate and an HTTPS listener on port 443. This project currently does not add HTTPS configuration.

## Step 6: Configure security group communication

The EC2 instance security group and the load balancer security group must allow traffic to pass between them.

1. Open the security group attached to `web001` and `web002`.
2. Add or verify an inbound rule for HTTP on port `80`.
3. Set the source of this rule to the load balancer security group, rather than allowing traffic from all IPv4 addresses.
4. Confirm that the load balancer security group allows inbound HTTP traffic on port `80`.

The load balancer security group controls traffic entering the load balancer, while the instance security group controls traffic entering the EC2 instances.

## Step 7: Test the deployment

1. Open **EC2 > Load Balancers**.
2. Select the Application Load Balancer.
3. Copy the DNS name shown in **DNS name**.
4. Open the following address in a browser:

```text
http://<LOAD-BALANCER-DNS-NAME>
```

After deployment is complete, verify the following:

- Both EC2 instances are registered in the target group.
- Both targets report a healthy status.
- The website opens through the load balancer DNS name.
- Apache is running on both EC2 instances.
- The load balancer security group and EC2 instance security groups permit HTTP traffic.


