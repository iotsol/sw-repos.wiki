It is not the best security practice to login to your system as the root user all the time. Also if you plan on having other people manage your server, it is not a good idea to have every share the root user account. It is very simple to add new users to the CentOS server. Since this is on a command line operating system we don’t typically need a home folder loaded with all the common Desktop, Downloads, Documents, etc folders. In this lesson we will just create a user account, set a password so they can login, and then if we want them to have sudo (administrative) privileges we will add them to the wheel group.

# Adding a New User Account

To add a new standard user to the CentOS server we will use the adduser command. I will create a user account for this example named matt. It is common/best practice to user all lowercase, single word usernames To add this user just simply use the following command in the terminal: `adduser matt`

# Creating/Resetting a User Password

The user account will not be able to log into the system unless they have a password set. To set a password for the new user account (matt, in this example) issue the passwd command followed by the username. You will be prompted to enter the password twice. For example: `passwd matt`

# Promoting a User to Use Root Privileges

The new user account is just a standard user account. If you wish to give the user root privileges you will need to add them to the wheel group i CentOS. Once in this group, the user can prefix any command with the sudo command and they will execute it as the root user. To add the user matt to the wheel group enter: `gpasswd -a matt wheel`