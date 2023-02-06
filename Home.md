Welcome to the linux-ucode wiki!

Cleanup List 

1. struct ucode_cpu_info needs to go. per-cpu is overkill given we don't support multi-stepping. This really ought to be system wide.
2. ucode_patch and microcode_cache should go. Only need one patch per system.
3. microcode loading for early/late/_bsp/_ap should all merge into one function. They all do the same, with small differences. 
4. min_rev ID to enable late-loading (posted v2, but stalled)
5. Place siblings in NMI while primary completes loading. (Done, not yet posted)


Rejected ideas:
1. Warn when early loading fails, since its silent and not easily  detectable. 
   - https://lore.kernel.org/lkml/Y8rGxrED55ssgxnl@a4bf019067fa.jf.intel.com/
   - Boris doesn't like those warnings. So dropping it.


   

