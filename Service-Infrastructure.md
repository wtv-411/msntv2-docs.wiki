The MSN TV 2 service is made up of a loosely connected set of web services running over HTTP and HTTPS. Known internally as "Anduril" according to comments within the scripts of the MSN TV 2 home page, these services utilized a combination of web technologies such as JavaScript and XML, and ran on top of IIS web servers (Windows) during the MSN TV 2's original run. These web services are what allowed the MSN TV 2 boxes to authenticate and be able to access the MSN TV service and the Internet.

# Service Types

## SG

Servers for main MSN TV services, such as login, account services, Mail, Chat, Discuss, etc. These services are self-contained and would serve web pages or specialized scripts, the latter reserved for more discrete processes such as login or mail checking. The scripts within these pages would communicate with the MSN TV 2 box through its ActiveX controls. According to sources on LinkedIn who have worked for Microsoft on the MSN TV 2, some services (like Mail or possibly login) would also communicate with extra services via AJAX or WebDAV to pull user data on the fly, although there isn't enough documentation confirming this.

SG servers were hosted on subdomains in the form of `sgN.msntv.msn.com`, or `sgN.trusted.msntv.msn.com` if it supported HTTPS. *N* is a number ranging from 1 to 4.

## Headwaiter

Servers for initial login and registration. The name is taken from the original WebTV's headwaiter servers, which hosted login services for WebTV/MSN TV boxes. Hosted on `headwaiter.trusted.msntv.msn.com `(HTTPS).

## Home

Hosted on `msntv.msn.com`. MSN TV 2 home page and Centers (aggregated info pages).

## Misc.

Includes feed services for Music Home (XML), Video Home (JavaScript), and radio stations list service. The original URLs for these services are currently unknown.

# Known Domains

**(T)** = Trusted service. Hosted over HTTPS.

## SG
- sg1.msntv.msn.com
- sg2.msntv.msn.com
- sg3.msntv.msn.com
- sg4.msntv.msn.com
- sg1.trusted.msntv.msn.com **(T)**
- sg2.trusted.msntv.msn.com **(T)**
- sg3.trusted.msntv.msn.com **(T)**
- sg4.trusted.msntv.msn.com **(T)**
- mail-sg1.msntv.msn.com - Mail SG domain
- mail-sg2.msntv.msn.com - Mail SG domain
- mail-sg3.msntv.msn.com - Mail SG domain
- mail-sg4.msntv.msn.com - Mail SG domain
- sync-sg1.trusted.msntv.msn.com - Sync SG domain **(T)**
- sync-sg2.trusted.msntv.msn.com - Sync SG domain **(T)**
- sync-sg3.trusted.msntv.msn.com - Sync SG domain **(T)**
- sync-sg4.trusted.msntv.msn.com - Sync SG domain **(T)**

## Home
- msntv.msn.com

## Help
- help.msn.com **(T)**
