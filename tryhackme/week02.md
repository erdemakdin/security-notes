## Cloud Computing Fundamentals
7 Dec - Pre Security > Computer Fundamentals

This room teaches about the basics of cloud computing and how it impacts the modern applications are built and used every day. It talks about the change in app/server managment over the years that the cloud computing allows it to be cost-effective, flexible and easier to manage than old pysical servers. It also talks about the types and service models of differnt clouds, gives us some example cloud vendors that we can use and how some companies use the cloud technology.


Cloud Types:
Public Cloud: Because it offers affordability, easy to scale and requires no infrastructure managment it is the most used cloud type of all three. 
Private Clouds: Used by banks and goverment organizations because it offers greater control and holds the senitive data more securely.
Hybrid Cloud: It is used when you need to keep sensitive data private but also need to scale publicly during high demand.

Cloud Service Models:
Infrastructure as a Service (IaaS): While you are responsible for managing the operating system and your application, the provider that you rent this cloud from manages the physical hardware.
Platform as a Service (PaaS): In this type of service the provider also manages the infrastructure and the operating system while you focus on building and deploying without the worry for servers.
Software as a Service (SaaS): Lastly in this version of service, you only use the application over the internet while your provider manages everything.

EC2 (Virtual Computer for AWS): It represents a virtual computer in the cloud. It has it's own RAM and CPU.
Instance types (t2,t3,m5...): It is for describing how powerful the virtual computer is. For example some have more CPU and RAM than others but it is more expensive.

Security Angle: In IaaS model since you control and manage the servers OS, if you miss a cruicial update that has security vulnerabilty it makes your system unsecure. Or you could misconfigurate what your server is by setting the cloud type to public and leak sensitive data to public. Also if an attacker gets your login key to your server he could access and change everything in it.