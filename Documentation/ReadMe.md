# Design Overview for IPAM

## Inspiration/Use case

Inspiring idea/use case, we are first exploring.

We want to be able to store all Sterlings (and friends/family's) photos in a fairly persistent fasion,
on the web. And we don't want someone elses rules (like Facebook) to control who has access to what.

We want to integrate with existing photo album tools, be able to skim data from them, index/tag based
on the organizaiton that already exists, and persist that in a way that we can share bundles of photos
with whomever we choose.

IPAM itself will not alter the underlying document in any fashion. Changes to the metadata will be stored
separately from the document itself (a requirement for most non-image files, and a choice for image files).

## Inspiration/Use case II

Managing health/medical records is an analagous application (see HealthFrame). In that realm, you have a variety of marginally compatible systems and langauges. It is helpful to preserve all original documents, and reference them. It is helpful to be able to share
summaries that are locked/secured differently. Much of the design below can be done in similar fashion.

## Technology

Everything IPAM stores is an **object**, named by the hash of its bytes: its **ID**. (IPFS does the same, and calls it a
CID.) Objects are kept at **locations**, which are URLs. The ID says what an object is; a URL is only a hint at where to find
it. IPAM checks whatever a location returns against the ID, so nobody running a location can pass off something else.

"Storage", below, has the details, and why this replaced our first plan, IPFS.

** something about rollups (ala blockchain) here or below?? **

### ** Terminology **

- Object
  - some bytes, stored under their ID, that never change: e.g. a photo, a thumbnail, one version of a document
- ID
  - the hash of an object's bytes, so the same bytes have the same ID everywhere
- Location
  - where to look: a URL where objects are kept, e.g. a folder on a disk, a home server, a web site
- Starting point
  - what to look at: a name, e.g. an album or a person's collection, whose latest version leads to everything in it
- File
  here FILE refers to what the person originally adds to the system, NOT an IPAM document
- Document
  - the unit IPAM considers the basic item being indexed. This is versioned, has many 'sections'
    and sub-parts, but its the level at which the indexer has decided (undecided) FILE will be grouped/considered.
  A document is a conceptual thing - not an actual file anyplace. The 'document' consists of all past and future
  versions of the data (maybe?).
- Versioned-Document-Instance
  The document conceptually has many versions. But at any point in time, you may examine a single version
  of the document. In fact, thats really mostly what the system operates on - is versioned document instances.
- Section
  A section is a portion of a Versioned-Document-Instance. Examples of sections include
  - Raw File
  - Metadata
    E.G.
    - Thumbnails (@todo could lump as part of metadata)
    - Version information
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

- Aliases for Document: File

This is where the secret sauce lies (and abstraction here is why this will also work for medical records, or
nearly any other kind of data).

Define abstract schemas with mechanisms for tagging, FILEs (assocating extensible named attribtutes).

Some permissions mechanism (I forget the details - to the extent to which I had worked them out).

** Document details **
physical file on a file system
associated metadata
'creator' assignable permissions
user assignable 'thumbnail'

#### VERSIONING

Each version of a file has an ID (the hash of its bytes). Each GENERIC-FILE has a NAME (strong name), which consists of a
CURRENT VERSION and BASED-ON version.

This way, you can always trace back and undo

#### SECTIONS

Each section of a file can optionally be ENCRYPTED. This way a location need not be trusted, or even private. What you use
to control access is management of KEYS (NOT WORKED OUT HOW TO HANDLE THIS).

But whoever can reach a location can keep a copy of what is there, so a leaked key cannot be taken back. Anything
sensitive (e.g. health records) should be encrypted, and also kept where few can reach it.

It would be NICE if there was a way for keys to expire (technically not fully possible, but maybe pragmatically possible - like
with DRM).

#### API-Server

We will construct an API which allows easy access to POSTING, and UPDATING FILE objects (essentially the album manager).
It will have ZERO data storage for system of record. But will store database INDEXES for likely/interesting keys.

In this way, it can always RECONSTRUCT and load balance requests.

The API-Server is what reads and writes locations.

#### AGENTS

You will install on your iphone or PC an agent, that watches directories, and PUSHES any file changes to the API-Server

In this way, the agents have a simple problem of finding data locally, and pushing/publishing it to the API-Server in the cloud.


## Operations/Use Case Scenarios

### Merging two Versioned-Document-Instance into a single Document

Imagine two different users enter Alabama.png and Alabama2.jpg into the system.
At some point, someone receives both through sharing. They notice they are the same and want
them treated as the same (they both show up in a gallery view next to one another and are indistinguishable).

How to handle this problem? One idea is DELETE one (but which?). And what about immutability didn't you understand?
Another approach is to create a MERGE record, saying this image SUBSUMES this other image. And indexes and futurue
queries can then tell that a merge has happened (and undo if they wish or accept if they wish). This can be done with 
BasedOn: having potentially MULTIPLE values (the versioning scheme).

### Splitting a Versioned-Document-Instance into a two (orphaning)

This can happen if Sterling has added tags to our mutual photo of Croatia, and insists  on dumb names. I dont
like his names. So I want to mark those as unintertesting for me, and going forward think of this as my own
image, not subject to future updates from Sterling.

Simply create a new ID, and create some kind of annotation in the document instance to make clear though it is
BASED on a common document, its not to be treated as such for updates/future merges of new information purposes. MAYBE
using a differnt name than BasedOn?


## Storage

How IPAM keeps and finds everything it stores (planned: none of this is written yet).

### Objects and IDs

- An object is some bytes that never change: a photo, a thumbnail, an encrypted section, one version of a document.
- Its ID is the hash of those bytes. So a copy from anywhere can be checked, a damaged one replaced from another, and two
  collections merged by taking every object from both.
- Links between objects hold IDs only, never URLs. An object cannot change without changing its ID, so a URL inside one
  would go stale for good.
- An encrypted object's ID is the hash of the encrypted bytes, so anyone can copy and check it without being able to read it.

### Locations

A location is a base URL where objects are kept: a folder on a disk (`file:`), a home server, a web site, an S3 bucket. It
holds plain files (the names here are a sketch, not settled):

~~~
objects/3f/3fa9c1...          an object, by its ID
index                         the IDs of the objects here, as a web server will not list its files
latest/<owner>-<machine>      signed by its owner: for each of their names, the ID of its latest version
locations                     other locations known here
~~~

As they are only files, anything that copies files can copy a location (Syncthing, rsync, a USB disk), and what is not
encrypted can be read without IPAM.

### Finding things

There are two ways to find pictures:
- **Everything at a location**: read its `index`.
- **From a starting point**, such as Sterling's albums: get the ID of its latest version, and follow the IDs in it, to
  documents, their sections, and earlier versions.

To get an object, IPAM tries the locations it knows, then the locations those list, and so on. If none has it, it is lost.
IPFS could search its whole network with no hint where to look; giving that up is acceptable because we make copies on
purpose (Copying, below).

A starting point is a name, not an ID, because following an ID leads only to that version and older ones. A hash cannot show
that a version is the latest, so the owner signs the list that says so. Each machine writes only its own list, so no two
overwrite each other. If two lists give versions of which neither is based on the other, both stand until someone merges
them ("Merging two Versioned-Document-Instance", above).

### Copying

**When someone shares an album with you, IPAM copies its objects to your own location, by default** (decided 2026-12-25).
That keeps the photos alive when someone's server goes away: everyone who shares an album is a backup of it. It also means:
- Sharing cannot be taken back. You can stop sharing new photos, not recall those already copied.
- Deleting has to be recorded, like a new version, or a deleted photo comes back from the next copy that still has it.
- It takes disk space, so there has to be a way to turn it off (e.g. for a very large album).

### How documents are stored

Each document-instance is stored as an object, so it has an ID. Each has a BASED_ON field, whose value is the ID of the
version (or versions) it came from.

Each SECTION MAYBE also is an object, with its own ID. The reason for this is to make ACTUAL document instances small, and
able to retain/re-use large sections/chunks just by pointer.

API-Server will maintain local cache/database of indexed info for documents (indexed metadata) for queries. It will
monitor/poll the locations it knows for changes, to keep its indexes up to date.

Most apps will NOT read locations directly, but use the API-Server to get or upload data/images/galleries/queries etc.
The API-Server does NO image storage EXCEPT in its role as a CACHE (and maybe configuration/control information).

Also - since sections can (and typically will be) encrypted, the API-Server can store in its cache database decrypted
copies of this section information (be it thumbnails, or indexed sets of tags, or whatever).

### Why not IPFS

IPAM was first designed on [IPFS](https://ipfs.tech/), and keeps its best idea, naming things by their hash. In December 2026
we dropped the rest:
- IPFS names files, but does not store them: someone still has to run a machine that keeps them. So it did not solve the
  hard part.
- Its future is doubtful. The team that maintained most of it lost its funding, and
  [stopped on September 30, 2026](https://cointelegraph.com/news/shipyard-winds-down-ipfs-protocol-labs-funding); a few people
  [maintain it now](https://blog.ipfs.tech/2026-11-inside-the-ipfs-stack/).
- Its network is public: whatever is put there, even encrypted, can be copied by anyone and kept forever.

Any means of copying objects can be added later without changing the rest. [iroh](https://iroh.computer/) (direct, encrypted
connections between devices) is worth another look once its file transfer is ready for production.
[Perkeep](https://github.com/perkeep/perkeep) and [Peergos](https://github.com/Peergos/Peergos) are built on similar ideas,
and worth studying before we write this.

## Open questions

- Who is IPAM for first: Sterling's own collection, both families, or strangers? And what will it do for them that Google
  Photos, Immich or digiKam does not? (Perhaps: tags and history that outlive any one app or company.)
- Keys: who holds them, how one is given to a person or a group, and what happens when one is lost or leaked.
- Signing: what identifies an owner, and how others learn to trust it.
- Can a location be shared with some people and not others, or is encryption the only control?
- The same photo encrypted by two people has two IDs. To see that it is the same one, does each document also keep the hash of
  the original file, in an encrypted section?
- The form of an ID: SHA-256, probably, with the algorithm named in the ID so that it can change.
- How to show an album to someone who does not have IPAM (a link they can open).
