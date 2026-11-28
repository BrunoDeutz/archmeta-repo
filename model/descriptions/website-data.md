# Website data

This data model describes what B9 Solutions' website and its licensing keep about customers and what they receive. It is the logical structure behind the buying and downloading of ArchMeta, drawn in the view "Web Site data model". The customer owns the repository outright; the website data holds only what the company needs to sell, invoice and prove who may run the product, never the customer's architecture.

## The logic

The model has two parts that differ in age.

- **The licensing core, live today.** A licence is a signed record of a customer's limits, and a signing key is the key it was signed with.
- **The shop, delivered by the project "Customers, download and shop" on 2027-03-01.** Customer accounts, orders, invoices and releases are marked future until then. Today licences are issued by hand and builds delivered by mail; the project retires both processes.

The chain of keys reads in one direction: a customer account places orders; an order names the licence it produced; an invoice names the order it bills; a licence names the key that signed it. A release stands apart: it is a downloadable build, not tied to an account.

## Main entities

- **licence** and **signing-key**: the signed limits and the keys allowed to sign them. The licence points to its key through `signedWith`.
- **customer-account**: who the buyer is, including company, VAT number, country and the consent to receive news, with its date and the wording shown.
- **order**: what one account bought, the tier, the amount, the VAT rate, the payment reference and the licence issued.
- **invoice**: the legal document of one order, with a number, a date and a total, which the company must produce to a legal standard.
- **release**: one version of ArchMeta for one platform, with the file to download and its checksum.

## How it connects to the layers around it

Each entity is linked, by an association, to the application data object it gives structure to:

- licence to "Licence file"
- customer-account to "Customer record"
- order to "Order record"
- invoice to "Invoice record"
- release to "Release package"

Above, those data objects belong to the application layer, where "Licence issuing", "Account and sign-in", "Checkout", "Invoicing" and "Build and release" access them. Below, the software layer uses the model: "Licence signer" uses Website data today, and "Order service" and "Account page" do once the project "Customers, download and shop" delivers.

## Views and projects

- The view "Web Site data model" shows every entity and its keys; the published site lists it under the section "Data". The view "Sales and Licensing-full" also places every entity.
- The project "Customers, download and shop" creates customer-account, order, invoice and release, together with their associations to the application records. It leaves licence and signing-key unchanged.

The model is a logical design. It says what each record means and how records point to one another, not which database holds them.
