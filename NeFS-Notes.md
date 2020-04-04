# Non-compressed files
There are a handful of files that are not compressed in the archive. A file is known to be non-comrpessed when the index into part 4 is -1 (0xFFFFFFFF). For car archives this is usually the *.ctf file.

```
Example: fr2.nefs (not encrypted)

Header Part 1
-----------------------------------------------------------
Data Offset         Metadata index      Index to Part 4     Id
0x1970A71           0x18                0xFFFFFFFF          0xB    (fr2.ctf)
0x1970D51           0x19                0x2EE               0xC

Header Part 2
-----------------------------------------------------------
Directory Id        First child Id      Part 3 offset       Extracted size      Id
0x2                 0xB                 0xBD                0x2D8               0xB
```

There is a strange quirk with these files. The extracted file size is shown to be 8 bytes too short. The exception to this is for the encrypted archives - the extracted file size is correct.

```
Example: c4r.nefs (encrypted)

Header Part 1
-----------------------------------------------------------
Data Offset         Metadata index      Index to Part 4     Id
0x17F8AB0           0x11                0xFFFFFFFF          0xB    (c4r.ctf)
0x17F8D90           0x12                0x31A               0xC

Header Part 2
-----------------------------------------------------------
Directory Id        First child Id      Part 3 offset       Extracted size      Id
0x2                 0xB                 0x96                0x2E0               0xB
```

There is another twist. Car archives have a file at the end of the archive that is 1 byte long. The offset to part 4 is -1, so it is considered not compressed. However, the extracted size is correct.

```
Example: fr2.nefs -- file name is "fr2"

Header Part 1
-----------------------------------------------------------
Directory Id        First child Id      Part 3 offset       Extracted size      Id
0x99C3388           0x79                0xFFFFFFFF          0x79
```