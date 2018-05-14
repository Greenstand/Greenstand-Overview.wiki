# Welcome to the Development-Overview wiki!
## Current state (as of 05/14/2018):
	
* treetracker-production-postgres 4 GB / 80 GB Disk / NYC1 - Ubuntu development-postgres-2-READY-FOR-PRODUCTION
167.99.227.43 Copy	11 days ago	
More 
* treetracker-production 4 GB / 80 GB Disk / NYC1 - Ubuntu treetracker-test-staging-READY-FOR-PRODUCTION
206.189.207.26 Copy	11 days ago	
More 
* treetracker-dev-new 4 GB / 80 GB Disk / SFO1 - Ubuntu treetracker-test-staging-1524812800685
192.241.192.235 Copy	17 days ago	
More 
* treetracker-test-staging 4 GB / 80 GB Disk / AMS3 - Ubuntu 16.04.4 x64
159.65.199.249 Copy	20 days ago	

* development-postgres-2 1 GB / 25 GB Disk / SFO1 - Ubuntu 16.04.4 x64
107.170.246.116 - 25 days ago	

* treetracker-dev-postres-2 2 GB / 50 GB Disk / SFO1 - Ubuntu 17.10 x64
162.243.128.203 - 1 month ago	

* treetracker-ci 2 GB / 25 GB Disk / SFO1 - Ubuntu 16.04.4 x64
162.243.150.40- 1 month ago	

* development-postgres 2 GB / 40 GB Disk / SFO1 - Ubuntu treetracker-api-dev-1514590165122
104.236.153.87 - 4 months ago	

* treetracker-api-dev 512 MB / 20 GB Disk / SFO1 - Ubuntu 16.04.3 x64
45.55.4.155 - 5 months ago	

* treetracker 1 GB / 20 GB Disk / AMS3 - Ubuntu LAMP on 14.04
188.166.33.48 - 3 years ago	

* Greenstand.org, Shared hosting 156.67.236.37 (donated by EcoSystems East Africa Ltd, www.esea.co.tz.) Managed by @seb

## Inventory of domain names:
### treetracker.org
* Registered on GoDaddy
* DNS on DO (ns1-3.digitalocean.com)
* mx is gsuite - Can manage DNS directly by hand on DO’s network tab

Suggestion - use tools such as Terraform or bash script calling doctl to be declarative and check into GitHub (IAC pattern, Infrastructure as Code)?

### greenstand.org
* Registered on GoDaddy
* DNS GoDaddy

Suggestion - put DNS somewhere else (cloudflare would be cool, exploring other options would also be worthwhile).*

### MX G-Suite
Two Paid G Suite mx accounts, plus one free G-Suit account. 

Suggestion - put all domains on a single g suite account*

*Review domains ability to send mail, if this will be a necessary pursuit it’s good to have SPF, transactional mail, dkim, etc in place.*

*Database type the app will use and where they want to place that.*

Min viable - all services on one virtual server, using Apache vhosts for dev, www/naked domain (prod), database (mysql, etc). Cons - single point of failure, server is a pet and not cattle. Maintenance is a tricky, manual process.
 
# Scalable infrastructure proposal (From Jon with no H)
MVP++: multi-tier architecture
Database layer - consider DBaaS ( mLab, firebase, databaselabs.io, heroku), or continue to use DO and create DB cluster with droplets. If the database is to be fault tolerant or highly available, multiple virtual servers are required and it’s best to replicate to another DC. Hypervisors can go offline for ‘maintenance’ at DO’s discretion.
Object storage - images, static assets
App layer - Node.js application deployed to virtual server(s), communicating to DB layer, object storage, and front end web service or LB. redundancy provided by multiple app servers in a load balanced pool
Web service, reverse proxy and load balancer - DO’s LB product ($20 per month) works by creating two droplets running an HAProxy-like LB service, one acting as a primary LB and the other droplet available as a standby. There’s a floating IP issued to the pair - the primary is assigned the floating IP but the IP is assigned to the secondary in the event the primary is unavailable. A single HAProxy LB is not fault tolerant and can result in application outage if redundant LBs are not available to fail over to. Use of a CDN such as CloudFlare is also recommended to perform edge caching and CF provides similar load balancing services.

Optimization can be done at various layers - for example, the app layer can be containerized with use of Docker, the underlying virtual server infra can be provisioned with DevOps tooling, etc.

## Storing this information: once we scaled - databases of machines keeping track of what is managed - (DO's API will list out all virtual machines associated with your account)