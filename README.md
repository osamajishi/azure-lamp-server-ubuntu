# Deploying a LAMP Stack on an Azure Ubuntu Virtual Machine

## Objective

Deploy an Ubuntu Server virtual machine in Azure and install and validate a LAMP stack with Apache, MySQL, and PHP 8.3.

## Resources Created

- Virtual machine `MyLAMPVM`, Standard B2s, Ubuntu 24.04 LTS, in East US
- Virtual network `vnet-eastus-1` with address space `172.16.0.0/16`
- Subnet `snet-eastus-1` with address prefix `172.16.0.0/24`
- Public IP address `MyLAMPVM-ip`, static Standard IPv4 `20.102.70.179`
- Network security group `MyLAMPVM-nsg` with inbound HTTP, HTTPS, and SSH rules
- Network interface `mylampvm655` with private IP `172.16.0.4`
- OS disk, 30 GB Standard SSD LRS

## Implementation

### 1. Review the virtual machine

Reviewed `MyLAMPVM` running Ubuntu Linux on Standard B2s with its public IP address.

![Ubuntu virtual machine](images/01-ubuntu-virtual-machine.png)

### 2. Update the packages

Connected over SSH and refreshed and upgraded the system packages with `sudo apt update` and `sudo apt upgrade`.

![APT update](images/02-apt-update.png)

![APT upgrade](images/03-apt-upgrade.png)

### 3. Install Apache

Installed the Apache web server with `sudo apt install apache2` and opened the public IP address in a browser to confirm the Apache2 default page.

![Install Apache](images/04-install-apache.png)

![Validate Apache](images/05-validate-apache.png)

### 4. Install and secure MySQL

Installed MySQL Server with `sudo apt install mysql-server -y`, then ran `sudo mysql_secure_installation` to apply the security settings.

![Install MySQL](images/06-install-mysql.png)

![Secure MySQL](images/07-secure-mysql.png)

### 5. Install PHP

Installed PHP with the Apache module and MySQL driver using `sudo apt install php libapache2-mod-php php-mysql -y`, then created the `info.php` test page in `/var/www/html/`.

![Install PHP](images/08-install-php.png)

![Create PHP info page](images/09-create-php-info-page.png)

### 6. Review the deployed resources

Reviewed the resource group to confirm the virtual machine, public IP address, network security group, network interface, OS disk, and virtual network in East US.

![Resource group resources](images/10-resource-group-resources.png)

## Validation

Opened `http://20.102.70.179/info.php` in a browser. The PHP 8.3.6 configuration page rendered successfully, confirming Apache processes PHP and the LAMP stack is complete.

![Validate PHP](images/11-validate-php.png)

## Key Learnings

- Ubuntu package management with APT over SSH
- Installing and validating the Apache web server
- Installing and securing MySQL Server
- PHP integration with Apache and MySQL
