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
  
   
