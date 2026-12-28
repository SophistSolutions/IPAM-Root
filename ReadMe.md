# About this project

IPAM - Interplanetary Album Manager - is a set of tools to organize photo albums (and other documents), and to share them
from places their owners choose: a disk, a home server, a web site.

The original motivation behind IPAM was to allow seemless sharing and organizing of photo albums,
but without giving up ownership/control to a third party (like Facebook or Google).

## Design Overview
[Design Overview](Documentation/ReadMe.md).

## Building

~~~
ThirdPartyComponents/Stroika/StroikaRoot/Build/Scripts/MakeBuildRoot
make all
~~~

The first makes the build root - where the build goes: `IntermediateFiles/` and `Builds/` - once in a fresh clone.

or for a quicker build

~~~
make CONFIGURATION=Debug all -j10
~~~

## Testing

~~~
make run-tests
~~~
