The goals of this project is to make a simple yet powerful log analyzer for iptables. Basically it uses the iptables ability to log packets through the syslog facility and then ipta can analyze the syslogs, pull them into an SQL database and run a standard set of analysis tools on them.

In the future it should be possible for you to create plugin queries to the database as well and run them yourself. 

The ipta tool also has a "follow mode" where it will follow any new lines written to a log file and display them in a more easy to read "human" format to help you real time trouble shoot your iptables logs and other things.