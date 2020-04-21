# What?  
Initialize the database with your Discord information.

# Why?  
The SQL script that created the LFJ database has only one entry: jon_wiseman#8494 with admin status and a contact email address.  In order for you to build and use LFJ, you'll need to insert at least yourself!  However, you can't do this via interacting with the bot over Discord since it checks for Admin status when editing the backend.  So, you'll have to put yourself in the database first.  
Additionally, you may want to add more games to the database.  The database is initialized with three games: CSGO, Rocket League, and League of Legends.


# How?  
Run the script init_db.py, found under backend/lib.  Enter the command add_user and enter your information.  Make sure you add yourself with admin status 1!  Feel free to add any additional games that you see fit.