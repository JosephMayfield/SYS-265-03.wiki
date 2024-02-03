# Introduction

Welcome to Sys-265-03, in this class we will be learning more about system fundamentals and what it has to offer we will be learning more about different commands to use in Powershell what they do how to set up virtual machines, group projects, and more. 

## Lab00 - Routing and Windows 

In this lab, I intend to apply the skills acquired during Systems Administration 1 and the study of Network Protocols. The objective is to establish a basic yet robust network, essentially serving as the cornerstone for subsequent labs. It's paramount that I create a reliable build, ensuring thorough familiarity, as the architecture developed in this lab will be utilized as the starting point for future activities.

### The Goal Of The Assignment 

Our goal is to build a realistic server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them.

## Commands That We Used 

Some commands that we have used in this lab are `sconfig`, `ping`, `Get`, and `tracert` You will see what these commands were used for in this assignment.

##Screenshots and Info




![Delv1](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/45754760-9192-424f-a1cc-7b608ce3e979)

This is a successful command of me invoking Powershell on mgmt and querying the active directory for my three Windows computers successfully. 

![Delv2](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/ca4769d4-499d-497d-bd37-254232d502e2)

In this screenshot you can see that I have a successful Enumeration of my two named domain users. 

![Delv3](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/b4a1bfa3-ce53-4013-b30a-82ee2659202a)

In this command you can see that I had powershell use the GET method to print my DNS server address. As you can see above that has been done successfully

![Delv3-2](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/3011c47a-0a90-44c2-8934-e99ade6e09f9)

In this screenshot you can see that the GET method is being used again so that way we can get the DNS A Records from my computer name which is ad01-joseph. 

![Delv4](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/5ba656c5-4a64-4c35-916d-3bde37df0e34)

In this deliverable you can see that i have done a command to use 3 hops to route through fw01s LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then it goes out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network. We used the traditional tracert method. And it was ran through successfully. 

![Delv5](https://github.com/JosephMayfield/SYS-265-03/assets/113706426/265f7463-da22-40fc-8524-2ac0aece891d)

This command above me is the code in order for us to see our PTR records what you do is basically what you did in deliverable 3 but instead use your zone name as your Host IP and then use your computer name where you have did your PTR records this being ad01 in order to GET the PTR records. 


