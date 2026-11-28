One signed licence: the permission a customer holds to run ArchMeta, with the limits the Kernel obeys. The Kernel checks the licence when it starts.

One record is one licence. `licensee` is the customer's legal name and the primary key. `elements` is the number of elements the licence allows. `git` and `multiUser` switch those capabilities on or off. `expiry` is the date it stops being valid. `signedWith` names the key that signed it, and `signature` holds the signature, so the licence cannot be changed unnoticed.

Each licence points to exactly one signing-key through `signedWith`; one key signs many licences. Each order produces one licence through its own `licensee` field. The entity describes the same thing the application reads as the "Licence file", to which it is associated.

It is created by "Licence signer" when a licence is issued, by hand today and from an order once the project "Customers, download and shop" delivers on 2027-03-01. It is read by the Kernel, which checks it.
