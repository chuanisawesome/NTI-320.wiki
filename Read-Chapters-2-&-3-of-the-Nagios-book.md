1. How did you choose to organize your config files?  How did the Nagios book recommend you organize your config files?  Why is your choice better for your organization?

The way I choose to organize my config files is to leave it as is in the **_/etc/nagios_** directory. Leaving it in the current directory is the simplest way to remember where it is located when doing automation script since we have the advantage that all paths are already correctly set. The book recommends consolidating the amount of **_.cfg_** files in **_nagios.cfg_** to do so, use **cfg_dir** instead of **cfg_file**. Using **cfg_dir** allows an administrator to create folders for either individual monitoring targets, or different classes of monitoring targets(Linux, Windows, and Router files which have their own directories). If I were in a much bigger organization I would choose the way the book recommends us doing, since I would be able to keep the configuration directories labeled and know which configuration is necessary to use. But for a small organization such as our class, the requirements are minimal and we don't have much to manage. So, using the default configuration/path would be the best choice.


2. Which file(s) control who gets paged or emailed if a service goes down?

The **contact_group** file defines who gets paged or emailed if a service goes down.
**contact group** serves as an interface between the notification system and the individual contacts.


3. What is the name of the object file that places monitoring on your client machine?

The object file that places monitoring on the client machine is called **host** file. It includes many required fields that create a configurable file.


4. What is NRPE?  What is it used for?

NRPE or Nagios Remote Plugin Executor is a Nagios agent that allows scripts to be executed on remote systems. It allows you to monitor a large, distributed environment. NRPE gives Nagios the ability to remotely monitor resources which appears to be local on remote machines.


5. What is dependency?

A dependency is when you have a service that needs another service to function.


6. Why would you choose to configure a dependency in Nagios?

Since Nagios is a monitoring software, it is an excellent way to get alerts and reports about the servers/services. Nagios uses the outcomes from the plugins to regulate the up-to-date status of the hosts and servers/services on your network. In Nagios you'll use the **nagios.cfg** file to configure your dependencies.


Make a quick diagram of dependencies in your network.

<a href="https://ibb.co/nmZ0jc8"><img src="https://i.ibb.co/zxj5ZRH/FEE071-DF-D1-D0-44-D8-ADD6-A8-DDE408-FE33.jpg" alt="FEE071-DF-D1-D0-44-D8-ADD6-A8-DDE408-FE33" border="0"></a>