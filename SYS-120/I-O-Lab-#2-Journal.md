I booted into my ubuntu virtual machine and installed htop and iotop using the apt package manager. I had issues with installing the packages. I was curious of the connection so I pinged google.com, the ping failed. So I turned my internet on and off again. After doing so I was able to install the packages. I ran sudo iotop and viewed what users were using space. It was all root user. Using iostat I was able to see the statistics of my input and output devices. I ran the command "ioping -c 12 ." which measues the I/O perforamce from the directory given to the hardrive. Use -c for the count of tests. After installing sysbench I ran a test and learned my RAM latency is 441.15 milliseconds.

Iotop can be used to single out users who are using many system resources.
Iostat allows the system admin to see that data about the I/O streams.
IOping is helpful to see how fast certain directories are.
sysbench allows for the troubleshooting of memory.