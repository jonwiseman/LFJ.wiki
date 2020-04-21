# What?  
A text file with extension .conf.  As LFJ's code is written, it must be named configuration.conf and placed in the project's root directory.

# Why?  
It is impossible to simultaneously publish LFJ's backend code and have sensitive information entered directly.  Also, this allows other users to use the LFJ scripts for their own bots.

# How?  
1. Create a simple text file  
2. Copy and paste the following: 

[Discord]
token = 
event_channel_id = 
prefix = 

[Database]
username = 
password = 
host = 
database = 

3. Fill in the information.  The Database information comes from your MySQL server.  The Discord information comes from your Discord information.  If you need help, consult the Wiki pages.