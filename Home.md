Welcome to the odle wiki!

# == Example Usage ==

## Convert Burp to nmap script scan
```
cat burp-scan.xml | ruby bin/odle --burp | gron | grep -i affected | cut -d \" -f4 | cut -d/ -f3 | cut -d' ' -f1 | sort | uniq | xargs printf "nmap -sS -Pn -p 21 --script ftp-anon %s \n"

nmap -sS -Pn -p 21 --script ftp-anon apis.google.com 
nmap -sS -Pn -p 21 --script ftp-anon developer.cdn.mozilla.net 
nmap -sS -Pn -p 21 --script ftp-anon developer.mozilla.org 
nmap -sS -Pn -p 21 --script ftp-anon fakesite.com 
nmap -sS -Pn -p 21 --script ftp-anon fonts.googleapis.com 
nmap -sS -Pn -p 21 --script ftp-anon safebrowsing-cache.google.com 
nmap -sS -Pn -p 21 --script ftp-anon safebrowsing.google.com 
```

