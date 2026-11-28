# Introduction

This repository describes B9 Solutions, the company that builds and sells ArchMeta. It is written with ArchMeta itself:
every element, relationship, process and view on this site comes from text files kept in Git and read by the
ArchMeta Kernel. The site you are reading is the product's own output.

## Why the company exists

Enterprise architecture tools have kept the same shape, and four conditions now make that shape
the wrong one.

- **The repository is locked in.** A conventional tool holds the architecture in a proprietary database. The
  content a customer spent years building cannot leave without the vendor's cooperation.
- **AI changed the alternative.** A capable team can now build its own modelling application with AI. An EA product
  is no longer compared with other vendors but with the cost of doing it yourself.
- **The domains do not agree.** The application landscape, the data models, the processes and the change portfolio
  sit in separate tools. Each is right on its own, and impact analysis becomes a reconciliation of exports.
- **Architects are the only readers.** A model that only its authors can open fails executives, new joiners,
  auditors and delivery teams.

## What it aims for

1. **The customer owns the repository outright.** The model is readable text in the customer's Git. They can use it
   without ArchMeta, leave with it, or migrate into it.
2. **The repository is directly usable by AI.** The model is the interface. An assistant reads, reasons over and
   edits the files without an adapter or an export.
3. **Adopting costs less than building your own.** The price is set against the do-it-yourself liability, not
   against competitors' licences. It is not cheap because it does less.
4. **One accurate view of the enterprise.** Architecture, data, processes and projects live in one model and point
   at each other, so impact is a question asked of the model.
5. **Everyone can read the architecture.** The repository is published as a website whose outline the customer
   writes, so it reads as a story rather than an archive of diagrams.
6. **The company stays financially sustainable.** Revenue arrives on time and the books are correct, because
   invoicing and accounting follow a standard set by law.

## The principles behind the product

- **Built with AI.** A team this small reaches a high test coverage only because AI carries the cost of the tests.
  The claim is quality, not speed.
- **Built for AI.** `.arch`, `.data`, `.bpmn` and `.md` are plain text an AI already understands.
- **The content is the asset.** Tools get replaced; the content has to survive them. Ownership is a property of the
  file format, not a licence term.
- **Own your metamodel.** Types are declared in `.metamodel` files in the repository. ArchiMate and C4 are examples of
  the mechanism, not privileged vocabularies.
- **A self-describing repository.** The meaning of each type and element is written in the repository. A newcomer and
  an AI read the same explanation.
- **Interlinked domains.** A process step points at the element that performs it, an application at the data it
  owns, a project at everything it changes.
- **The repository tells a story.** The site is how the organisation reads the model.

## How the application follows from this

- **The Kernel** reads the repository into one in-memory model, reports what it cannot resolve instead of failing,
  and serves the model over HTTP.
- **The Viewer** is where an architect adjusts and curates the model. Every gesture is staged, then committed to
  Git.
- **The Publisher** turns the same model into this static website.
- **There is no database.** Git is the source of truth, and the AI assistant writes the same files a person does.

## How this repository is organised

The model is cut into layers, each explained on its own page:

1. **Strategy** — the capabilities of B9 Solutions.
2. **People** — the actors.
3. **Business** — the services offered and the processes that deliver them.
4. **Business objects** — what the business talks about.
5. **Application** — the application services and the data they handle.
6. **Software** — the systems and their containers.
7. **Infrastructure** — what the software runs on.
8. **Two data models** — the website's records and the repository's own structure.

Three decided projects show the company's next steps:

- **Customers, download and shop:** customers buy and download ArchMeta on their own.
- **Support automation:** a FAQ and a Support agent answer customers at once.
- **Client-server with an identity provider:** one Kernel serves a whole team, with sign-in through the customer's own
  identity provider.
