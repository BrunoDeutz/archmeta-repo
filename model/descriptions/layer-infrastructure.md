# Infrastructure

The Infrastructure layer is what the software runs on: the account at the cloud provider, the services inside it, the founder's workstation the product runs on and the browser it is read in. It is the bottom of the model. Its purpose is to make visible what B9 depends on, and how quickly each dependency can be back.

## How it is organised

Each element has a type from the infra metamodel and a realisation or hosting relationship; all but the Cloud account, DNS and CDN carry an achieved recovery time (RTA). Three groups follow from that:

- **Hosted in the cloud account.** The Cloud account hosts DNS, CDN, Static hosting and Key management. DNS flows to the CDN and the CDN to Static hosting: the path of a visit to the public site.
- **Developer tools.** Git hosting and CI runner serve the source code and its checks. The Founder's workstation and the Browser are where the product runs.
- **Support.** The Founder's mailbox is the single channel for customer mail.

The achieved values matter because they travel upward: a requirement set on the business is compared with what the infrastructure delivers.

## Connection to the layers above

Elements here realise the software layer. The Founder's workstation realises the Desktop launcher, the Kernel and the Publisher. The Browser realises the Viewer. Static hosting realises the Public site, Key management the Licence signer, Git hosting the Source repository, the CI runner the Build job and the mailbox the Email service. Nothing sits below this layer.

## Main elements

- Cloud account, DNS, CDN, Static hosting, Key management.
- Git hosting, CI runner.
- Founder's workstation, Browser, Founder's mailbox.
- Added by projects: Identity, Function runtime, Database, Object storage, Team server.

## Views

The infrastructure view is held in the project Customers, download and shop and draws the whole layer, with the services that project adds. The Cloud account and the Database also appear in the project's Sales and Licensing-full view, which the site publishes, and the CI runner in Release and Packaging Full. They are not part of the published Business views listed in the site's table of contents.

## What projects change

- **Customers, download and shop** (delivery 2027-03-01) adds Identity, Function runtime, Database and Object storage to the Cloud account. Static hosting also realises the Download page and the Checkout page. The Database carries an RTA of one day, while Licence purchase, which rests on the Order store it realises, asks for an RTO of "030 Minutes".
- **Client-server with an identity provider** (delivery 2027-09-01) adds the Team server, which the customer runs, and which realises the Shared Kernel.
- **Support automation** (delivery 2027-12-01) makes Static hosting realise the FAQ and Function runtime the Support agent.
