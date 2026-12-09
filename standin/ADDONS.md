# Updates, add-on content and containers (nx2 fork): what works, and the plan

## Updates

An update's RomFS is the whole RomFS of the game at that version, rebuilt from the base and the update's patch (an update's NCA
holds only the differences, BKTR, against the base). The latest update carries every earlier one, so one is enough.

- **Works now**: the updated RomFS as one image, either built into `romfs.bin` (nx2-layered `make --update`), or kept apart as
  the layer (`romfs.layer.bin`, or `layer = <path>` in `nx2.ini`) over the base `romfs.bin`. The ExeFS comes from the update.
- **Straight from an update NSP**: not possible in LayeredFS. The patch only reads against the base, and the console's FS
  applies it only for an installed title (by program id), not for files on the SD card. LayeredFS's resident serves raw bytes
  of SD files and can't apply BKTR.

## Add-on content (DLC)

A Switch game asks for its add-on content through `aoc:u` (how many, which indexes) and reads each one's RomFS with `fsp-srv`
`OpenDataStorageByDataId` (its id is the base's + 0x1000 + index). A game run in another title's place gets that title's
installed add-on content, or none.

Implemented in the stand-in module (`source/standin.c`, "the game's add-on content"), which already sees every request the
game's SDK sends. **Written against the SDK's requests as documented, and not yet tried on a console.**

1. The tool that installs the module writes the list into it, as it does the saves' folder: after the mark
   `NX2STANDIN-AOC1`, 0x200 bytes of an SD folder, the id of index 0 (the game's own id + 0x1000, 8 bytes), a count (4 bytes),
   4 bytes kept, then up to 2000 indexes of 16 bits, in rising order. Each add-on content is one file in that folder, its
   extracted RomFS image, named by its id: `<16 hex digits>.bin`. (Not `nx2.ini`: the module is told in its own file.)
2. `aoc:u`: when a list was written (its base id isn't 0), the session SM gives the game for `aoc:u` is replaced by one of
   the module's (SM's own is closed; a refusal is stood in for as well). Count, list, base id and prepare are answered from
   the list; its "list changed" and purchase events never signal. A list with no index tells the game it has none, in place
   of the add-on content of the title it runs as.
3. `OpenDataStorageByDataId` (fsp-srv 202) for an id of the list is answered with a storage of the module's own (a handle
   with the module's bit, or an object number of its own in a domain), whose `Read` is a read of that file on the SD card
   into the game's own buffer, and whose `GetSize` is the file's size. The card is opened through HEN's full-access session,
   as in `SAVES.md`, on a session apart from the saves' that is made a domain, so that an open image is no session of
   fsp-srv's. Any other id goes to fsp-srv as before.

Every DLC is one file, so one of 4 GB or more needs an exFAT card. The module is 64-bit code: a 32-bit game gets none of this.
When the SDK's calls couldn't be patched, nothing is answered by the module and `aoc:u` stays the console's.

On **Switch 2**, a native game's add-on content comes in the same NUP as the game (package kind 2). The same answers apply:
the tool lists each package's RomFS image in `[aoc]`. A Switch 2 game reads add-on content through the same two services.

What has to be checked on a console (the SD card through HEN is proven by the saves):

- the `aoc:u` commands of the SDKs at hand (0 to 13, 50, 100, 101, 110 are answered; a list is taken as a type-6 buffer);
- that a game reads its add-on content through `OpenDataStorageByDataId` and nothing else, and `IStorage`'s `Read` brings its
  buffer as a receive buffer;
- whether the SDK's fsp-srv session is a domain (both are answered).

## Containers (NSP, XCI, NUP) without extracting

- **NUP**: its RomFS is loose files, each compressed with zstd. They aren't raw ranges, and LayeredFS's resident can't
  decompress.
- **NSP, XCI**: NCAs encrypted with AES-CTR. They aren't raw ranges either.
- **The way that may work**: the console's FS decrypts. On system 23+, `OpenDataStorageByPath` opens a content's RomFS by its
  path. nx2-recomp's `layered/container_probe.c` checks whether it takes an NCA inside an NSP or XCI on the SD card, and
  whether a ticket is needed.
  - **If it does**: the RomFS is a storage, not an SD file, and the resident would have to read from it. That is a change in
    the resident.
  - **For add-on content**: the module could hand that storage to the game as it is (step 3 above), with no change in the
    resident.
