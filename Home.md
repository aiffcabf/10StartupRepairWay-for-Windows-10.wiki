Welcome to the 10StartupRepairWay wiki!
This how to guide consists in the use of a combination of tools where Windows native recovery environment failed.


# Check your problem
This how to guide provides u a solution for boot issues where your C: partition (the part of your drive where Windows OS was installed) is ok and would work if could be loaded.
To check this u'll use a live operating system with GParted  e.g. Kali Linux

# Problem 1
Once you booted into Kali Linux, unmount all partitions external to the drive you booted Kali Linux from and run GParted. If you see your Windows OS partition in ntfs filesystem and are able to mount it ok. Even if u are not able to mount it but GParted says in Information that it's due to Windows is hibernated or similar is ok too. OK to next step. If u don't have yet download Windows ISO [https://www.microsoft.com/en-us/software-download/windows10ISO](https://www.microsoft.com/en-us/software-download/windows10ISO).

## Drive remap
Resize your ntfs Windows partition to free at least 10 GB and create a new ntfs partition. In my situation Win10 original is on sdb3 and this new partition is sdb4. At your own risk u could also delete sdb1 and sdb2 that in my situation are damaged ("ESP" and "Microsoft Reserved").

Now install a new Windows 10 to sdb4 and check if it can be booted after first configuration. My friend, u don't need Rufus, just extract the ISO to ur USB drive as it was a .zip or burn it to a DVD. Yeah DVD of 8GB do exist.

## sfdisk
Back to Kali Linux live and use this command tool to get UUID of sdb4 and overwrite that of sdb3.

`sfdisk --part-uuid /dev/sdb 4` //prints ur new UUID

`sfdisk --part-uuid /dev/sdb 3 <uuid>` //overwrites with ur new UUID (put in uuid) your old Windows that u want back

Then GParted to delete sdb4 (your foo Windows).

# Problem 2
Once you booted into Kali Linux u are still not able to mount the "c:" partition and maybe u can-t access any partition of the Windows drive.

## Overwritten GUID Partition Table but symmetric backup GPT (Secondary GPT) is OK
How do I backup /dev/sda GPT partition table to a file?

To save partition data to a backup file called /root/sda_partition_table_12_30_2015, run:
`sgdisk --backup={/path/to/file} {/dev/device/here}`

`sgdisk --backup=/root/sda_partition_table_12_30_2015 /dev/sda`

How do I restore GPT from a file?
To restore the backup use:
`sgdisk --load-backup={/path/to/file} {/dev/device/here}`

`sgdisk --load-backup=/media/usb/sda_partition_table_12_30_2015 /dev/sda`

# THE END
