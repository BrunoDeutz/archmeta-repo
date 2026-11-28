The Kernel reads the repository into an in-memory model, checks it, and serves it to the Viewer. It writes every change back to the files and commits it to Git.

It is the one place that understands the text formats, so the Viewer and the Publisher never read files themselves. This supports the goal of one accurate view of the enterprise and keeps Git as the source of truth: there is no database. It never fails on model content; problems are reported as diagnostics instead.

It is a part of ArchMeta. The Desktop launcher starts it, the Viewer and the Publisher both use it, and it reads the Repository data, the model of what the repository holds. The Shared Kernel is the same program started on a server for a team.
