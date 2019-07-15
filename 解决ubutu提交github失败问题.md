```shell
ssh -T git@github.com 
Error:
Connection reset by 13.250.177.223 port 22
```
Solution:
```shell
rm /etc/ssh/ssh_host_*
sudo dpkg-reconfigure openssh-server
```