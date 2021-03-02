 # Project R_AWS - PhotoSite in Ruby on Rails deploying to AWS.
## 1)	Objective
The main purpose of the project is to create a photo sharing web application using Ruby on Rails by making use of SQLite database to store photos and deploy the application into AWS EC2.### 
**Introduction**
Through this project a photosite application is developed using Ruby on Rails(RoR) and SQLite Database. The application has 2 UI pages. 
1)	First page has a USER’s first name and last name
URI : user/index
2)	Photo of the users and the comments , time of the comment and name for the person who made the comment
URI : photo/index/:id
Initially user lands on the first page which has names of the all the users which are fetched from the database. Each name is a hyperlink which redirects to the 2nd page.
## 2)Demonstration of Application
**2.1) Creating the Docker image**
* Create a Dockerfile in your project repository and add following set of code
FROM ruby:3.0.0
MAINTAINER ranupoju@horizon.csueastbay.edu

#RUN apt-get update && apt-get install -y nodejs build-essential

RUN mkdir -p /app

#COPY .  /CS651Photosite
COPY Gemfile Gemfile.lock ./
#WORKDIR /CS651Photosite
RUN bundle install

COPY . ./
EXPOSE 3000
CMD rails server -e development -p 3000 -b 0.0.0.0

* Also create Docker-compose.yml file and add following set of code in it
version : '2'
services:
  db:
    image: nouchka/sqlite3:latest
    stdin_open: true
    tty: true
    volumes:
      - ./db/:/root/db/
  web:
    container_name: app
    build: .
    command: rails server -p 3000 -b '0.0.0.0'
    volumes:
      - ./db/:/root/db/
    ports:
      - "3000:3000"

* Login to the docker and Build the image by using following lines of commands in the terminal(while logging in enter docker hub Username and Password).
    **docker login**
    **docker build -t ramyaanupoju/photosite651:1.0 .**
  The above command creates a local docar image ‘ramyaanupoju/photosite651’ 
* To launch the container the following command is used 
    **docker run ramyaanupoju/photosite651:1.0**
* Push the docker image to the registry using following command 
    **docker push ramyaanupoju/photosite651:1.0**
**2.2) Creating EC2 instance**
* Login to amazon AWS account 
* Open EC2 
* Create a new instance by clicking on “Launch instance”
* Select Ubuntu Server 20.04 LTS (HVM), SSD Volume Type – ami 03d315ad33b9d49c4  (64-bit x86) / ami-06866e21db8917d18 (64-bit Arm) ![]
* Select t2.micro as instance type
* Next configure instance, add storage, add tags(if needed, else leave them as default)
* Configure security group.  
* Create a new key and download it and launch the instance.  
* New instance is created  
* Open PuTTYGen and load the private key which is downloaded while creating an instance
* In putty  under SSH -> Auth section add the private key for authentication 
* Login to PuTTY session using public IPv4 address(this will be available in amacon E2C console 
  


