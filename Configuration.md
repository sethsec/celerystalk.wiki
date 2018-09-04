The power of celerystalk is that you can add any tool you want.  The install script drops a config.ini file in the celerystalk folder, however that is just the start. Add any tool you want using the [TARGET],[PORT],[OUTPUT], and [PATH] placeholders. 

The config.ini script is broken up into three sections:  

***Service Mapping*** - The first section maps multiple Nmap and Nessus service names to celerystalk service names (this idea was created by @codingo_ in [Reconnoitre](https://github.com/codingo/Reconnoitre) AFAIK).  
```
[nmap-service-names]
http = http,http-alt,http-proxy,www,http?
https = ssl/http,https,ssl/http-alt,ssl/http?
ftp = ftp,ftp?
mysql = mysql
dns = dns,domain,domain
```

***Domain Recon Tools*** - The second section defines the tools you'd like to use for subdomain discovery (an optional feature):
```
[domain-recon]
amass               : /opt/amass/amass -d [DOMAIN]
sublist3r           : python /opt/Sublist3r/sublist3r.py -d [DOMAIN]
```  

***Service Configuration*** - The rest of the confi.ini sections define which commands you want celerystalk to run for each identified service (i.e., http, https, ssh).    
* Disable any command by commenting it out with a ; or a #. 
* Add your own commands using [TARGET],[PORT],[OUTPUT], and [PATH] placeholders.

Here is an example:   
 ```
[http]
whatweb             : whatweb http://[TARGET]:[PORT] -a3 --colour=never > [OUTPUT].txt
cewl                : cewl http://[TARGET]:[PORT]/ -m 6 -w [OUTPUT].txt
curl_robots         : curl http://[TARGET]:[PORT]/robots.txt --user-agent 'Googlebot/2.1 (+http://www.google.com/bot.html)' --connect-timeout 30 --max-time 180  > [OUTPUT].txt
nmap_http_vuln      : nmap -sC -sV -Pn -v -p [PORT] --script=http-vuln* [TARGET] -d -oN [OUTPUT].txt -oX [OUTPUT].xml --host-timeout 120m --script-timeout 20m
nikto               : nikto -h http://[TARGET] -p [PORT] &> [OUTPUT].txt
gobuster-common     : gobuster -u http://[TARGET]:[PORT]/ -k -w /usr/share/seclists/Discovery/Web-Content/common.txt -s '200,204,301,302,307,403,500' -e -n -q > [OUTPUT].txt
photon              : python /opt/Photon/photon.py -u http://[TARGET]:[PORT] -o [OUTPUT]
;gobuster_2.3-medium : gobuster -u http://[TARGET]:[PORT]/ -k -w /usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt -s '200,204,301,307,403,500' -e -n -q > [OUTPUT].txt