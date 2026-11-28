A key that is allowed to sign licences. The Kernel carries these keys and trusts nothing else.

One record is one key. `keyId` is the primary key and the value a licence quotes in its `signedWith` field. `alias` is a human name for the key, so a person can tell which one is meant. `pem` holds the key itself in the usual text form.

One signing-key is referenced by many licences; each licence names exactly one. "Licence signer", which Key management realises, uses Website data to sign. The model keeps no other link from this entity, and the project "Customers, download and shop" leaves it unchanged. The view "Web Site data model" shows it beside the licence.
