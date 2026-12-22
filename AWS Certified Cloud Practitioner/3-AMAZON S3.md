# practice
  1- s3
  2- bucket policy [permission/policy generator]
          s3 bucket policy
          Allow
          *
          Amazon s3 
          getObject
          bucket ARN/*
          
  3- s3 static website hosting
  4- s3 versioning
  5- s3 replication
  6- s3 storage classes


## amazon s3 use cases
<img width="992" height="421" alt="image" src="https://github.com/user-attachments/assets/f5b649ce-fd07-47cc-8990-b1a0725f864c" />
<img width="1045" height="521" alt="image" src="https://github.com/user-attachments/assets/bf3c2fde-4adb-4232-910d-ed38ca73e81e" />
<img width="1060" height="490" alt="image" src="https://github.com/user-attachments/assets/13cc53cf-a204-4726-bd49-fbaa58230cca" />


## security s3 policies
<img width="1018" height="486" alt="image" src="https://github.com/user-attachments/assets/4a8f1432-3eb3-4189-8b61-8e765b20cc56" />
<img width="984" height="390" alt="image" src="https://github.com/user-attachments/assets/776297f2-9cec-4372-be9a-0dfdc8d84407" />
<img width="994" height="389" alt="image" src="https://github.com/user-attachments/assets/ff14ce5d-f5d8-49ec-be5c-d98d4109064e" />
<img width="1033" height="442" alt="image" src="https://github.com/user-attachments/assets/9975c61d-2f30-4667-88eb-c3b309114332" />

## S3 website
    upload file
    properties
    static website hosting [enable]
    index.html

## S3 versioning
    properties
    bucket versioning [enable]

## S3 replication
    enable versioning
    Cross region replication / same region replication
    copy is asynchronous
    must give proper IAM permission
      - create bucket1
      - enable versioning
      - create bucket2
      - enable versioning
      - upload file in bucket1
      - management
      - replication rule
## S3 storage classes
<img width="1020" height="438" alt="image" src="https://github.com/user-attachments/assets/0369446e-a6bc-4e2c-be66-ed1326f41729" />

## S3 encryption
  server side encryption is always ON [in s3 bucket by default]
  client side encryption from user

## IAM access Analyzer for S3
<img width="1005" height="185" alt="image" src="https://github.com/user-attachments/assets/e02a0280-dcd7-493b-82bc-d23a9dcbedcd" />

## AWS STORAGE GATEWAY
<img width="1036" height="468" alt="image" src="https://github.com/user-attachments/assets/62145bdd-7080-4157-b82c-12e369bd5b3c" />
