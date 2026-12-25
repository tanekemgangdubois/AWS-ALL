# practice
    1- application load balancing
    2- auto scaling group
    3- 


## SCALABILITY
    1- vertical 
        non distributed system
        increase instance size scale up/down
    2- horizontal (elasticity)
        distributed system
        scale out/in
        increase number of instances
          - autoscaling group
          - load balancer
        

## HIGH AVAILABILITY
      at least 2 availability zones
      survive data center lost
        - auto scaling group multi AZ
        - loadbalancer multi AZ
      
  ## AGILITY
      time to make resource available to developers


## Elastic Load Balancer
<img width="922" height="409" alt="image" src="https://github.com/user-attachments/assets/7285477c-2b34-48bd-8d94-6e17249a4ee1" />
<img width="824" height="379" alt="image" src="https://github.com/user-attachments/assets/387921db-0065-4885-a09f-691d57dfa862" />
<img width="972" height="534" alt="image" src="https://github.com/user-attachments/assets/6ad8c576-849b-48a4-8667-236b857d77dc" />
<img width="1101" height="546" alt="image" src="https://github.com/user-attachments/assets/d3931691-9500-41fa-8a31-5b83a569c5b3" />

      create 2 ec2 with this code:
      #!/bin/bash
      # Use this for your user data (script from top to bottom)
      # install httpd (Linux 2 version)
      yum update -y
      yum install -y httpd
      systemctl start httpd
      systemctl enable httpd
      echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
    
      create a load balancer
        application load balancer
        create new security group

## AUTO SCALING GROUP
<img width="1018" height="540" alt="image" src="https://github.com/user-attachments/assets/9044bad4-95c9-43f7-95bb-9c7ff7dbedd3" />
        terminate all instances you created for ELB
        create ASG
        create launch template
        #!/bin/bash
        # Use this for your user data (script from top to bottom)
        # install httpd (Linux 2 version)
        yum update -y
        yum install -y httpd
        systemctl start httpd
        systemctl enable httpd
        echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
    
        turn on elastic load balancing health check
        desired 2
        min 1
        max 4

## ASG - SCALING STRATEGIES
    1- manual scaling
    2- dynamic scaling
        a- simple/step scaling [when cloudwatch alarm is triggered cpu>70] then add 2 units
        b- target tracking scaling [average cpu to stay at around 40%]
        c- scheduled scaling [increase min to 10 at 5pm on Friday]
        d- predictive scaling [use machine learning to predict future ahead ot time]
    3- 
  

