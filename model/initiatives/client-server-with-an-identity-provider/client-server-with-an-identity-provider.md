One Kernel on the customer's server for a whole team, with sign-in through the customer's own identity provider. The desktop version stays. Decided on 2026-11-25, delivery planned for 2027-09-01.

Today ArchMeta runs on one person's machine: the Kernel and the Viewer are started together, for one architect. A team that shares one repository needs one Kernel that every member's browser reaches. It also needs each member to sign in with the account their organisation already manages.

What it adds:

- **Software:** a *Shared Kernel*, part of ArchMeta, which realises Model authoring for a team. The Viewer uses it, it reads the repository data, and it signs people in through the *Customer's identity provider*.
- **Infrastructure:** a *Team server* at the customer, which runs the Shared Kernel.
- **A sequence:** *Sign-in through the identity provider*, which shows the exchange step by step.

Nothing is retired: the desktop version stays for one architect working alone. The repository stays in the customer's Git, so a team keeps owning its content as a single user does.
