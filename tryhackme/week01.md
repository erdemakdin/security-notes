## Offensive Security Intro 
16 Nov - Pre Security > Introduction to Cyber Security

This room gives insights on offensive sides to cyber security. It gives us a goal to find the weakness of the example site. 

dirb: this tool allows the user to find hidden pages by trying URLs from a worldlist.


## Defensive Security Intro
16 Nov - Pre Security > Introduction to Cyber Security

This room gives insights on defensice sides to cyber security. It shows us what recently the hackers done by alerts in the security dashboard and it also shows us what can we done to in this case to block their access, slow them down or turning on the protection.

## Careers in Cyber
16 Nov - Pre Security > Introduction to Cyber Security

In this room we learn about the current importancy that cyber security have and also what it offers to us in near future. It also talks about how it is one of the most paid field and it have over 50 branches to get in. Finally it emphasizes that it's never late to start on learnin cyber security.


## Inside a Computer System
16 Nov - Pre Security > Computer Fundamentals

This room have a 3d display of a desktop computer for us to learn the basics part of a computer. It gives us a goal of assembiling a scatterd pieces of the desktop computer for us to find out whats inside of it.

CPU: Or also known as Central Processing Unit is the brain of the computer. It basically allows computer to process the given requests.
Motherboard: It makes the components corespond with each other. Make the work in harmony.
GPU: Also known as Graphics Processing Unit is what renders graphics and video. It is also capable of runing thousands of small calculations very quickly.
Power Supply Unit: It converts AC electricity to DC electricity which the components use.
SSD: Known as Solid State Drive is keeping the data permanently. So after a shutdown data stays protected.
RAM: Also called Random Access Memory, temporarily stores what the computer working on. When the system gets shut down, it erases itself.
Network Adapter: It sends and receives data over network. Without it the computer can't become online.


## Computer Types
16 Nov - Pre Security > Computer Fundamentals

In this room we learn about the different types of computers, where some of them have interfaces for us to react with while the others works without some screen. It also says that there is no best computer, it's just that different types have trade offs where one become better at something than other. Which means that we have to get one that is right tool for the job.


## Client-Server Basics
16 Nov - Pre Security > Computer Fundamentals

This room gaves us a surface level information on how the internet works and what parts it have.
It start of with a pizza delivery example, where such a simple thing like getting a pizza from a pizza place has its each step that make it a whole deep system.

Service: Is what we are trying to recieve.
Client: Is the one that request the service.
Server: Is the one that serves the service.
Protocol: It defines how a client can communicate with a server.
Port: It is used to identify what type of service running on a system.
DNS: Which stands for Domain Name System, takes the name that client gave and resolves it in to the IP(Internet Protocol), which is the address of the service.
GET: This is a method to retrieve a resourse from a web server.
Scheme: It tells us which protols being used.
Host: Tells us the name of the host we request resources from.
Filename: Is the name of the type of resource we are requesting from the host.
Address: It tells us the IP address where the website is.
Status: It is a indication whether the request was successful or not.


## Virtualisation Basics 
28 Nov - Pre Security > Computer Fundamentals

In this room we have learned why using virtual servers were more efficent, faster and easier to manage than physical servers. With the help of the hypervisor a system can have
multiple independent virtual systems, also known as virtual machines, that have their own share of CPU, Memory and Storage. We also learn the types of hypervisor, where type 1 is ideal for more proffesionel areas that needs efficency while type 2 is ideal for faster more test-fail enviroments. Also alternative to virtual machines called containers works on the kernel level of an existing operating system making it much faster and lighter but less isolated. Virtualisation lets one physical server run many systems, so you need fewer physical machines.

Hypervisor: It allows each virtual computer to work independently, controls them and gives them their own share od CPU,memory and storage.
Hypervisor(Type 1): Runs directly on the physical hardware. They are fast,efficent and ideal for servers.
Hypervisor(Type 2): Runs in a existing operating system. They are easier to install and ideal for testing and learning.
Virtual machines (VM): Acts as an independent system in a bigger physical hardware.
Container: It is an isolated enviorement that runs only one application and has all the necessary components. It operatos on the kernel level of an existing OS.

Security angle: Virtual machines helps with practicing hacking or testing malwares in a isolated enviroments where it doesn't effect the main system it runs on. The containers are 
less safer options compared to the VM's because they work under the same host OS making them less isolated. But that doesn't mean VM's are fully safe. For example; VM escape attack
occurs when code running inside of the VM breaks out of it and reaches the Host OS or hypervisor making it potentially a harmful event for stolen datas, disrupting the shares infrastructure or compromise the other VM's.