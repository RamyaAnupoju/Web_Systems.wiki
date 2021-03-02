# Project R_AWS - PhotoSite in Ruby on Rails deploying to AWS.
## 1)	Objective
The main purpose of the project is to create a photo-sharing web application using Ruby on Rails by making use of SQLite database to store photos and deploy the application into AWS EC2.
### **Introduction**
Through this project, a photosite application is developed using Ruby on Rails(RoR) and SQLite Database. The application has 2 UI pages. 
1)	First page has a USER’s first name and last name
URI : user/index
2)	Photo of the users and the comments, time of the comment, and name for the person who made the comment
URI : photo/index/:id
Initially, the user lands on the first page which has the names of all users which are fetched from the database. Each name is a hyperlink that redirects to the 2nd page.
## 2)Demonstration of Application
**2.1) Creating the Docker image**
* Create a Dockerfile in your project repository and add the following set of code

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/19.PNG)

* Also create Docker-compose.yml file and add the following set of code in it

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/20.PNG)

* Login to the docker and Build the image by using the following lines of commands in the terminal(while logging in enter docker hub Username and Password).
    **docker login**
    **docker build -t ramyaanupoju/photosite651:1.0 .**
  The above command creates a local dockar image ‘ramyaanupoju/photosite651’ 
* To launch the container the following command is used 
    **docker run ramyaanupoju/photosite651:1.0**
* Push the docker image to the registry using the following command 
    **docker push ramyaanupoju/photosite651:1.0**
**2.2) Creating EC2 instance**
* Login to an amazon AWS account 
* Open EC2 
* Create a new instance by clicking on “Launch instance”
* Select Ubuntu Server 20.04 LTS (HVM), SSD Volume Type – ami 03d315ad33b9d49c4  (64-bit x86) / ami-06866e21db8917d18 (64-bit Arm)

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/1.png)

* Select t2.micro as instance type

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/2.png)

* Next configure the instance, add storage, add tags(if needed, else leave them as default)
* Configure security group.  

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/3.png)

* Create a new key and download it and launch the instance. 

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/4.png)
 
* New instance is created  

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/5.png)


![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/6.png)


![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/7.png)

* Open PuTTYGen and load the private key which is downloaded while creating an instance
* In putty  under SSH -> Auth section add the private key for authentication 

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/8.png)

* Login to PuTTY session using public IPv4 address(this will be available in amazon E2C console 

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/9.png)

**2.3) Installing Docker on EC2 Instance**

* Install docker in the instance -  “sudo snap install docker”
* Then login to docker – “sudo docker login”
* Pull the image into EC2 instance – “sudo docker pull ramyaanupoju/photosite651:1.0”
* Finally run following command 
 **“sudo docker run -p 3000:3000 –t ramyaanupoju/photosite651:1.0” **
The application will run Now.

**2.4) Uploading Images to S3**

* Login to AWS console and navigate to **S3**
* Create the bucket by clicking on **create bucket**

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/21.PNG)

* Give bucket name, and uncheck Block all public access checkbox

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/22.PNG)

* Upload the images by clicking on UPLOAD button

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/23.PNG)

* To make all images public select all images and navigate to Actions -> Make public 

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/25.PNG)

* Now we can access the photo by using below highlighted URL

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/24.PNG)


**2.5) UI Pages**

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/10.png)

Image 1: User names are displayed

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/11.png)
Image 2: Photos of Barack Obama and the comments for the photos are displayed

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/12.png)
Image 3



## 3)	Discussion on anything that is not working
**Application is running as per the requirement.**

## 4)   Youtube Video

  [PhotoSite Application demonstration video](https://youtu.be/RkYRUSiV_dE) 


## 5. What happens when an instance stops running? What shall I do?

While running if an instance stops, the user will lose the working environment and all the data in that and the user needs to re-do the setup. To avoid this loss we can create an AMI on our own
Follow the following steps to create AMI
* Select your instance and click on Actions -> Image and templates -> create image
 
![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/13.png)

* Then create an image

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/14.png)
 
* You can see the images you have created under Images -> AMIs

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/15.png)
 
IT may take few minutes to create an image
* Once the image is available click on Launch

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/16.png)
 
* After launching an image create an instance as explained in step 2.2. Later, if you try to login, you can run the docker container for your application without setting it up again.

## 6. What happens when you reboot an instance? What can be done?
When an instance is rebooted, The IP address changes. Thereafter application can be accessed using the new IPv4.
The way to access the web app without changing the IP address is to Use Elastic IP 
Allocating and Associating Elastic IP
* Navigate to Network & Security -> Elastic IP
* Then select the IP you have created and click on Actions -> Associate Elastic IP address
 
![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/17.png)

* Select the instance for which you want to associate elastic IP and give its Private IP address.
* And then click on Associate

![](https://github.com/RamyaAnupoju/Web_Systems/blob/main/r_aws%20images/17.png) 

 Now we can access the app with the Elastic IP Address.


