# Design Overview for IPAM

## Inspiration/Use case

Inspiring idea/use case, we are first exploring.

We want to be able to store all Sterlings (and friends/family's) photos in a fairly persistent fasion,
on the web. And we don't want someone elses rules (like Facebook) to control who has access to what.

We want to integrate with existing photo album tools, be able to skim data from them, index/tag based
on the organizaiton that already exists, and persist that in a way that we can share bundles of photos
with whomever we choose.

IPAM itself will not alter the underlying file in any fashion. Changes to the metadata will be stored
separately from the file itself (a requirement for most non-image files, and a choice for image files).

## Inspiration/Use case II

Managing health/medical records is an analagous application (see HealthFrame). In that realm, you have a variety of marginally compatible systems and langauges. It is helpful to preserve all original files, and reference them. It is helpful to be able to share
summaries that are locked/secured differently. Much of the design below can be done in similar fashion.

## Technology

What IPAM keeps and shares is **objects**: some bytes that never change (objects are **immutable**), named by their hash,
which is the object's **ID**. (IPFS does the same, and calls it a CID.) The one exception is the numbered change files,
which say what is new ("Layout of a shared root", below).

An object may be held by several **peers**: IPAM servers, your own and other people's. As with a web address, a peer may
be unreachable, for a while or for good, so an object may be too. The ID says what an object is; which peer has it is only
a matter of where to get it. IPAM checks whatever a peer sends against the ID, so no peer can pass off something else.

"Storage", below, has the details, and why we do not use IPFS, our first plan.

A document (e.g. a photo) has many versions, each an object. Which objects make up one document is not stored, but worked
out: "Documents and rollup", below.

### ** Terminology **

- Object
  - some bytes, stored under their ID, that never change: e.g. a photo, a thumbnail, one version of a document
- ID
  - the hash of an object's bytes, so the same bytes have the same ID everywhere
- Peer
  - an IPAM server: it holds the storage its owner publishes, and shares it with the servers invited to connect
- Shared root
  - the folder, or S3 bucket, that holds what a server publishes ("Layout of a shared root", below)
- Pinning service
  - an optional peer, always on, that keeps what people pay it to keep
- Starting point
  - what to look at: a name, e.g. an album or a person's collection, whose latest version leads to everything in it
- File
  here FILE refers to what the person originally adds to the system, NOT an IPAM document
- Document
  - the unit IPAM considers the basic item being indexed. This is versioned, has many 'sections'
    and sub-parts, but its the level at which the indexer has decided (undecided) FILE will be grouped/considered.
  A document is a conceptual thing - not an actual file anyplace. The 'document' consists of all past and future
  versions of the data. It is not stored, and has no lasting ID: rollup works out which versions make it up.
- Rollup
  - working out which versions make up one document ("Documents and rollup", below)
- Versioned-Document-Instance
  The document conceptually has many versions. But at any point in time, you may examine a single version
  of the document. In fact, thats really mostly what the system operates on - is versioned document instances.
- Section
  A section is a portion of a Versioned-Document-Instance. Examples of sections include
  - Raw File
  - Metadata
    E.G.
    - Thumbnails (@todo could lump as part of metadata)
    - Tags

  Each section maybe separately permissioned, and encoded.
- Metadata
  - defined xxx, associated with individual documents
- actor
  - sub-types
    - person
    - bot/system
  - instances
    - owner (can make changes)
    - viewer
    - indexer (automated bot)
- subject
  - a thing the document is about
  - person, concept, pet, location, ...
- thumbnail
  - a section providing a small summary (sometimes automatically derived) data about a document
  - e.g. small image
- tag
  - something that can be marked as relevant to a document, and they have an associated thumbmail
  - a (schema-)typed string about a document
    EXPLAINER
    A typical 'tag' you might person in an image.
    Tags have two parts: KEY and VALUE. The KEY in this case would be "Person" - but not the STRING - person. Rather, a
    predefined open enumeration of values. So we predefine things like Person, and what they mean. But thie list of things
    that can be the KEY for the tag is open. ANYONE can add ANY to that list. This is like with Microsoft COM, and the IID.

    THe interpretation of the VALUE, depends on the KEY. This is why its critical there be universal agreement about 
    some set of predefined KEYS (like Person).
- set of metadata properties (LGP calls them tag-like things) that Sterling believes should not be lumped together with tags
  - e.g. Date, Rating, Comments, Title, FileName, Albums
  - **aside - this represents an area of disagreement, LGP leans towards merging these concepts as kinds of tags, and
    am open to any other name besides tag, for this generalized thing**
  - Metadata is the best name for this.
    ** I THINK WE ARE CLOSE TO A RESOLUTION HERE - MERGE TAG and these other metadata propties and just call them metadata properties - not tags **
    ** The objection sterling has to this is that ALL tags need a 'thumbnail' and NONE of the otehr properties do; and the set of enumerated known meaningful metadata keys
       are well formed for some of these and he wants them treated specially**
- person
  is a human (possibly lump in other animals here). Often they will have an email address
  and ability to login/authenticate with OAUTH2.

  - Each person, will have a current personal-thumbnail, which is an image which can be used in user interfaces
    to represent that person. It can be an avatar. (???)

### Document model

This is where the secret sauce lies (and abstraction here is why this will also work for medical records, or
nearly any other kind of data).

Define abstract schemas with mechanisms for tagging, FILEs (assocating extensible named attribtutes).

Permissions are by who holds which keys ("SECTIONS", below).

**Document details**

- the original file
- associated metadata
- who the 'creator' gives keys to
- user assignable 'thumbnail'

#### VERSIONING

Each version of a document has an ID (the hash of its bytes), and records what it is BASED_ON: the version, or versions,
it was made from. The original file is never altered: a version points to it, as one of its sections.

This way, you can always trace back and undo

#### SECTIONS

Every object is ENCRYPTED, each section separately. So a peer need not be trusted, or even private, and it does not
matter who keeps a copy. What you use to control access is management of KEYS (NOT WORKED OUT HOW TO HANDLE THIS).

But a leaked key cannot be taken back: whoever has kept a copy can read it.

It would be NICE if there was a way for keys to expire (technically not fully possible, but maybe pragmatically possible - like
with DRM).

#### API-Server

We will construct an API which allows easy access to adding FILEs, and new versions of documents (essentially the album
manager). It is part of the IPAM server, which holds the storage it publishes ("Storage", below), plus database INDEXES for
likely/interesting keys, which it can always rebuild from that storage.

In this way, it can always RECONSTRUCT and load balance requests.

The IPAM server is what talks to other peers.

#### AGENTS

You will install on your iphone or PC an agent, that watches directories, and PUSHES any file changes to the API-Server

In this way, the agents have a simple problem of finding data locally, and pushing/publishing it to your IPAM server.


## Operations/Use Case Scenarios

### Merging two Versioned-Document-Instance into a single Document

Imagine two different users enter Alabama.png and Alabama2.jpg into the system.
At some point, someone receives both through sharing. They notice they are the same and want
them treated as the same (they both show up in a gallery view next to one another and are indistinguishable).

How to handle this problem? One idea is DELETE one (but which?). And what about immutability didn't you understand?
Another approach is to create a MERGE record, saying this image SUBSUMES this other image. And indexes and futurue
queries can then tell that a merge has happened (and undo if they wish or accept if they wish). Rollup
("Documents and rollup", below) then treats them as one document. BASED_ON would not do for this, though it may list
several versions: it is part of the version, so everyone who has it would get the merge, while a MERGE record is each
person's own.

### Splitting a Versioned-Document-Instance into a two (orphaning)

This can happen if Sterling has added tags to our mutual photo of Croatia, and insists  on dumb names. I dont
like his names. So I want to mark those as unintertesting for me, and going forward think of this as my own
image, not subject to future updates from Sterling.

So I make a SPLIT record, naming a version: it, and what is based on it, is a document of its own. Nothing in the versions
changes: BASED_ON still says where they came from, and rollup ("Documents and rollup", below) keeps the two apart.


## Storage

How IPAM keeps and finds everything it stores (planned: none of this is written yet). It is loosely modeled on
peer-to-peer file sharing such as BitTorrent. This is about storage only: its objects are encrypted, so it does not
matter to this layer who keeps a copy. The keys to decrypt are separate, though giving them out will probably work the same
way, by invitation.

### Objects and IDs

- An object is some bytes that never change: a photo, a thumbnail, a section, one version of a document.
- Its ID is the hash of those bytes. So a copy from anywhere can be checked, a damaged one replaced from another, and two
  collections merged by taking every object from both.
- Links between objects hold IDs only, never addresses. An object cannot change without changing its ID, so an address
  inside one would go stale for good.
- Objects are stored encrypted, and the ID is the hash of the encrypted bytes, so anyone can copy and check an object
  without being able to read it.
- Encrypting gives different bytes each time, so the same photo imported twice is two objects (rollup still groups them).
  Copies made by sharing are the same object.

### Peers

Anyone can start an IPAM server. It holds whatever storage its owner chooses to publish, and that is all it offers to
others. Getting started needs no extra computer, cloud storage or paid service, except between two routers that cannot be
got through ("Networking", below).

Its owner invites others to connect. An invitation exchanges the two servers' keys, and only invited servers get in.
Connected servers fetch each other's objects peer to peer, from whichever has them.

Until something is pinned (below), it can be fetched only while a server holding it is running. And home computers sit
behind routers, so they need help to find each other, and some pairs need a relay to pass their data ("Networking", below).

### Layout of a shared root

A shared root is the folder, or S3 bucket, that holds what a server publishes. It has two folders:

- **Data:** the objects, each a file named by its ID. (With millions of them, probably split into subfolders by the first
  characters of the ID, as git does.)
- **Changes:** files numbered 1, 2, 3 and so on, each listing the IDs of objects added together.

So finding what is new does not mean looking through terabytes of Data: a reader remembers the number of the last change
file it read, and asks for the next until there is none.

To add objects:
1. Write each into Data under a temporary name, and rename it once it is all there.
2. Write a change file listing them, under the next free number, in a single step that fails if the number is taken (S3
   has this too, as a conditional write). If it fails, read what took the number, redo whatever depended on it (e.g. a new
   list of latest versions, "Finding things", below), and try the number after.

The change file is what makes an addition happen: readers see all of it or none, and no change file names an object that
is not yet there. A crash before step 2 leaves objects that no change file lists. They do no harm beyond taking space:
now and then the server can compare Data with what the change files list, and remove old leftovers.

Change files hold nothing but IDs, and are not encrypted, so a server needs no keys to follow them.

### Finding things

A server can be asked for:
- **What is new:** its change files after the last one the asker has read ("Layout of a shared root", above). Read from
  the first, they list everything it publishes.
- **Its starting points**, such as Sterling's albums: for each name, the ID of the latest version. Follow the IDs in it, to
  versions of documents, their sections, and earlier versions.

To get an object, IPAM asks the servers it is connected to. If none it can reach has it, it can only try again later; if
no server anywhere still has it, it is lost. IPFS could search its whole network; giving that up is acceptable because we
make copies on purpose (Copying, below).

A starting point is a name, not an ID, because following an ID leads only to that version and older ones. A hash cannot show
that a version is the latest, so the owner signs the list that says so. The list is an object too: the change file that
adds one says that it is the list, and the last such is current. Each server writes only its own list, so no two owners
overwrite each other. If two lists give versions of which neither is based on the other, both stand until someone makes a
version BASED_ON both.

### Copying

**When someone shares an album with you, your server keeps a copy of its objects, by default** (decided 2026-12-25).
That keeps the photos alive when someone's server goes away: everyone who shares an album is a backup of it. It also means:
- Sharing cannot be taken back. You can stop sharing new photos, not recall those already copied.
- Deleting has to be recorded (a DELETE, "Documents and rollup", below), or a deleted photo comes back from the next copy
  that still has it.
- It takes disk space, so there has to be a way to turn it off (e.g. for a very large album).

### Pinning

To keep something for good, people can sign up with a **pinning service**, if they wish. It is itself an IPAM server: one
that is always on, and keeps its storage with a cloud provider (through the S3 interface).

- You write **rules** for what to pin: anything you can fetch, not only your own. Your server applies them, as it has the
  keys and the rollups, and sends the service the IDs, which it then fetches. The service needs no keys.
- You can see how much you have pinned and what you pay for it, and change your rules or unsubscribe as you choose.
- The price is what it costs, with no profit: the service totals its provider's bill, and sets prices from how much each
  person has pinned. People pinning the same object share its cost, and the cost of downloading it goes to them too.
- Payment is likely in advance, as a month of a small account costs less than the fee for charging a card. When the money
  runs out, the data is unpinned after a grace period.

This can grow into a market: anyone pays to have anything kept, at a fair price that follows what storage costs. A pinning
service is only a server with a bill to share out, so others can run their own, and people can choose between them.

### How documents are stored

Each document-instance is stored as an object, so it has an ID. Each has a BASED_ON field, whose value is the ID of the
version (or versions) it came from, and the hash of the original file, copied from version to version. Nothing in it says
which document it belongs to.

Each SECTION MAYBE also is an object, with its own ID. The reason for this is to make ACTUAL document instances small, and
able to retain/re-use large sections/chunks just by pointer.

API-Server will maintain local cache/database of indexed info for documents (indexed metadata) for queries. It will
monitor/poll the peers it knows for changes, to keep its indexes up to date.

Most apps will NOT talk to peers directly, but use the API-Server to get or upload data/images/galleries/queries etc.
An IPAM server stores images it publishes or has copied; anything else it keeps is a CACHE (and maybe
configuration/control information).

Also - since sections are stored encrypted, the API-Server can store in its cache database decrypted
copies of this section information (be it thumbnails, or indexed sets of tags, or whatever).

### Documents and rollup

A document is not stored, and has no lasting ID: **rollup** works out which versions make it up, from what the versions say
and what people have said about them. The API-Server does it, and can redo it at any time. (The rollups in
[WTF](https://github.com/SophistSolutions/WhyTheFuckIsMyNetworkSoSlow/blob/v1-Dev/Documentation/Design.md) do the same for
the networks and devices it sees.)

- **Rules:** two versions are of one document when one is BASED_ON the other, or both came from the same original file. So
  importing a photo twice, or on two machines, still gives one document. As every version carries the original file's hash,
  this works even when the versions in between are unreachable. Both are in the version itself, not in a section, and
  encrypted: whoever can read a version can group it, and nobody else can.
- **People correct the rules,** with records of their own (objects too): a MERGE says that two versions are of one
  document; a SPLIT, that a version, and what is based on it, is a document of its own; a DELETE, that a document is
  deleted. A record overrides the rules, so a SPLIT holds although both sides came from one original file. Where one
  person's records disagree, the latest wins. Each person's rollup follows their own records, so two people can group
  differently.
- **To refer to a document,** name any of its versions: rollup finds the document that holds it.

Versions say only what they were made from (BASED_ON, and the original file); grouping is worked out when they are read.
So a better rule (e.g. one that matches a re-encoded copy) applies to old photos too, and a wrong grouping can be undone. A
rule should err toward keeping things apart: a missed match costs a MERGE, but a wrong one is much harder to see.

### Networking

Reaching a friend's server through both home routers is a part not to write ourselves. The first thing to try:
- [libtorrent](https://libtorrent.org/features.html)'s DHT, a public directory that BitTorrent clients keep among themselves,
  as the free meeting place: each server posts where it can be reached, signed with its key, and encrypted so only those
  invited can read it. libtorrent can also ask a router to open a port, if we want that.
- [libdatachannel](https://github.com/paullouisageneau/libdatachannel) for the connection: it gets through routers ("hole
  punching", by its [libjuice](https://github.com/paullouisageneau/libjuice)), and encrypts what it carries. That needs a
  free public STUN server, which tells each side the address it shows the internet.

Some pairs of routers cannot be got through, and need a relay, which a pinning service could be. Not yet checked: that
libtorrent's DHT serves well this way, without torrents.

[iroh](https://iroh.computer/) is the alternative: it connects peers by their keys and does the whole job, but its
[interface for C](https://github.com/n0-computer/iroh-c-ffi), and so for C++, is limited. BitTorrent itself fits poorly: a
torrent is a fixed set of files, and a collection keeps growing. Its
[hole punching](https://www.bittorrent.org/beps/bep_0055.html) also needs a third peer connected to both, with no relay to
fall back on.

### Why not IPFS

IPAM was first designed on [IPFS](https://ipfs.tech/), and keeps two of its ideas: naming things by their hash, and peers
with paid pinning. In December 2026 we dropped IPFS itself, as its future is doubtful: the team that maintained most of it
lost its funding, and
[stopped on September 30, 2026](https://cointelegraph.com/news/shipyard-winds-down-ipfs-protocol-labs-funding); a few people
[maintain it now](https://blog.ipfs.tech/2026-11-inside-the-ipfs-stack/).

[Perkeep](https://github.com/perkeep/perkeep) and [Peergos](https://github.com/Peergos/Peergos) are built on similar ideas,
and worth studying before we write this.

## Open questions

- Who is IPAM for first: Sterling's own collection, both families, or strangers? And what will it do for them that Google
  Photos, Immich or digiKam does not? (Perhaps: tags and history that outlive any one app or company.)
- Keys: who holds them, how one is given to a person or a group, and what happens when one is lost or leaked. Changing
  one is not simple: re-encrypting changes IDs, which BASED_ON names.
- Should the encryption be derived from the content, so that the same photo imported twice is one object? That saves space
  and pinning cost, but lets anyone holding a photo check that you have it. (Leaning no.)
- How do your friends get into a pinning service, to fetch what you pinned? Perhaps your server tells it whom to let in.
- Should someone else's DELETE hide your copy?
- After a shared root is restored from a backup, its change numbers must not be used again, or readers who had seen them
  skip what is now under them. How?
- Signing: is a server's key also its owner's identity, or does a person have their own, across their servers?
- As every object is encrypted, does storage need invitations at all? Requiring one limits who can connect to your
  server, and use its bandwidth.
- Does an album mean the exact versions it lists, or their documents (and so show later changes)?
- The form of an ID: SHA-256, probably, with the algorithm named in the ID so that it can change.
- How to show an album to someone who does not have IPAM (a link they can open).
