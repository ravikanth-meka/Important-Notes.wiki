### To set the static IP of the VM:

* Change the "Network Adapter" to bridged mode in Oracle's Ubuntu VM system settings.
* Start Ubuntu VM 
* Type ifconfig
* ifconfig returns enp0s3 and lo, therefore,
* Type sudo ifconfig enp0s3 192.168.0.111 netmask 255.255.255.0 and you will set the static IP of the VM to 192.168.0.111.

* To print the current system ip address <br>
_ip route get 8.8.8.8 | awk '{print $NF; exit}'_