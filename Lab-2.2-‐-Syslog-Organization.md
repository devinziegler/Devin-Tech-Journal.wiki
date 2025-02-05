 # Lab Overview


 ## SSH Keygen refresher 

1. Create a keypair with the following command and follow instructions:
```
ssh-keygen -t rsa
```

2. Copy the **public** key to a remote system wishing to connect using this command:
```
ssh-copy-id -i ~/.ssh/id/id_rsa.pub <user>@<remote_system_ip>
```

3. The remote machine should now ask for a passphrase instead of a password when connecting through SSH. 
