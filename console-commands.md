
#generate new ssh key no passphrase
```
ssh-keygen -b 2048 -t rsa -N "" -C "comment" -f "filename"
```
-b bits  
Specifies the number of bits in the key to create. For RSA keys, the minimum size is 768 bits and the default is 2048 bits. Generally, 2048 bits is considered sufficient. DSA keys must be exactly 1024 bits as specified by FIPS 186-2.

-t type  
Specifies the type of key to create. The possible values are ''rsa1'' for protocol version 1 and ''rsa'' or ''dsa'' for protocol version 2.

-N new_passphrase  
Provides the new passphrase.

-C comment  
Provides a new comment.

-f filename
Specifies the filename of the key file.

***


#copy public key on server
```
cat ~/.ssh/rsa-key.pub | ssh <ssh details> "cat >> ~/.ssh/authorized_keys"
```

***

# create virtual machine from iso install
```
virt-install --name template --ram 2048 --disk path=/mnt/space/kvm/images/template.img,size=30 --vcpus 2 --os-type linux --os-variant ubuntutrusty --network bridge=br0 --graphics none --console pty,target_type=serial --location '/home/lex/tmp/ubuntu-14.04-server-amd64.iso' --extra-args 'console=ttyS0,115200n8 serial'
```

***

# Mount a remote SSH folder in Ubuntu (cmd and GUI)

Connecting to a server across the internet is much more secure using SSH. There is a way that you can mount a folder on a remove server using the SSHFS service (based on the SSH File Transfer Protocol).

Open terminal and follow these steps:

- Install sshfs  
```
sudo apt-get install sshfs
```
- Add yourself to the fuse group  
```
sudo adduser yourname fuse
```
- Log out and in again  
- Create a directory to mount the remote folder in (eg. in your home directory or in /media…)  
```
mkdir ~/yourmountdirectory
```
- Mount the remote server  
```
sshfs username@host:/remotepath ~/yourmountdirectory
```
You'll be prompted to save the server key and for your remote password.  
Now you should be able to cd into the directory and start using it as if it was local.  

- To unmount sshfs enter this command  
```
fusermount -u ~/yourmountdirectory
```