This iocage fork resulted from some difficulties I encountered configuring Poudriere to run under iocage on FreeNAS 11. 

I had Poudriere about 80% working.  It was starting up all the necessary sub-jails and finding work to do, but there was something wrong with my delegated network configuration, and it was failing to fetch build resources. 

At this point in my effort, `iocage stop` became unreliable.  In particular, `iocage stop` was producing a Python stack trace when failing to unmount a ZFS dataset that was _already_ unmounted, and then not completing the rest of the work to stop the jail.  

I made a local hack to iocage such that it treated failure to unmount an already unmounted ZFS dataset as a soft error, instead of a hard error.  But then it was failing to unmount ZFS datasets internal to the jail that I _could_ unmount by other unmount commands issued at other levels of the system.  

So far I've been unable to figure out why the `jail unmount` is failing while `zfs unmount` at the FreeNAS level continues to work.  

At this point I determined that hardening `iocage stop` was more than a quick hack, and this fork resulted, which I expect to work on, unless my Poudriere errors magically clear up by another line of attack. 

* [[a note on the iocage error handling model]]
