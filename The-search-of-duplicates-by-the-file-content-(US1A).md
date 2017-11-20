The Program tries to find the duplicates of the files in the given directory and outputs the result to the standard output. The MD5 signature is used to check the file contents identity.

1. I type `libguard -ds <directory>`
    1. If the `<directory>` is my current directory I can omit its specification and type only `libguard -ds`

2. The program outputs the duplicates list to the system standard output stream. The output format should be the next:

```
Duplicate files:`

By MD5 signature:`

0x00112233445566778899AABBCCDDEEFF:`
    C:\Path1A\File1.xxx`
    D:\Path2A\File2.xxx`
    ...`

0xFFEEDDCCBBAA99887766554433221100:
    ...
```
**END OF STORY**