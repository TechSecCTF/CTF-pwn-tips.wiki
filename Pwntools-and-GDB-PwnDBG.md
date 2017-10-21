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

* Set the log level with
```
contex.log_level = debug
```

* To easily calculate offsets of strings that you input, use pwntools De Bruijn or Metasploit patterns in the [cyclic module](http://docs.pwntools.com/en/stable/util/cyclic.html?highlight=cyclic). Input the string, then use the `cyclic_*_find` functions to find the offset.  

* In GDB, you can run a python script and send input to stdin with `r < <(./payload.py)`

