# practices Hands on
	1- IAM USERS AND GROUPS 
	2- IAM POLICIES
	3- IAM MFA
	4- AWS CLI
	5- IAM ROLES
	6- IAM SECURITY TOOLS
	7- CREATE EC2 INSTANCE WITH USER DATA TO HOST WEBSITE
	8- SECURITY GROUPS
	9- EBS 
	10- EBS SNAPSHOTS
	11- AMI
# 1-IAM identity and access management
users and groups

user,Groups/permission/policies
	- stephane

add permissions:
	- add permissions
		* add user to group
		* copy permissions
		* attach policies directly
			- IAMReadOnlyAccess

	- create inline policy

## aws access keys , CLI , SDK
aws configure
	aws iam list-users

## IAM roles for AWS Services
	- aws services
		* role for ec2
			# addpermissions : IAMReadOnlyAccess [allow ec2 to read what is in iam]
	- aws account
	- web identity
	- SAML 2.0 federation	
	- custom trust policy

## IAM security tools:
	- IAM credentials report (account level)
	- IAM Access Advisor ( user level)


# 2- EC2 [Elastic compute cloud]
	- renting a vm
	- storing data on vm [EBS]
	- DISTRIBUTING LOAD ACRESS VM [ELB]
	- scaling the service using [ASG]

	* OS , CPU , RAM , 
	* Network attached EBS/NFS
	* Hardware EC2 INSTANCE STORE
	* Network card : speed , ip address
	* firewall: security group
	* bootstrap script: EC2 user data

## USER DATA
	#!/bin/bash
	# Use this for your user data (script from top to bottom)
	# install httpd (Linux 2 version)
	yum update -y
	yum install -y httpd
	systemctl start httpd
	systemctl enable httpd
	echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html

## SECURITY GROUP
	outside of EC2
	contain ALLOW rules
	SSH  22 IP@
	HTTP 80 0.0.0.0/0
## ssh , EC2 instanceConnect

## EC2 INSTANCE ROLES DEMO
	aws --version
	aws iam list-users
	we dont want to do aws configure
	create iam/roles/IAMReadOnlyAccess
	instance/action/security/Modify IAM role

## EC2 INSTANCE PURCHASING OPTIONS
	1-on-demand                                        (short term)
	2-reserved (1 & 3 years)						   (think database you can buy and sell) 72% discount
		reserved instances
		convertible reserved instances					(can change ec2 type, family, os , scope and tenancy) 66% discount
	3-saving plans										(certain type of usage 10$/hr for 1 or 3 years)
	4-spot instance										(lose at anytime) 90% discount
	5-dedicated hosts									(physical server) most expensivie
	6-dedicated instances								(instance dedicated to you but share hardware with other instance in same account)

##  Shared responsability model for ec2

## EC2 INSTANCE STORAGE
	1-EBS elastic bloc store (network drive )
		you can attach to the instance while they run
		persist data even after their termination
		bound to a specific zone
		easy to detach and attach to another one quickly
		to move to another zone need snapshot
			1- EBS Snapshot archive 24 to 72 for restoring
			2- Recycle Bin (setup rules to retain deleted snapshot, 1 day to 1 year)
		by default only root EBS volume is deleted on termination
		any other is not deleted on termination
		
	2- EC2 instance store
		high performance
		ephermeral

	3- EFS (Elastic file System)
		managed NFS (network file system)
		can be mounted on 100s of EC2
		work for linux machine in multi AZ
		highly available , scalable , expensive
			1- EFS infrequent Access 92% 
<img width="573" height="300" alt="image" src="https://github.com/user-attachments/assets/b9cf6590-7c57-4dde-bb2d-1085df8bb30a" />
<img width="345" height="486" alt="image" src="https://github.com/user-attachments/assets/4498d4e4-67d4-44d9-92d8-4ac63cc6c800" />

	4- FSX file server
		work for windows
		support SMB protocol and windows NTFS

	5- FSX for lustre (linux)
		high performance computing
<img width="795" height="276" alt="image" src="https://github.com/user-attachments/assets/6bf15960-5482-40e7-8d4a-e5a75446d3af" />

## AMI (amazon machine image)
	customization of an ec2 instance

	launch an ec2:
	#!/bin/bash
	# Use this for your user data (script from top to bottom)
	# install httpd (Linux 2 version)
	yum update -y
	yum install -y httpd
	systemctl start httpd
	systemctl enable httpd

	image and template/create image
	launch new ec2 , we dont need to install httpd no more
	#!/bin/bash
	# Use this for your user data (script from top to bottom)
	# install httpd (Linux 2 version)
	
	echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html

## EC2 IMAGE BUILDER
	used to automate the creation of VM or container images
	can be run on a schedule
<img width="1065" height="283" alt="image" src="https://github.com/user-attachments/assets/aa44bb42-03cd-46f4-810a-ae0353bc56af" />

	
		
	
