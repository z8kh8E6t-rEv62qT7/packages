# SPDX-License-Identifier: GPL-2.0-only

include $(TOPDIR)/rules.mk

PKG_NAME:=gnu-linux-utils-full
PKG_RELEASE:=1
PKG_LICENSE:=GPL-2.0-only

include $(INCLUDE_DIR)/package.mk

# Keep this list synchronized with COREUTILS_APPLETS in
# feeds/packages/utils/coreutils/Makefile.
GNU_LINUX_UTILS_COREUTILS := \
	base32 base64 basename basenc b2sum cat chgrp chmod chown chroot \
	cksum comm cp csplit cut date dd df dir dircolors dirname du echo env \
	expand expr factor false fmt fold groups head hostid id install join \
	kill link ln logname ls md5sum mkdir mkfifo mknod mktemp mv nice nl \
	nohup nproc numfmt od paste pathchk pinky pr printenv printf ptx pwd \
	readlink realpath rm rmdir seq sha1sum sha224sum sha256sum \
	sha384sum sha512sum shred shuf sleep sort split stat stdbuf stty sum \
	sync tac tail tee test timeout touch tr true truncate tsort tty uname \
	unexpand uniq unlink uptime users vdir wc who whoami yes

# Keep this list synchronized with PROCPS_APPLETS in
# feeds/packages/utils/procps-ng/Makefile.
GNU_LINUX_UTILS_PROCPS := \
	free kill pgrep pkill pmap ps pwdx skill slabtop snice sysctl tload \
	top uptime vmstat w watch

# Keep this list synchronized with the BuildPackage calls in
# package/utils/util-linux/Makefile.
GNU_LINUX_UTILS_UTIL_LINUX := \
	libuuid libblkid libfdisk libmount libsmartcols \
	agetty blkdiscard blkid blockdev cal cfdisk colrm dmesg eject fdisk \
	findfs flock fstrim getopt hwclock ipcs last logger look losetup lsblk \
	lscpu lslocks lsns more mcookie mount-utils namei nsenter prlimit \
	rename rev partx-utils script-utils setterm sfdisk swap-utils taskset \
	unshare uuidd uuidgen wall wdctl whereis wipefs

define Package/gnu-linux-utils-full
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=Complete GNU/Linux command-line utility suite
  PKGARCH:=all
  DEPENDS:= \
	+coreutils \
	$(foreach applet,$(GNU_LINUX_UTILS_COREUTILS),+coreutils-$(applet)) \
	+findutils \
	+grep \
	+sed \
	+gawk \
	+diffutils \
	+tar \
	+gzip \
	+procps-ng \
	$(foreach applet,$(GNU_LINUX_UTILS_PROCPS),+procps-ng-$(applet)) \
	$(foreach package,$(GNU_LINUX_UTILS_UTIL_LINUX),+$(package)) \
	+bash \
	+shadow
endef

define Package/gnu-linux-utils-full/description
 Installs the complete coreutils, findutils, procps-ng, util-linux, and shadow
 utility families together with GNU grep, sed, awk, diffutils, tar, gzip, and
 Bash. BusyBox remains installed and retains all configured applets as fallback
 implementations.
endef

define Build/Compile
endef

define Package/gnu-linux-utils-full/install
	true
endef

$(eval $(call BuildPackage,gnu-linux-utils-full))
