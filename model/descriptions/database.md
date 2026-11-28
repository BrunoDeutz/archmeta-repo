The database that stores the orders, and the licences issued. It is created by the project Customers, download and shop, with delivery on 2027-03-01.

It realises the Order store and the Licence store, and it is hosted in the Cloud account.

Its recovery time achieved (RTA) is one day. It is restored from a daily backup, which is the weak point under a service that asks to be back in minutes: Licence purchase asks for a recovery time objective of "030 Minutes", and it rests, through Sell a licence, Checkout and the Order service, on the Order store this database realises.
