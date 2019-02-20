**Login HassleFree :D**

When we login to the remote machine, it will always asking password whenever you attempt to log in. So do the process below- to get rid of asking password every time-

generate key in your local machine using the command - `ssh-keygen`
go to the path _~/.ssh/_ in your local machine, you can see the following file- _id_rsa.pub_
copy this key to remote machine by the command `ssh-copy-id -i id_rsa.pub username@ip` **(Or)**
Just copy the .pub content and paste it to the target server's **authorized_keys** file

