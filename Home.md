1. Discover IP Space
  1. bgp.he.net (To get ip address)
  2. using who is in kali linux  (To get exact ASN)
    whois -h whois.cymru.com $(dig +short telsa.com)
  3. Using amass to find out subdomains
     ./amass intel -org telsa
     ./amass intel -asn 394161
  4. ARIN AND RIPE
    ARIN : whois.arin.net/ui/query.do
    RIPE : apps.db.ripe.net/db-web-ui/#/fulltextsearch
  5. SHODAN : org:"telsa"

2. TLDS, ACQUISITIONS AND RELATIONSHIPS
    To see the companies acquisition 
     1. Wiki
     2. www.crunchbase.com
     3. www.owler.com
     4. acquiredby.co
     5. Linkedin
     6. Reversewhois  : ./amass intel -d tesla.com -whois
     7. Builtwith.com
     8. Google dorks
    
3. Subdomain enumeration:
  
   1. Amass : ./amass enum -d telsamotors.com -ip
   2. subfinder :  subfinder -d tesla.com -t 25 -timeout 5 -silent

4. DNS Bruteforcing

   1.  ALL.TXT+(GO)ALTDNS + COMMONSPEAK -> MASSDNS/GOBUSTER3
 PROCESS 
         1. Donwload all.txt from jhaddix github
         2. Run this sed -e 's/$/.tesla.com/' -i all.txt  (.tesla.com is added at end of each line in all.txt)
         3. ./bin/massdns -r lists/resolvers.txt -t CNAME all.txt -o 5 > results
  massdns is faster than gobuster and massdns might have many false positives and server might block
  
   2.  Rapid7 FDNS :+1: 
 wget https://opendata.rapid.com/sonar.fdns_v2/2019-6-22-1561210331-fdns_any.json.gz
or which ever is latest data set
  pv<file name> | pigz -dc | grep -E "\.target\.org\"," | jq -r '.name'
  3. Certstream - Live transparency logs
certstream | grep -E "\.tesla\.com$"
 
3. FingerPrinting: When we try to indetify what application is made of what cms.
  
    1. Builtwith.com
    2. Wappalyzer
    3. Whatweb (kali linux)
    4. Enumerating different services using massscan and nmap
    Fine open ports using ( masscan -p1 -65535 $(dig +short tesla.com) --rate 10000
    Fingerprint using: (nmap -sV -p <ports from masscan> tesla.com --min-rate=10000
    5. Aquatone : used to identify open ports and take screenshots on open ports:
    cat tesla | aquatone -chrome-path /root/hacking/chromium-latest-linux/latest/chrome
    6. Wayback Enumeration: 
         archive.org/web entries, backunifier, ReconCat, Waybackurls (tomnomnom)
    7. Dorking: 
       Shodan Dorks ( org:"Tesla" , ssl:"Tesla"http.component:"Drupal", ssl:"Tesla"http.title:"Login")
       Censys Dorks
       Github Dork ( "tesla.com" password , "tesla.com" key, "tesla.com" api)
watch out for this dorky tool
https://github.com/codingo/dorky

4. Content Discovery : 
      1. Burp Crawler
      2. Linkfinder (python3 linkfinder.py -i "htpps://www.tesla.com/" -d -o cli)
     used to extract different end points url in java scripts
      3. jsparser
      4. Gobuster & Recursebuster 
            Gobuster (Dirburteforcing, dns , vhosts scanning)
    gobuster dir -u https://www.tesla.com -t 100 -w common.txt -s 200 -x php
    recursebuster -u https://www.tesla.com -w <wordlist>
      5. otxurls : echo "www.tesla.com" | otxurls | head -n 30
      6. waybackurls : echo "www.tesla.com" | waybackurls | head -n 30
      7. Burp plug in dr.watson based on red hunt labs
5. Parameter discovery :+1:
     1. Parameth : we have github tool and burp plug in avaialble used to bruth discover get and post parameters.


Automation:
1. Interlace: 
     interlace -tL domains.txt -c "amass enum -d_targe_" -o subdomains.txt -threads 20
2. LazyRecon : Easy for beginners.



