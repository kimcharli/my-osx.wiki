[[_TOC_]]

# Products
[SRX vSRX](SRV-vSRX)

# local httpd

## terminate and start up
```bash
ckim-mbp:my-osx.wiki ckim$ cd docker-compose/all/
ckim-mbp:all ckim$ docker-compose down
Stopping all_nginx_1 ... done
Removing all_nginx_1 ... done
ckim-mbp:all ckim$ docker-compose up -d
Creating all_nginx_1 ... done
ckim-mbp:all ckim$ 
```

## setup markdown reader environment

Attemped https://hub.docker.com/r/gitlab/gitlab-ce/, but it took heavy CPU load.

### once: clone strapdown
```bash
ckim-mbp:~ ckim$ cd PycharmProjects/
ckim-mbp:PycharmProjects ckim$ git clone git@github.com:kimcharli/strapdown.git
Cloning into 'strapdown'...
remote: Counting objects: 281, done.
remote: Total 281 (delta 0), reused 0 (delta 0), pack-reused 281
Receiving objects: 100% (281/281), 410.66 KiB | 391.00 KiB/s, done.
Resolving deltas: 100% (139/139), done.
ckim-mbp:PycharmProjects ckim$
ckim-mbp:PycharmProjects ckim$ cp -r strapdown/v/0.2/ my-osx.wiki/js/strapdown

```

### interim
for <file>.md, create <file>.html from <md-template>.html by replacing <context/> with the content of <file>.md

### TODO: create ssi or fastcgi 



# [ssh tunnel](ssh-tunnel)

# ssh tunnel 

To create a tunnel to remote server.

## OSX tuntap

Download and install package from http://tuntaposx.sourceforge.net/development.xhtml.

## Permit tunnel from target server

```bash
vcpe@server15:~$ grep PermitTunnel /etc/ssh/sshd_config
PermitTunnel yes
vcpe@server15:~$
```

restart ssh service if required for Ubuntu
```bash
vcpe@server15:~$ sudo systemctl restart ssh
```

restart ssh service if required for RHEL/CentOS
```bash
vcpe@server15:~$ sudo systemctl restart sshd
```

## Activate tunnel

```bash
ckim-mbp:all ckim$ sudo ssh -Tf -w 0:0 server15 "ip a add 192.168.123.1/24 dev tun0 && ip l set up tun0 " ; sudo ifconfig tun0 192.168.123.2 192.168.123.1  ; sudo route -n add 192.168.122.0/24 192.168.123.1
root@10.13.132.78's password: 
add net 192.168.122.0: gateway 192.168.123.1
ckim-mbp:all ckim$ ckim-mbp:all ckim$ ps -ef | grep tun0
    0  6567     1   0 11:49PM ??         0:00.00 ssh -Tf -w 0:0 server15 ip a add 192.168.123.1/24 dev tun0 && ip l set up tun0 
  501  6665  1908   0 11:59PM ttys007    0:00.00 grep tun0
ckim-mbp:all ckim$ 


```

Check tun0 and route table created
```bash
ckim-mbp:all ckim$ ifconfig tun0
tun0: flags=8851<UP,POINTOPOINT,RUNNING,SIMPLEX,MULTICAST> mtu 1500
        inet 192.168.123.2 --> 192.168.123.1 netmask 0xffffff00 
        open (pid 6470)
ckim-mbp:all ckim$ 
ckim-mbp:all ckim$ route -q get 192.168.122.0/24
   route to: 192.168.122.0
destination: 192.168.122.0
       mask: 255.255.255.0
    gateway: 192.168.123.1
  interface: tun0
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0 
ckim-mbp:all ckim$ 
vcpe@server15:~$ ip route get 192.168.123.0/24
broadcast 192.168.123.0 dev tun0  src 192.168.123.1 
    cache <local,brd> 
vcpe@server15:~$ 

```

## Terminate Tunnel

```bash
ckim-mbp:all ckim$ ps -ef | grep tun0
    0  6567     1   0 11:49PM ??         0:00.00 ssh -Tf -w 0:0 server15 ip a add 192.168.123.1/24 dev tun0 && ip l set up tun0 
  501  6665  1908   0 11:59PM ttys007    0:00.00 grep tun0
ckim-mbp:all ckim$ 
ckim-mbp:all ckim$ sudo kill -9 6567
ckim-mbp:all ckim$ 
ckim-mbp:all ckim$ ifconfig tun0
ifconfig: interface tun0 does not exist
ckim-mbp:all ckim$ 
ckim-mbp:all ckim$ ssh server15 ip a show tun0
Device "tun0" does not exist.
ckim-mbp:all ckim$ 

```







