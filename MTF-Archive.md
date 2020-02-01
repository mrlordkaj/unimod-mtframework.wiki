MTF Archive (.arc) is common archive file format used in MTFramework applications. It packed files regarding relative directory structure, and mostly using deflate compression method.

# MTF Archive formats

## Header
```
struct ArcHeader {
    char[4] fourCC; // always "ARC\0"
    uint16 version;
    uint16 numEntries;
} // total 8 bytes
```

## Entries
```
for (header.numEntries) {
    struct ArcEntry {
        char[64] entryName; // terminated with \0
        uint32 extension; // hashcode
        uint32 sizePacked;
        uint24 sizeOrigin;
        uint8 flag;
        uint32 offset;
    } // total 80 bytes
}
```