## Syntax

`OPEN <0-3>, READ|TRUNCATE|APPEND "<A-Z>"`

`READ #<0-3>, <variable> [, ...]`

`WRITE #<0-3>, <variable>|<number> [, ...]`

`<variable> = EOF(<0-3>)`

`CLOSE <0-3>`

## Description
The file system supports opening four streams identified by the indices 0..3 as filenames from 'A' to 'Z'

The files may be opened in read, truncate(write) or append mode.

Data can be written to, appended to, or read from the file using the stream selector.

Note:

26 files are supported, named A-Z. You can open the same file on two different streams, one for writing, one for reading.

I am not sure how EOF works. It returns a value of 0 or 1, but does not seem to indicate that you have reached the end of data. (Opening a file in READ mode, EOF() always seems to return 0, while opening a file in TRUNCATE|APPEND mode EOF() returns 1?)

_Okay, the persistent data store/file system just landed. It provides the basics - file open, close, read, truncate, append, write, etc. Currently I'm supporting four simultaneously opened files from a choice of 26 named files (A to Z). Files are organized as up to 255 records, each record being up to 250 bytes long (so, more space than there's FLASH to support)._

## Examples
10 OPEN 0, TRUNCATE "A"

20 WRITE # 0, A

21 CLOSE 0

22 OPEN 1, READ "A"

30 READ # 1, B

40 L = EOF(1)

50 CLOSE 1




