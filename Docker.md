## Network Setup 

Make sure docker is on LAN 

![network](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/f5f872a2-a74d-408a-8ec5-b1d4f53e26a2)

## Netplan Setup: 

When working with ubuntu it is easy to get lost and confused it did for me I took about 30 minutes trying to figure out how to do this but ironically I got it after looking up how to get it to work it is tedious trying to type all this out tough. 

![netowkr 2](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/258ec2ee-a1fd-4f7b-b45a-c7e1b1bb70e2)

## Hostname Changes: 

![hosts](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/70f570da-9fc8-48ac-aa2d-53ddcd96f156)

## New Sudo User: 

When I went to go change the sudo user I was having a hard time trying to figure out how to give it sudo privileges, so trying to do a sudo useradd was a bit hard and caused issues but I figured it out anyway. 

![root](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/48bf26b0-e460-4433-a383-e24abbea6a9f)

## DNS Configuration:

![dns](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/80b0c357-8e15-4132-b474-85d5dca1b9f7)

## Deliverable 1: Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu.

![del1](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/3f7ace3c-2676-45d9-91bc-dba6a81a93da)

## Installing Docker: 

Update: 

![update](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/d1b07b0c-85ca-4f11-88b1-ff716da0046b)

Install: 

![instl1](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/cdcc53ee-9b24-49c1-9173-eedb9025ef08)

![instl2](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/559d7734-8da7-44fc-a856-465d3bac4c25)

![nstl4](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/c3e8e5ea-16a6-4f13-84b1-6af58944f861)

![instl 3](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/a01dc8ee-7d7d-46af-9fc1-03727c95cedf)

## Deliverable 2. Confirm the Docker Service is running and provide a screenshot similar to the one below:

![loc](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/a333d8bb-df16-4dd4-9b8d-06c02c31e2ca)

## Deliverable 3. Confirm that your sudo user can access and print out version information using a screenshot below

![version](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/dffead7a-59bd-47d4-adb6-711d8343afca)

## Docker Hello-World

Deliverable 4. After running the docker hello world application as your named user & providing a screenshot below, explain what has happened?

![world](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/22d2abed-c276-4af4-a460-13fed80d1d76)

## Install Docker-Compose

Step 1:

Instead of using the one in the directions I had to use a different version due to the repository in GitHub being deleted.

![972](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/0233cdaa-82ce-4af8-ae79-f185155dc267)

Steps 2 and 3: 

In this, i had to change the version of the docker-compose because the one used in the directions was deleted from GitHub

![ccompose](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/a2205261-67aa-4532-93a1-d8ce2e5d9615)

## Deliverable 5. Provide a screenshot similar to the one below that shows the docker-compose version.(Same as above screenshot)

![del 5](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/fbf7aadb-d7bf-43de-bf2a-9fd2cb69dd96)


## Hello Message

#Deliverable 6. Provide a screenshot similar to the one below showing your "Hello Message":

![kajak](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/b5fec2fb-d131-40db-9797-613f6c53700b)

## Docker Images:

![dockcker](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/e9f87b7a-981b-461a-a9be-cf012e3d2858)

## Docker Arch Linux Container
The following commands will:

Print out the current version of Ubuntu on docker01.

Print out the current version of docker01's Linux kernel.

Invoke a container of the stored Ubuntu image as well as an interactive bash command prompt.

Print out the kernel being used by the Ubuntu container.

## Deliverable 7. Provide a screenshot below and an answer to the question: Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

![del 7](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/4bf839ed-6273-4534-84b6-7f5f41e72a74)

## Docker Web Application

Docker Run Command:

![savce](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/30dbf09a-5c38-4ff3-bfe8-1b41b808fa41)

## Deliverable 8. Research the docker run command. What does the -d and -P mean?

-d means to detatch, it allows the container to run in the background without taking up the terminal

-P means to publish, it allows you to publish all exposed ports on host interfaces

## Docker Networking

# Deliverable 9. Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

![del 999](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/070d9d3d-21bf-476e-b147-a5f06672ee1e)

# Stopping the test App: 

![stopping](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/396668cc-8f02-4ff7-8a69-6e7a61861489)

## Dockerized Wordpress

Docker-compose.yml

![wordprtess](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/a4c9ff24-aa43-43c3-aa85-9a4eb9cd2487)

## Docker-compose up -d

![word d](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/9d3df872-5ef7-4948-8863-6d05b3ceadf3)

## Successful: 

# Deliverable 10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.

![del 10](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/1a506feb-90cc-4698-af89-b82dbd39f41c)











































