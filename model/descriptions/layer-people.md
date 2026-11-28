# People

The People layer holds the three actors the architecture is about: the Visitor, the Customer architect and the B9 founder. Each is defined once here and used at every other level. The business processes name the people who perform them, the business services the people they serve, and the uses relationships of the Software layer name them as the users of the software. Because the same element appears in both, the business view and the system view cannot disagree about who is involved.

## How it is organised

The actors are grouped by their relation to the company, in the order a person meets it:

- **Visitor**: anyone who reaches the website before having an account. They read what ArchMeta does and decide whether to try it.
- **Customer architect**: the enterprise or solution architect for whom ArchMeta is made. They own the repository outright, and they are the buyer and the daily user.
- **B9 founder**: the one person who builds, releases and supports the product today.

A Visitor who signs up becomes a Customer architect.

## Connection to the layers around it

- **Above**: no capability names an actor. Strategy is reached through the processes the actors perform or the services that serve them.
- **Below, in the Business layer**: the B9 founder is assigned to seven processes: Develop a feature, Describe the architecture, Publish the website, Release a version, Issue a licence by hand, Deliver a build by mail and Answer a support request. The Visitor is served by Product information. The Customer architect is served by Software delivery, Licence delivery and Support.
- **Below, in the Software layer**: the Visitor uses the Public website. The Customer architect uses ArchMeta, the Desktop launcher and the Viewer. The B9 founder uses ArchMeta, Licensing and the Build pipeline.

## Views

No view is dedicated to people. They appear in the views that show the work they do: Customer Support, Release and Packaging, Sales and Licensing and Web Presence, and the project views Sales and Licensing-full and Release and Packaging Full.

## What the projects change

- Customers, download and shop (delivery 2027-03-01) lets the Customer architect and the Visitor use an Account page and lets the Customer architect use a Checkout page. The manual processes of the founder are retired, so the founder's load falls.
- Support automation (delivery 2027-12-01) lets the Customer architect use a FAQ and a Support agent, in place of the Founder's mailbox.
- Client-server with an identity provider (delivery 2027-09-01) adds no actor to this layer.

The layer does not store a headcount or roles. It only records who takes part, so it shows where the company depends on one person, which is the main reason the layer exists.
