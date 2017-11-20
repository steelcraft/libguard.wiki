Context: there is a `<directory>` containing files with several nesting levels. I want to get a list of duplicating files inside this directory.

* [[The search of duplicates by the file content (US1A)]]

1. I type `libguard -d <directory>`
    1. If the `<directory>` is my current directory I can omit its specification and type only `libguard -d`

2. The program outputs the duplicates list to the system standard output stream. The output format should be next:

`Duplicate files:`

`By MD5 signature:`

`0x00112233445566778899AABBCCDDEEFF:`
    `C:\Path1A\File1.xxx`
    `D:\Path2A\File2.xxx`
    `...`

0xFFEEDDCCBBAA99887766554433221100:
    ...

By file name:

FileName1.xxx:
    C:\Path1B\FileName1.xxx
    D:\Path2B\FileName1.xxx
    ...

FileName2.xxx:
    ...
`

**END OF STORY**