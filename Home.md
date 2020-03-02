Welcome to the gg wiki!

# web
- https://my.vultr.com/billing/

# auto ssr

`yum -y install wget`

`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubi/doubi/master/ssr.sh && chmod +x ssr.sh && bash ssr.sh`

# bbr

`yum -y install wget`

`wget --no-check-certificate https://github.com/teddysun/across/raw/master/bbr.sh`

`chmod +x bbr.sh`

`./bbr.sh`

## check
`lsmod | grep bbr`

## close 
### look
`firewall-cmd --state`

### stop
`systemctl stop firewalld.service`

### stop open auto
`systemctl disable firewalld.service`