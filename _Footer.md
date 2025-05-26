Fsflags

1. noatime: Disables atime (last access time) updates on the filesystem.
2. nodiratime: Disables atime updates on directories.
3. noexec: Disables execution of files on the filesystem.
4. nosuid: Disables setuid and setgid bits on the filesystem.
5. nodev: Disables device files on the filesystem.
6. noexec: Disables execution of files on the filesystem.
7. sync: Enables synchronous I/O on the filesystem.
8. discard: Enables discard (TRIM) support on the filesystem.
9. noauto_da_alloc: Disables automatic data allocation on the filesystem.
10. noauto_da_alloc,commit=600: Disables automatic data allocation and sets the commit interval to 600 seconds.
11. ro: Mounts the filesystem as read-only.
12. rw: Mounts the filesystem as read-write (this is the default, so it's usually not necessary to specify it).

Additionally, some other fsflags values that are specific to certain filesystems are:
1. quota: Enables quota support on the filesystem (for ext2, ext3, and ext4 filesystems).
2. usrquota: Enables user quota support on the filesystem (for ext2, ext3, and ext4 filesystems).
3. grpquota: Enables group quota support on the filesystem (for ext2, ext3, and ext4 filesystems).
4. journal_async_commit: Enables asynchronous journal commit on the filesystem (for ext3 and ext4 filesystems).
Please note that not all fsflags values are applicable to all filesystems, and some may have different effects depending on the specific filesystem and kernel version.