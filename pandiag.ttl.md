**Objective:** Collect diagnostics from PAN firewalls for an incident which occurs for a short time period (< 2 minutes).

**Background:** We had an incident that occurred a few times on our PAN firewalls, causing connections to get dropped for a brief period before restoring normal service. Palo Alto Support was engaged and the root cause or trigger could not be determined from logs. Hence, PAN support requested certain diagnostics to be run continually so that we'd have more data should the incident recur.

A Tera Term Language (TTL) script was provided to execute a few diagnostic commands every 5 seconds in a loop. Tera Term is a terminal emulator which when accompanied with the Tera Term macro allows us to connect to a PAN firewall via telnet/ssh/console and execute commands in a loop on that same session.

**Execution:** I made minor modifications to the TTL to connect to the PAN firewalls (preferably via SSH 2 and SSH keys) and log the output of the diagnostic commands in timestamped files (a file every hour). The directory in which these files are stored may be housekept by a scheduled task.


