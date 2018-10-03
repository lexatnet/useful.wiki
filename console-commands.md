# generate new ssh key no passphrase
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


# copy public key on server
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

***

# create ssh tunnel for debugging (remote xdebug)
```
ssh -vv -R [<to host>]<to port>:<from host>:<from port> <ssh details>
```

-R [bind_address:]port:host:hostport  
Specifies that the given port on the remote (server) host is to be forwarded to the given host and port on the local side. This works by allocating a socket to listen to port on the remote side, and whenever a connection is made to this port, the connection is forwarded over the secure channel, and a connection is made to host port hostport from the local machine.

example : 
```
ssh -vv -R 9000:localhost:9000 somehost
```

***

# split file into chunks and join them together
```
split --bytes=1M <path to file> <path prefix to chunks>
```
If you are splitting a Text file and want to split it by lines you can do this:
```
split -l 1000 <path to file> <path prefix to chunks>
```
example:
```
split --bytes=1M /path/to/image/image.jpg /path/to/image/prefixForNewImagePieces
```

```
cat <path prefix to chunks> > <name of restored file>
```
example:
```
cat prefixFiles* > newimage.jpg
```