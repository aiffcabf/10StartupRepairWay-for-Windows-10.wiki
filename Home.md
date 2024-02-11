Welcome to the 10StartupRepairWay wiki!
This how to guide consists in the use of a combination of tools where Windows native recovery environment failed.

# Check your problem
This how to guide provides u a solution for boot issues where your C: partition (the part of your drive where Windows OS was installed) is ok and would work if could be loaded.
To check this u'll use a live operating system with GParted  e.g. Ubuntu

Once you booted into Ubuntu, unmount all partitions external to the drive you booted Ubuntu from and run GParted. If you see your Windows OS partition in ntfs filesystem and are able to mount it ok. Even if u are not able to mount it but GParted says in Information that it's due to Windows is hibernated or similar is ok too. OK to next step

# Drive remap
Resize your ntfs Windows partition to free at least 10 GB and create a new ntfs partition. In my case Win10 original is on sdb3 and this new partition is sdb4. At your own risk u could also delete sdb1 and sdb2 that in my case are damaged ("ESP" and "Microsoft Reserved").

Now install a new Windows 10 to sdb4 and check if it can be booted after first configuration.

# sfdisk
Back to Ubuntu live and use this command tool to get UUID of sdb4 and overwrite that of sdb3. The GParted to delete sdb4 (your foo Windows)

# THE END
