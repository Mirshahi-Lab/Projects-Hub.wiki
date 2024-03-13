To connect to the ESX JupyterHub Environment:

1. Make sure you're on the research network (locally, through VPN or on a research VDI)
2. Go to <https://rlx8gdcresid2v:9000/hub/login>
3. Sign in with your Geisinger username and password

This will take you to your home folder on the system. If you want to access our Mirshahi_t1/t2 or MyCode_t1, use the JupyterHub launcher to open a terminal and enter

```bash
# replace Mirshahi_t1 with the location you want
ln -s /nas/Mirshahi_t1 . 
```

You should now be able to see the folder in the landing folder when you log in and access it. 