## Introduction
This project demonstrates the deployment of a WordPress website on a cloud environment using AWS. It covers setting up a web server, database configuration, and hosting a fully functional dynamic website.

## Architecture
![alt text](img/image.png)

## Step by step explaination how to deploye wordpress website
 
 ### Step1: Create a Instance
 ![](./img/Screenshot%20(97).png)

 ### Step2: update a instance and install services and run it using shellscript
 ![](./img/Screenshot%20(98).png)

 ### run .sh file
 ![](./img/Screenshot%20(99).png)

 ### Step 3: Ensure all service are running using 
 sudo systemctl status "services names"
 ![](./img/Screenshot%20(100).png)

 #### See apache user created by the system 
 ![](./img/Screenshot%20(102).png)

 ### Step 4: We have to install Package php8.5-mysqlnd.x86_64<br>
 This is the connector between php and mysql
 ![](./img/Screenshot%20(104).png)

 ### Step 5:  Get the website link from wordpress using wget "url"
 ![](./img/Screenshot%20(105).png)

 ### Step 6: lates untar the the .tar file 
 ![](./img/Screenshot%20(106).png)
 ![](./img/Screenshot%20(108).png)

### Step 7 : Create a Database and wordpress can automatically create a table and add data 
![](./img/Screenshot%20(110).png)

### Step 8: go to the browser and check for the access using your_ip/wordpress/
here you see this page click on let's go
![](./img/Screenshot%20(111).png)

### Step 9: Add info and click on submit
![](./img/Screenshot%20(112).png)

### Step 10: Here wordpress uable to get the access of /wordpress in the /var/www/html
![](./img/Screenshot%20(113).png)

### Step 11: check the permissions of wordpress 
![](./img/Screenshot%20(114).png)

### Step 12: change the permission of wordpress
![](./img/Screenshot%20(115).png)

### Step 13: now refresh or resubmit it
![](./img/Screenshot%20(116).png)
![](./img/Screenshot%20(117).png)

### Step 14: click on run the installation and fill the form
![](./img/Screenshot%20(118).png)
![](./img/Screenshot%20(119).png)

### Step 15: once it success login as a admin using root
![](./img/Screenshot%20(120).png)
![](./img/Screenshot%20(121).png)

### Step 16: See in the database changes done by wordpress
![](./img/Screenshot%20(122).png)

### Step 17: after this you can add the blog in it and publish it
![](./img/Screenshot%20(123).png)
![](./img/Screenshot%20(124).png)

### Step 18: See your Blog is published
![](./img/Screenshot%20(125).png)
