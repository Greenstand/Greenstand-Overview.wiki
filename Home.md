# Welcome to the Development-Overview wiki!
## List current state:
App deployed to Digital Ocean droplets
* treetracker.org - 188.166.33.48
* dev.treetracker.org - 178.62.253.53
* treetracker-api-dev - 45.55.4.155

Shared hosting plan donated by DreamHost.com

Greenstand.org hosted donated server 156.67.236.37 

3rd party services: G-suit 

DNS  - 

Inventory of domain names:

treetracker.org
Registered on GoDaddy, DNS on DO (ns1-3.digitalocean.com), mx is gsuite
Can manage DNS directly by hand on DO’s network tab, or use tools such as Terraform or bash script calling doctl to be declarative and check into GitHub (IAC pattern, Infrastructure as Code).

greenstand.org
Registered on GoDaddy, DNS by DreamHost. Seeing that the registrant/admin/tech contact emails all point to jay@greenstand.org which is a liability in case the domain encounters issues - this would leave the email inbox unavailable if there are domain problems.
DNS can be managed through DreamHost’s admin portal, not sure if the DNS has an API that can be scripted or used in a declarative manner. May be a good idea to put DNS somewhere else (cloudflare would be cool, exploring other options would also be worthwhile).
G Suite mx (is this multiple accounts or one? For management ease keeping all domains on a single g suite account is better than splitting up accounts

Review domains ability to send mail, if this will be a necessary pursuit it’s good to have SPF, transactional mail, dkim, etc in place.


Tech stack appears to be Laravel, although the web app will be rewritten to use a different backend.

Find out what type of database the app will use and where they want to place that.

Min viable - all services on one virtual server, using Apache vhosts for dev, www/naked domain (prod), database (mysql, etc). Cons - single point of failure, server is a pet and not cattle. Maintenance is a tricky, manual process.
 
MVP++: multi-tier architecture
Database layer - consider DBaaS ( mLab, firebase, databaselabs.io, heroku), or continue to use DO and create DB cluster with droplets. If the database is to be fault tolerant or highly available, multiple virtual servers are required and it’s best to replicate to another DC. Hypervisors can go offline for ‘maintenance’ at DO’s discretion.
Object storage - images, static assets 
App layer - Node.js application deployed to virtual server(s), communicating to DB layer, object storage, and front end web service or LB. redundancy provided by multiple app servers in a load balanced pool
Web service, reverse proxy and load balancer - DO’s LB product ($20 per month) works by creating two droplets running an HAProxy-like LB service, one acting as a primary LB and the other droplet available as a standby. There’s a floating IP issued to the pair - the primary is assigned the floating IP but the IP is assigned to the secondary in the event the primary is unavailable. A single HAProxy LB is not fault tolerant and can result in application outage if redundant LBs are not available to fail over to. Use of a CDN such as CloudFlare is also recommended to perform edge caching and CF provides similar load balancing services.

Optimization can be done at various layers - for example the app layer can be containerized with use of Docker, the underlying virtual server infra can be provisioned with devops tooling, etc.

## Storing this information: once we scaled - databases of machines keeping track of what is managed - (DO's API will list out all virtual machines associated with your account)

