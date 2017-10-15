To get the main arena offset in libc (disclaimer: Not too sure how reliable this is)
https://github.com/Escapingbug/get_main_arena

PwnGDB's angelheap is pretty nice for heap tracing/debugging. 
https://github.com/scwuaptx/Pwngdb

I also use voltron memory view to get a live view of the heap region, if I know where it's located. 

```
voltron view memory --address 0x804b410 -w 2
``` 