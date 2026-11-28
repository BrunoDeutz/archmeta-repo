The Build job is the container of the Build pipeline that runs the tests and packages a version of ArchMeta for PC and for Mac.

It exists because the company is one person working with AI and high test coverage: a version is only released after the tests pass, and the packaging is done by a script, not by hand. It realises the Build and release service.

It reads the code from the Source repository and uses it as its input. When the project "Customers, download and shop" is delivered (2027-03-01), it also puts the packages it builds into the Download store, from where the Download page offers them to customers.
