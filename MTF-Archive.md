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

## Extension hashes

| Hash | Extension | Description |
| --- | --- | --- |
| 0x241f5deb | tex | texture |
| 0x7808ea10 | rtex | virtual texture |
| 0x58a15856 | mod | model |
| 0x2749c8a8 | mrl | material library |
| 0x10c460e6 | msg | message |