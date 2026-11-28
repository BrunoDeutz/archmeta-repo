The Source repository is where the code of ArchMeta lives, with its full history.

It exists because every release is built from it. It realises the Source control service, which serves Develop a feature, and is a part of the Build pipeline. Git hosting realises it.

The Build job uses it: each build reads the code from here, runs the tests and packages a version. In the model nothing else uses it.

The Release and Packaging Full view shows it in the chain from code to download.
