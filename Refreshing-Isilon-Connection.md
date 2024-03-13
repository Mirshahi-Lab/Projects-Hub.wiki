# Refreshing Isilon Connection

If you are trying to connect to Mirshahi_t1, Mirshahi_t2, MyCode_t1 or any other Isilon drive mounted on a Linux server, and are unable to, most likely you just need to reauthenticate your account's access.  

To do this, simply open a terminal on the server (through JupyterHub, RStudio, SSH - whatever) and type `kinit`. You will be prompted to enter in your Geisinger password. You will not see the input as you type for security reasons. After successfully doing this, you should be able to access the drive once again. If problems still exist, let Mike McGinty know, as the drive mount may have expired from the machine. 