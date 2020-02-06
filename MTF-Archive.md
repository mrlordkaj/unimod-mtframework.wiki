MTF Archive (.arc) is common archive file format used in MTFramework applications. It packed files regarding relative directory structure, and mostly using deflate compression method.

# MTF Archive formats

## Header format

```
struct ArcHeader {
    char[4] fourCC; // always "ARC\0"
    uint16 version;
    uint16 numEntries;
} // total 8 bytes
```
The `numEntries` is total number of entries that the archive hold. See [ArcEntry](https://github.com/mrlordkaj/unimod-mtframework/wiki/MTF-Archive#entry-format) for the format of these entries.

## Entry format

```
struct ArcEntry {
	char[64] entryName; // terminated with \0
	uint32 extension; // hashcode
	uint32 sizePacked;
	uint24 sizeOrigin;
	uint8 flag;
	uint32 offset;
} // total 80 bytes
```

## Extension hashes

| Hash | Extension | Description |
| --- | --- | --- |
| 241f5deb | tex | texture |
| 7808ea10 | rtex | abstract texture |
| 58a15856 | mod | model |
| 2749c8a8 | mrl | material library |
| 10c460e6 | msg | message |