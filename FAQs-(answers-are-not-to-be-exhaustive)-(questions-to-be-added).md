> How to find the values for flags or which flags to use using rooted device or using other methods 

On a rooted Android device, you can find the values for flags or determine which flags to use by inspecting system configuration files, checking existing mount options, and examining how the system is set up. Here’s how you can do that:   
### 1. Check the Current Mount Options   
- To see how partitions are currently mounted, you can use the `mount` command in a terminal. This will show you the current mount points, filesystems, and options used.   
- Open a terminal on the device (or use `adb shell` if you’re connected via ADB) and type:   
```
mount | grep /data
```

- This will give you information about how the `/data` partition is mounted, including the current flags and options.   
   
### 2. Examine the fstab File   
- The `fstab` file on Android devices contains the configuration for mounting partitions. This file is usually located in `/system/etc/` or `/vendor/etc/`.   
- You can inspect this file to see the flags and options used for different partitions:   
```
cat /system/etc/fstab.*
```

- Look for entries related to `/data`, `/cache`, `/system`, etc., and note the flags used.   
   
### 3. Exploring /proc/mounts   
- The `/proc/mounts` file provides a real-time view of all mounted filesystems and the options used:   
```
cat /proc/mounts
```

- This will give you a detailed list of all mounted partitions, including mount points, filesystems, and the options used.   
   
### 4. Examine the Boot Image or Recovery   
- The `fstab` file may also exist in the boot image or recovery. You can extract the boot image, unpack it, and examine the `fstab` file contained within. This requires tools like `abootimg` or `Android Image Kitchen`.   
- Once unpacked, you can check the `fstab` file within the root directory of the boot image.   
   
### 5. Get Information from init.rc Scripts   
- Android uses `init.rc` scripts during boot to mount filesystems. These scripts may contain mount commands with specific flags.   
- You can examine these scripts by navigating to `/init.rc` or other init script files in `/init.\*.rc`.   

```
cat /init.rc | grep /data
```
   
### 6. Use lsblk and blkid Utilities   
- If available, these utilities can provide detailed information about block devices and their attributes. You can use them to identify partitions and their UUIDs, filesystems, etc.   
```
lsblk
blkid
```
   
### 7. Check Documentation or Kernel Source   
- If you have access to the appropriate kernel source code or device documentation, you can check the default values and supported options for mounting partitions on your specific device.   
   
### 8. Custom Recovery (like TWRP)   
- Custom recoveries often provide tools and interfaces to inspect or modify the `fstab` and other mount settings. If you have TWRP installed, you can use its terminal or file manager to browse and inspect these configurations.   
   
### Example Commands and Steps   
- Finding Mount Flags for **`/data`:**   
```
mount | grep /data
```

Output might look like:   
```
/dev/block/dm-0 on /data type ext4 (rw,seclabel,nosuid,nodev,noatime,discard,data=ordered)
```
- This output shows the device, mount point, filesystem type, and mount options (flags) like `rw` (read/write), `seclabel`, `nosuid`, etc.   
- Inspecting **`fstab`:**   
```
cat /system/etc/fstab.*
```

    - Look for entries related to `/data` or other partitions to see what options are used.   
   
### Summary   
By using these methods, you can determine the current flags used on your device and understand what each one does. This information can help you customize or troubleshoot the mounting behavior of different partitions on your Android device.   
> how to analyse recovery logs or kernel logs?, The stock system is rooted and boots but the recovery bootloops back to system.   

Since your stock system is rooted and boots, you have a good opportunity to analyze logs. Here's how you can analyze recovery and kernel logs:   
1. Recovery Logs:   
    a. After attempting to boot into TWRP, reboot to the system.   
    b. Use a root file explorer or ADB to navigate to /cache/recovery/ or /tmp/recovery.log   
    c. Copy the last\_log or recovery.log file to your computer.   
    d. Open and analyze this log for any error messages or warnings.   
2. Kernel Logs:   
    a. Install a terminal emulator app on your device (like Termux).   
    b. Run these commands as root:   
```
su
dmesg > /sdcard/dmesg.log
```

    c. Transfer the dmesg.log file to your computer.   
    d. Alternatively, use ADB:   
```
adb shell
su
dmesg > /sdcard/dmesg.log
exit
adb pull /sdcard/dmesg.log
```

3. Logcat:   
    If TWRP is configured to output logcat, you can capture it:   
    a. Connect your device via ADB before booting to TWRP.   
    b. Run:   
```
adb logcat -d > twrp_logcat.txt
```

4. Last Kernel Log:   
    After a reboot, you can check the last kernel log:   
```
adb shell
su
cat /proc/last_kmsg > /sdcard/last_kmsg.log
exit
adb pull /sdcard/last_kmsg.log
```

5. Analyzing the Logs:   
    a. Look for lines containing "error", "fail", "panic", or "unable to".   
    b. Check for any messages related to mounting partitions, especially /data.   
    c. Look for any SELinux or permission-related errors.   
    d. Check for any hardware initialization failures.   
6. Using grep:   
    You can use grep to filter logs for specific terms:   

```
grep -i error dmesg.log
grep -i fail recovery.log
```

7. Online Analysis:   
    If you're unsure about interpreting the logs, you can share relevant parts (avoiding personal info) on forums like XDA Developers for expert analysis.   
   
Remember to look for any patterns or recurring errors in these logs. Pay special attention to the last few lines before any reboot or crash occurs.