## Syntax

`OPEN <0-3>, READ|TRUNCATE|APPEND "<A-Z>"`

`READ #<0-3>, <variable> [, ...]`

`WRITE #<0-3>, <variable>|<number> [, ...]`

`<variable> = EOF(<0-3>)`

`CLOSE <0-3>`

## Description
The file system supports opening four files identified by the indices 0..3.

The files may be opened in read, truncate(write) or append mode.

Data can be written to, appended to, or read from the file.

The file length can be read.

## Examples
10 OPEN 0, TRUNCATE "A"

20 WRITE # 0, A

21 CLOSE 0

22 OPEN 0, READ "A"

30 READ # 0, B

40 L = EOF(0)

50 CLOSE 0




