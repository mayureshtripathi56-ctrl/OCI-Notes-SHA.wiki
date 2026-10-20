# Management of Boot Volume

**Boot Volume in OCI**

A **boot volume** is the storage used by an Oracle Cloud Infrastructure (OCI) Compute instance to hold the operating system from which the instance starts. When an instance is created from a supported operating-system image, OCI normally creates and attaches a boot volume. It contains the operating-system installation and stores changes made to the disk during normal use.

The boot volume is separate from the Compute instance resource. It can be backed up or cloned, and it may be preserved when an instance is terminated, depending on the options selected. This makes it useful for recovering or maintaining an operating-system installation. A **boot volume** is mainly for the operating system; an additional **block volume** can be attached when separate storage for application data is needed.

**Linux File System**

Linux arranges files in folders, also called **directories**. All these folders are part of one structure that starts at **`/`**, the main or *root* directory. Each directory has a different purpose. For example, some hold commands, some store system settings, and others keep user files or temporary information. The terminal screenshot below shows the directories present on the Linux machine.

All **16 directories covered in this wiki** appear directly under the **root directory (`/`)** and are shown at the same level in the terminal listing. **There is no parent–child hierarchy among these 16 top-level directories themselves.** However, the Linux file system as a whole has a hierarchy because each directory can contain other directories and files. For example, **`/usr/bin`** is inside **`/usr`**, and **`/home/oracle`** is inside **`/home`**.

**Note:** The root directory **`/`** is different from **`/root`**, which is the administrator's home directory.

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-root-directory-overview.png" alt="Original Linux terminal listing of root filesystem" width="850"></p>

**Important:** The directory structure describes the *Linux operating system*, not sixteen separate OCI volumes. Some locations (for example, `/dev`, `/proc` and often `/run`) are backed by virtual or temporary filesystems rather than ordinary permanent files on the boot volume. Screenshots below were supplied from your Linux session. Their entries can differ across machines and Linux versions. The image markers are added to the original terminal captures; the file names and terminal output have not been recreated or replaced.


**01. `/bin` — Basic executable commands**

The **`/bin`** directory contains basic executable programs, meaning commands that Linux can run. These include `ls` to list files, `cp` to copy files, and `mv` to move or rename them. Such commands are used for everyday work in the terminal. The screenshot shows `bin -> usr/bin`: on this machine, `/bin` is a shortcut (symbolic link) to `/usr/bin`, so the commands are stored in that location. Other programs visible in the contents screenshot include `ping`, which helps test network connections.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-bin-location.png" alt="Live terminal listing showing location of /bin" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-bin-contents.png" alt="Original live Linux terminal screenshot of /bin contents, with markers" width="900"></p>


---


**02. `/sbin` — Administration commands**

The **`/sbin`** directory contains commands mainly used to manage and maintain the Linux system. Examples include `fdisk` for working with disk partitions and `reboot` for restarting the system, where those tools are installed. Tasks that change disks or important settings usually need administrator permission. The screenshot shows `sbin -> usr/sbin`, which means `/sbin` points to `/usr/sbin` on this machine. The listed tools also include `mtr` for checking network routes and `lockdev` for device locking.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-sbin-location.png" alt="Live terminal listing showing location of /sbin" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-sbin-contents.png" alt="Original live Linux terminal screenshot of /sbin contents, with markers" width="900"></p>


---


**03. `/boot` — System startup files**

The **`/boot`** directory contains important files needed when the computer or server starts. These files help Linux load its operating system and prepare it to work with the hardware. The screenshots show `vmlinuz` (the Linux kernel), `initramfs` (files used during early startup), and `grub2` (bootloader files). Older and newer kernel versions can appear together. **These files should not be deleted or changed without proper knowledge**, because the server may fail to start. Remember that `/boot` is a Linux directory; the **OCI boot volume** is the storage that holds the operating system.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-boot-location.png" alt="Live terminal listing showing location of /boot" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-boot-contents.png" alt="Original live Linux terminal screenshot of /boot contents, with markers" width="900"></p>


---


**04. `/dev` — Device files and interfaces**

The **`/dev`** directory contains special files that Linux uses to communicate with **physical or virtual devices**, such as hard disks, printers, CD/DVD drives and terminals. For example, programs can use device entries to access an attached storage disk. In the screenshot, entries such as `lp0` relate to printer interfaces, while `rtc0` relates to the system clock. These are not ordinary documents. Adding or resizing an OCI storage volume is done through OCI and Linux storage-management steps; simply creating a file under `/dev` does not attach or enlarge a disk.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-dev-location.png" alt="Live terminal listing showing location of /dev" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-dev-contents.png" alt="Original live Linux terminal screenshot of /dev contents, with markers" width="900"></p>


---


**05. `/etc` — System configuration**

The **`/etc`** directory contains important **configuration files** that tell Linux and installed applications how to operate. They cover settings for networking, users, services, security and other system features. For example, `hosts` helps match hostnames with IP addresses, `services` lists known service names and ports, and `logrotate.conf` controls log-file rotation. Linux also uses `/etc/passwd` for user-account details; it does **not** store users' passwords as readable text (password hashes are usually kept in `/etc/shadow`). Changes here can affect the whole server, so these files should be edited carefully.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-etc-location.png" alt="Live terminal listing showing location of /etc" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-etc-contents.png" alt="Original live Linux terminal screenshot of /etc contents, with markers" width="900"></p>


---


**06. `/home` — Regular users’ files**

The **`/home`** directory stores the personal files and folders of regular Linux users. Each user normally has a separate home directory, where they can keep documents, scripts, downloads and their own application settings. The screenshot shows folders for users such as `nik`, `sha`, `vivek`, `oracle` and `rahul`. For example, `/home/oracle` is the home folder of the `oracle` user. Access to these files depends on user permissions. This directory is different from `/root`, which is used as the administrator's home folder.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-home-location.png" alt="Live terminal listing showing location of /home" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-home-contents.png" alt="Original live Linux terminal screenshot of /home contents, with markers" width="900"></p>


---


**07. `/lib` — Shared libraries**

The **`/lib`** directory provides **libraries**—ready-made pieces of code that commands, applications and parts of Linux need in order to work. Rather than keeping the same code inside every program, Linux allows different programs to use these shared files. The screenshot shows `lib -> usr/lib`, meaning `/lib` points to `/usr/lib` on this system. Library files can have names ending in `.so`. **Do not delete library files casually**: a command or application may stop working if a required library is missing.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-lib-location.png" alt="Live terminal listing showing location of /lib" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-lib-contents.png" alt="Original live Linux terminal screenshot of /lib contents, with markers" width="900"></p>


---


**08. `/media` — Mounted removable or shared media**

The **`/media`** directory is commonly used to access **removable media**, such as USB drives or CD/DVD devices, once their filesystems have been mounted. Mounting means making a device's stored files available through a folder in Linux. Some shared folders may appear here as well. In the screenshot, `sf_oracle_software` is a shared-folder entry from a virtual machine rather than a regular USB device. The contents of `/media` change depending on which devices or shared folders are currently connected and mounted.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-media-location.png" alt="Live terminal listing showing location of /media" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-media-contents.png" alt="Original live Linux terminal screenshot of /media contents, with markers" width="900"></p>


---


**09. `/mnt` — Temporary mount point**

The **`/mnt`** directory is mainly used when an administrator wants to **mount a disk or filesystem temporarily and manually**. For example, an extra storage volume or a backup disk may be mounted under `/mnt` so its files can be checked, copied or restored. The directory acts as a place to access that storage; it does not itself connect a device or create a backup. The screenshot shows where `/mnt` is located. The files inside it depend on what, if anything, has been mounted there.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-mnt-location.png" alt="Live terminal listing showing location of /mnt" width="850"></p>

**Contents:** A separate listing of `/mnt` was not included in the uploaded screenshots. The location image above is genuine; no contents image has been fabricated. To capture the contents, run `ls -la /mnt` on the Linux machine (administrator permission may be required).


---


**10. `/root` — Root user’s home**

The **`/root`** directory is the **home folder of the root administrator account**. It may hold the administrator's personal settings, scripts and files used while carrying out maintenance work, such as installing software or updating system settings. Access is normally restricted to protect those files. The folder itself does not give a user administrator rights; those depend on the account and permissions being used. Also, `/root` is different from **`/`**, which is the starting point of the entire Linux filesystem.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-root-location.png" alt="Live terminal listing showing location of /root" width="850"></p>

**Contents:** A separate listing of `/root` was not included in the uploaded screenshots. The location image above is genuine; no contents image has been fabricated. To capture the contents, run `ls -la /root` on the Linux machine (administrator permission may be required).


---


**11. `/run` — Runtime information**

The **`/run`** directory keeps **temporary information about the system while it is running**. Programs and services can place process ID (PID) files, sockets, lock files and other status information here so they can communicate or check what is active. The screenshot shows service-related entries and a file such as `lvmetad.pid`. This information is generally created again after a restart. **`/run` is not the main folder for historical error logs**; those are commonly found under `/var/log`.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-run-location.png" alt="Live terminal listing showing location of /run" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-run-contents.png" alt="Original live Linux terminal screenshot of /run contents, with markers" width="900"></p>


---


**12. `/srv` — Service data**

The **`/srv`** directory is intended for **data provided by services running on the server**. For example, if a server hosts a website, its web pages or downloadable files may be kept under a folder such as `/srv/www`, depending on how the web server is configured. Other services may also use `/srv` to store files they make available to users. Not every server uses this directory, and a website's files may be stored elsewhere. The screenshot shows the location of `/srv`; its contents depend on the services set up on that machine.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-srv-location.png" alt="Live terminal listing showing location of /srv" width="850"></p>

**Contents:** A separate listing of `/srv` was not included in the uploaded screenshots. The location image above is genuine; no contents image has been fabricated. To capture the contents, run `ls -la /srv` on the Linux machine (administrator permission may be required).


---


**13. `/tmp` — Temporary files**

The **`/tmp`** directory is used for **temporary files and folders** created by users and programs. It is useful for short-term work, testing and files needed only while an activity is taking place. The screenshot includes temporary package-management files and `systemd-private` service folders. Linux may clear files from `/tmp` during a restart or through automatic cleanup, depending on the system's settings. **Do not assume every file is deleted on logout or reboot**, but do not use `/tmp` to store anything important permanently.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-tmp-location.png" alt="Live terminal listing showing location of /tmp" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-tmp-contents.png" alt="Original live Linux terminal screenshot of /tmp contents, with markers" width="900"></p>


---


**14. `/usr` — Installed software**

The **`/usr`** directory stores many of the **programs, commands, utilities and shared files installed on Linux**. It is used by both ordinary users and the system; it is **not** the place for each user's personal documents. In the screenshot, `/usr/bin` contains executable application commands, `/usr/sbin` contains system-management utilities, `/usr/lib` contains program libraries, and `/usr/share` stores files shared by applications. Some software here is essential to the system, even though the name `/usr` may suggest otherwise. Personal user files normally belong under `/home`.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-usr-location.png" alt="Live terminal listing showing location of /usr" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-usr-contents.png" alt="Original live Linux terminal screenshot of /usr contents, with markers" width="900"></p>


---


**15. `/var` — Changing system data**

The **`/var`** directory stores **data that changes while Linux is being used**. Common examples include logs in `/var/log` (errors, service messages and other recorded events), cached files in `/var/cache`, and waiting or queued items in `/var/spool`, such as print or mail jobs. The screenshot shows folders including `log`, `cache`, `spool` and `tmp`. Some temporary files kept under `/var/tmp` are intended to last longer than files in `/tmp`, including across restarts, although cleanup rules still apply. Logs record selected events, **not necessarily every command or activity** on the server.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-var-location.png" alt="Live terminal listing showing location of /var" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-var-contents.png" alt="Original live Linux terminal screenshot of /var contents, with markers" width="900"></p>


---


**16. `/proc` — Live process and kernel information**

The **`/proc`** directory shows **live information about Linux and its running processes**. It can help check the current CPU, memory (RAM) and process status. For example, `/proc/cpuinfo` gives CPU details, while `/proc/meminfo` reports memory information. The numbered folders visible in the screenshot represent running processes; they can change as programs start and stop. Unlike ordinary stored files, most entries here are created virtually by the Linux kernel and reflect the system's current state. They are not normal documents saved on the OCI boot volume.

**Location in Linux (`/`):**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-proc-location.png" alt="Live terminal listing showing location of /proc" width="850"></p>

**Contents shown in the supplied terminal capture:**

<p align="center"><img src="https://raw.githubusercontent.com/mayureshtripathi56-ctrl/OCI-Notes-SHA/main/images/boot-volume-proc-contents.png" alt="Original live Linux terminal screenshot of /proc contents, with markers" width="900"></p>


**Note:** `/srv` and `/usr` are the standard Linux directory names. In this environment `/bin`, `/sbin` and `/lib` are symbolic links to corresponding paths under `/usr`. The exact directory contents depend on the system's software, permissions and active services.
