# Launching your EC2
![image](https://github.com/user-attachments/assets/77e4996e-0eda-4053-b52a-3e88fae290bf)
### Choose instance type 
c5.2xlarge - this has 4 real cores  
![image](https://github.com/user-attachments/assets/92bcd1d2-4e1d-49ea-977b-1bb04cc82d3d)
### Create a new key pair  
![image](https://github.com/user-attachments/assets/0d1c3db1-1419-4ee1-a816-2450ceace5fe)  
Keep a track of your key pair, like in my case it is downloaded in ~/Download/. You will need it later.  
Launch the instance.  
Go to the instances.  
Click on instance ID.  
Got to the Security.  
![image](https://github.com/user-attachments/assets/f8aa5f5e-8d34-45ce-a445-f13607ec7275)  

Click on the Security Group link: launch-wizard  
Click on Security Group ID.  
![image](https://github.com/user-attachments/assets/d77c4985-6faa-4a92-9a73-681bf32a9be0)  

Click on Edit inbound rule:  
![image](https://github.com/user-attachments/assets/04afe774-dfbe-4799-9e50-9e21c98d3f5e)  

Click on Add Rule:  
![image](https://github.com/user-attachments/assets/a34b00bd-e158-4821-ad75-2653dba61ad5)  

ssh into the instance using the public IP:  
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ ssh -i ~/Downloads/my-aws-multi-core.pem ubuntu@18.130.198.187 
The authenticity of host '18.130.198.187 (18.130.198.187)' can't be established.
ED25519 key fingerprint is SHA256:U48FcGzdE1vK6TZl0eavgr/RAP0Ex+3bt0D+QmP/rzw.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '18.130.198.187' (ED25519) to the list of known hosts.
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@         WARNING: UNPROTECTED PRIVATE KEY FILE!          @
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
Permissions 0664 for '/home/vivekb/Downloads/my-aws-multi-core.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "/home/vivekb/Downloads/my-aws-multi-core.pem": bad permissions
ubuntu@18.130.198.187: Permission denied (publickey).
```
Change the permission of the ssh key file:  
chmod 400 ~/Downloads/my-aws-multi-core.pem  
Now you should be able to ssh into the newly launched EC2:  
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ ssh -i ~/Downloads/my-aws-multi-core.pem ubuntu@18.130.198.187 
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-1021-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sat Feb  8 20:34:44 UTC 2025

  System load:  0.0               Temperature:           -273.1 C
  Usage of /:   24.9% of 6.71GB   Processes:             157
  Memory usage: 1%                Users logged in:       0
  Swap usage:   0%                IPv4 address for ens5: 172.31.35.219

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status

The list of available updates is more than a week old.
To check for new updates run: sudo apt update

The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

To run a command as administrator (user "root"), use "sudo <command>".
See "man sudo_root" for details.
```
## Install mpi on EC2
```
sudo apt update
sudo apt install -y openmpi-bin openmpi-common openmpi-doc libopenmpi-dev
mpicc --version
gcc (Ubuntu 13.3.0-6ubuntu2~24.04) 13.3.0
Copyright (C) 2023 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
```
## Git clone the sample mpi_hello repository 
```
git clone https://github.com/vivekbhadra/mpi_programming.git
```
## Run the program on 4 different cores (assigned) 
```
while true; do taskset -c 0,1,2,3 mpiexec -n 4 ./mpi_hello; done
```
![image](https://github.com/user-attachments/assets/16af6799-40b5-44b3-977e-c872f83e4dd3)

## Run the program on all the vCores
```
while true; do mpiexec --bind-to core --map-by core -n 4 ./mpi_hello; done
```
![image](https://github.com/user-attachments/assets/8000d117-2ebd-4576-8dc4-0621758eab39)

Notice the difference in average load on each CPU(s).  
