# Overview
Various system monitoring data such as cpu usage, memory usage, disk throughput will be collect and saved in real time. This data will be sent to the specific server. Server saved this data in the specific file. So if issues occur, we can analyze it with this system monitoring data.

# Video Outline
[Video Link](https://drive.google.com/file/d/1T135uRwhd-QdCiGxmcO_9XrEY3OxOdya/view?usp=drive_link)

The video demonstrates:

1. Execute system monitor server to receive system monitoring data in HOST.
2. Run QEMU.
3. system_monitor_collector is executed automatically by daemon in QEMU.
4. system data is send to server and server can get system data (print received system monitoring data).
5. system_monitor_collector saved the data into /var/log/system_monitor/<date> directory in QEMU.
6. close QEMU.
7. close system_monitor in HOST.
8. the system data is saved in /var/tmp/system_monitor file in HOST.

# Challenges
buildroot package install and kernel config is most difficult for me.

It is difficult to send data from QEMU to HOST. But I can get gateway address for HOST, found it in QEMU document.

Also, output of tools are different each other, so design of system monitor is difficult. (the design is changed frequently during this project.)

# Lessons Learned
System monitoring will be useful for the future.
I experienced socket programming in server side, and client side both.