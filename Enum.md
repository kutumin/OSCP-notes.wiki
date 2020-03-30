# NMAP

nmap -Pn -T4 -A -v 1.1.1.1
 
https://highon.coffee/blog/nmap-cheat-sheet/

## scan the 1024 most common ports, run OS detection, run default nmap scripts
nmap -A -oA nmap <targetip>	

## Scan more deeply, scan all 65535 ports on $targetip with a full connect scan
nmap -v -sT <targetip> -p- 

## more options
nmap -sV -sC -v -A <targetip> -p- 
nmap -sT -sV -A -O -v -p 1–65535 <targetip> 

## my preference
nmap -sV -sC -v -oA output <targetip>
nmap -p- -v <targetip>
