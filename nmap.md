# nmap guide

default scan: `sudo nmap x.x.x.x`

port scan: `sudo nmap x.x.x.x -p xx`

port scan (range): `sudo nmap x.x.x.x -p x-xx`

port scan (select): `sudo nmap x.x.x.x -p x,xx,xxx`

## FLAGS

`-p`: specify port

`-Pn`: run a simple SYN scan, treats hosts as online and skips host discovery (no ping)

`-sV`: service/version detection

`-A`: OS detection, version detection, script scanning, and traceroute

`--top-ports x`: filter by top x ports

