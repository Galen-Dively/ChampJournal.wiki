1) What is bash, how is it used
Bash is a command line shell installed on linux devices. Bash allows for automation and scripting. By creating a shell script, you can add lines of commands and they will run automatically. This is helpful for log management and daily tasks.

2) What is curl, how is it used
Curl is a command line tool used to communication with network protocols. It can be used to receive and view responses from servers. 

3) Where is apache2 logs and what do they record
 The apache2 logs are stored in  /var/log/apache2. They keep track of everything that has happened to the webserver. Such as who accessed it and when, issues that arose and failures. Logs are very helpful when debugging or troubleshooting a system.

4) How can scripting (bash scripts) help analyze apache2 logs
Scripting would allow us to grab specific parts of the log with one command. For instance if you want to have to see all connected IP addresses, you could create a bash script to run the commands needed.

5) What are some of the open source apache log analysis tools, introduce a few and discuss their features. 
Sematext log is a tool that centralizes and aggregates apache logs. The logs can then be displayed into charts and graphs that is much more readable. 