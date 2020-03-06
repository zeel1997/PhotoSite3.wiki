# **1.INTRODUCTION**

# * Project:
* Install Simple PhotoSite in Ruby on Rails using SQLite database ONTO an Amazon EC2 instance via Docker.
# Youtube URL:https://youtu.be/CMzh-HGaMEQ

# **2. Demonstration of Application Working**

# EC2 INSTANCE
![](https://github.com/zeel1997/PhotoSite3/blob/master/P1.png)

## SECURITY GROUPS
![](https://github.com/zeel1997/PhotoSite3/blob/master/P2.png)


### CONNECTING TO AWS WITH UBUNTU
![](https://github.com/zeel1997/PhotoSite3/blob/master/P3.png)
![](https://github.com/zeel1997/PhotoSite3/blob/master/P4.png)

# 3.Issues
In this project we tried to use dockerhub to make docker containers for images and use them on amazon ec2 ubuntu server.

*  After installing all files such as ruby, rails and sqlite on the ubuntu serve, while trying to run the "docker-compose.yml" file we encountered an error saying: "ERROR: The Compose file '.\docker-compose.yml' is invalid because: ###services.web.build contains an invalid type, it should be a string, or an object".

Thus we were not able to complete the full project.


# 4.YOUTUBE URL:https://youtu.be/CMzh-HGaMEQ

# 5. Special Issue 1 (What happens when instances stop working ?)
After the instances stop working, the data is stored and can be modified by the administrator. Any bug-fixes can be done at this time. The only charge which taken is for storage costs.

# 6. Special Issue 2 (What happens when you reboot a instance and what can you do?)

An instance reboot is equivalent to an operating system reboot. In most cases, it takes only a few minutes to reboot your instance. When you reboot an instance, it keeps its public DNS name (IPv4), private IPv4 address, IPv6 address (if applicable), and any data on its instance store volumes.
We can create rules to schedule reboots of our instances.