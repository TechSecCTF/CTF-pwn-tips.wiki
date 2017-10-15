# Miscellaneous pwntools things

To attach gdb,

```
gdb.attach(process, '''
set disassembly-flavor intel
set height 0
b *0x40104f
c
''')
```

Set the log level with
```
contex.log_level = debug
```
