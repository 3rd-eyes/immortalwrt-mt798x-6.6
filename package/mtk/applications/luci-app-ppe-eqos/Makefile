include $(TOPDIR)/rules.mk

LUCI_TITLE:=LuCI support for PPE Easy QoS
LUCI_DEPENDS:=+nftables +kmod-nft-bridge
LUCI_PKGARCH:=all

PKG_VERSION:=1
PKG_RELEASE:=16

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
