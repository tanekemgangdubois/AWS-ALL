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
	
