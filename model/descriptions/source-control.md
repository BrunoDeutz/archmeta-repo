Keeps every version of the code and of its tests, and lets a change be reviewed before it is merged.

It matters because a small team builds ArchMeta with AI and high test coverage, so a recorded, reviewable history of both code and tests is the base of the work. It serves the process Develop a feature.

The Source repository realizes it in the software layer, and the Git hosting infrastructure holds the repository. Source control has no data object of its own: the code is the thing it keeps, and the Build job reads the Source repository.
