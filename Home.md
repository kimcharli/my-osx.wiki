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



# [ipsec in centos](ipsec-in-centos)
# [ssh tunnel](ssh-tunnel)

