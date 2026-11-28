One published version of ArchMeta for one platform, with the file to download and its checksum. It is created by the project "Customers, download and shop", delivered on 2027-03-01, which lets customers download ArchMeta for PC or Mac themselves; until then builds are delivered by mail. It gives structure to the "Release package".

One record is one downloadable file. `version` is the primary key. `platform` says which system the file is for. `fileName` is the file to download. `sha256` is its checksum, so a customer can confirm the download is intact.

A release has no link to an account or an order in this model. A release is created when a version is published, the last step of "Release a version", whose packages "Build and release" handles.
