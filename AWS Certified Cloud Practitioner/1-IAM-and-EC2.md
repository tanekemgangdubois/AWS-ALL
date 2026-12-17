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
