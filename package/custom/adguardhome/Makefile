#
# AdGuard Home — prebuilt static binary
#
# Why this is not the upstream source package any more:
#
#   Upstream builds AdGuardHome with the Go toolchain plus a separate
#   frontend tarball, which pins the firmware to whatever Go version the tree
#   ships. The tree here had Go 0.107.79-era, while the running routers were
#   already updated to v1.0.1 by the LuCI app's update_core.sh. That mismatch
#   is a live hazard: the opkg database said 0.107.79 while /usr/bin held
#   1.0.1, so any `opkg upgrade adguardhome` silently replaced a working
#   v1.0.1 (config schema 35) with 0.107.x, which cannot read the newer YAML.
#
#   AdGuardHome is a pure-Go, CGO-free static binary, and this firmware is
#   x86_64-only, so shipping the exact upstream release artifact is both
#   reproducible and version-exact. No Go toolchain, no npm, no frontend
#   download, no schema surprise.
#
#   The version below MUST match the binary the LuCI app installs, otherwise
#   the two disagree again the next time someone runs `opkg upgrade`.
#
# Config/init files are unchanged: the ruFeng LuCI app owns the service
# (/etc/init.d/AdGuardHome, /etc/AdGuardHome.yaml); this package only provides
# the binary plus the upstream sample config that the app never reads.

include $(TOPDIR)/rules.mk

PKG_NAME:=adguardhome
PKG_VERSION:=1.0.1
PKG_RELEASE:=1

PKG_SOURCE:=AdGuardHome_linux_amd64.tar.gz
PKG_SOURCE_URL:=https://github.com/AdguardTeam/AdGuardHome/releases/download/v$(PKG_VERSION)
PKG_HASH:=5e5fefff5b3126b38d5669d8a3b60b3f65d5ad94ba7464f84dd9737d8c3cc2f4

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)
PKGARCH:=x86_64

PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=LICENSE.txt
PKG_CPE_ID:=cpe:/a:adguard:adguardhome
PKG_MAINTAINER:=Dobroslaw Kijowski <dobo90@gmail.com>, George Sapkin <george@sapk.in>

include $(INCLUDE_DIR)/package.mk

define Package/adguardhome
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Network-wide ads and trackers blocking DNS server
	URL:=https://github.com/AdguardTeam/AdGuardHome
	DEPENDS:=+ca-bundle
	USERID:=adguardhome=853:adguardhome=853
endef

define Package/adguardhome/conffiles
/etc/config/adguardhome
endef

define Package/adguardhome/description
Free and open source, powerful network-wide ads and trackers blocking DNS server.
endef

define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	# The release tarball unpacks as ./AdGuardHome/{AdGuardHome,...}; the leading
	# "./" means --strip-components=1 leaves the directory in place, so extract
	# as-is and reference the binary by its full path.
	$(TAR) -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR)
endef

define Build/Compile
endef

define Package/adguardhome/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/AdGuardHome/AdGuardHome $(1)/usr/bin/AdGuardHome

	$(INSTALL_DIR) $(1)/etc/capabilities
	$(INSTALL_CONF) $(CURDIR)/files/adguardhome.json $(1)/etc/capabilities/adguardhome.json

	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) $(CURDIR)/files/adguardhome.config $(1)/etc/config/adguardhome

	$(INSTALL_DIR) $(1)/etc/sysctl.d
	$(INSTALL_CONF) $(CURDIR)/files/adguardhome.sysctl $(1)/etc/sysctl.d/50-adguardhome.conf
endef

$(eval $(call BuildPackage,adguardhome))
