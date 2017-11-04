# Miscellaneous pwntools things

* To attach gdb,

```
gdb.attach(process, '''
set disassembly-flavor intel
set height 0
b *0x40104f
c
''')
```

* You'll want command line flags for remote and gdb usage.

```
if len(sys.argv) > 1 and sys.argv[1] == 'remote':
    p = remote("chall.pwnable.tw", 10000)
else:
    p = process("./start")
    if len(sys.argv) > 1 and sys.argv[1] == 'gdb':
        gdb.attach(p, """
              set disassembly-flavor intel
               b _start
               """)
```

* Set the log level with
```
contex.log_level = debug
```

* To easily calculate offsets of strings that you input, use pwntools De Bruijn or Metasploit patterns in the [cyclic module](http://docs.pwntools.com/en/stable/util/cyclic.html?highlight=cyclic). Input the string, then use the `cyclic_*_find` functions to find the offset.  

* In GDB, you can run a python script and send input to stdin with `r < <(./payload.py)`

