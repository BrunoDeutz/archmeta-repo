One customer account as the identity service keeps it. It is created when a person signs up on the website, and it belongs to the project "Customers, download and shop", which delivers on 2027-03-01. It gives structure to the "Customer record".

One record is one account. `email` is the primary key. `accountType` says whether the customer is a company or a private person. `company` and `vat` apply to a company; `vatCheckedAt` is the date the VAT number was last checked, which supports invoicing to a legal standard. `country` is the customer's country. The three news fields keep the consent to receive news: `newsConsent` is the choice, `newsConsentAt` the date, and `newsConsentVersion` the wording that was shown, so the consent can be proven later.

One account places many orders; each order names it through `accountEmail`. The account is created through "Account and sign-in", which "Account page" realises, and the Account page uses Website data.
