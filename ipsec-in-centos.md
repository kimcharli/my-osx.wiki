# purpose
To access VMs created on private bridge virbr0 of a server from intranet

# environment
- VPN server 10.85.192.5 to expose 192.168.122.0/24 ( .1 - .100 )
- centos 7.5
- client osx 10.14
- iptables

## TODO
- RSA
- ubuntu and windows
- firewalld

# server setup
## package install
```
sudo yum install libreswan strongswan
sudo ipsec initnss 
sudo systemctl start ipsec
sudo systemctl enable ipsec
```
## setup keys (not used in this example)
```
[contrail@server2 ~]$ sudo ipsec newhostkey --output /etc/ipsec.d/hostkey.secrets
Generated RSA key pair with CKAID e69ac126a840038c10e5ddc3e5acab67b6bd0e28 was stored in the NSS database
[contrail@server2 ~]$ sudo ls /etc/ipsec.d/
cert9.db  hostkey.secrets  key4.db  pkcs11.txt  policies
[contrail@server2 ~]$ sudo ipsec showhostkey --list
< 1> RSA keyid: AwEAAfFRU ckaid: e69ac126a840038c10e5ddc3e5acab67b6bd0e28
[contrail@server2 ~]$ sudo ipsec showhostkey --left --ckaid e69ac126a840038c10e5ddc3e5acab67b6bd0e28
        # rsakey AwEAAfFRU
        leftrsasigkey=0sAwEAAfFRUhItqPuksWSY1t5shqpizI2Bl5+i86f/kLpIGFmggGCThUEd5jjSmIzv7VXxUE1pqH9qO2u4gUG8Ce5zztrR46/5TRMN/s1rijaafe3SY50LsiXdeeBhJHjgX80jbISsN88iS13oe4q1+bOB8kaRtKRaHQh46//YeqJMtLVbdMa7x3/6kqd8w4iBSQaGJiBGvyRZDebdVSwlBVQJ94vhpsv/EuEaCAzWAaJLal12qCXIGYTB7fKeqM9YPwaBj7tWpPeDHlPRlRqKMS5nU8Wo9Tnp3GT5jsrTADGxNcovoawzqcnpsap/M5adssSldzJPwfyJZ/8GFX37T7u5s6V3dNj0jCFvZp71KGJqCFG2gjgNer7LIyXng+AEsohPu/oT2Zuep1FBmRat2pjJM+AzvmNUaHAKHPewdln467YNmjx8ACWXyjbwVpsuqVAwJgTxwK7q3lUlcap1hNrIaQDFZ1gIUJ3ydeovtU6hJzQJ3IduIBx414ADghLMSieFXrHKkyigIlSz9KAr3AXUt9sM9Th9ljmIfp4SbAkfePpJChgjmB6a+odAyit41agCAfuqhZwEyGRVoG185tQLgEa1o/eG2YSmpvZiKOm5D1Z1yqFYo/NUMLv8vH4NoRM=
[contrail@server2 ~]$ 
```

## add configuration
/etc/ipsec.d/server2-virbr0.conf
- typically, left as local host, right as remote host 
```
conn server2-virbr0
    authby=secret
    pfs=no
    auto=add
    rekey=no
    left=10.85.192.5
    #leftid=@server2.pslab.net
    leftsubnet=192.168.122.0/24
    #net.ipv4.conf.virbr0.proxy_arp=1 
    rightaddresspool=192.168.122.200-192.168.122.210
    right=%any
    cisco-unity=yes
    modecfgdns=10.85.192.2
    leftxauthserver=yes
    rightxauthclient=yes
    leftmodecfgserver=yes
    rightmodecfgclient=yes
    modecfgpull=yes
    xauthby=pam
```    

## add secret
/etc/ipsec.d/server2-virbr0.secrets
```
10.85.192.5 %any : PSK "KeyForServer2Virbr0"
```

## enable forwarding for br0 and virbr0
```
[contrail@server2 ~]$ cat /etc/sysctl.conf | grep -v "#"
net.ipv4.ip_forward = 1

[contrail@server2 ~]$ 
[contrail@server2 ~]$ /sbin/sysctl -a --pattern 'net.ipv4.conf.(br0|virbr0).forw'
net.ipv4.conf.br0.forwarding = 1
net.ipv4.conf.virbr0.forwarding = 1
[contrail@server2 ~]$ 
```

## setup iptables

allow ports and protocols
```
sudo iptables -I INPUT 1 -i br0 -p udp --dport 500 -j ACCEPT
sudo iptables -I INPUT 1 -p 50 -j ACCEPT        
sudo iptables -I INPUT 1 -p 51 -j ACCEPT
```

in firewalld (and make it permanent)
```
sudo firewall-cmd --add-port=50/udp
sudo firewall-cmd --add-port=51/udp
sudo firewall-cmd --add-port=500/udp
sudo firewall-cmd --reload
```


allow forwarding in between 192.168.122.200 to 192.168.122.0/24
```
sudo iptables -I FORWARD 1 -s 192.168.122.0/24 -d 192.168.122.0/24 -j ACCEPT
```

in firewalld
```
sudo firewall-cmd --add-rich-rule="rule family=ipv4 source address=10.1.0.0/24 destination address=10.1.0.0/24 port port=80-8443 protocol=tcp accept"
```


save
```
sudo iptables-save | tee /etc/sysconfig/iptables
```


# OSX setup
- in Network Preference, click + in left pane
  - set interface to VPN, select VPN Type to Cisco IPSec, and set Service Name (i.e. server2-virbr0)
- in Authentication Settings
  - set Shared Secret to _KeyForServer2Virbr0_and leave Group Name empty.
- set Server Address to 10.85.192.5, and Account Name for a user name registered in the server, and its password in Password


# misc
- useful to monitor the count
```
 [contrail@server2 ~]$ sudo iptables -Z INPUT

[contrail@server2 ~]$ sudo iptables -nvL | grep prohi
    1   277 REJECT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            reject-with icmp-host-prohibited
40056 2136K REJECT     all  --  *      *       0.0.0.0/0            0.0.0.0/0            reject-with icmp-host-prohibited
```

