include $(TOPDIR)/rules.mk

PKG_NAME:=UnblockNeteaseMusic
PKG_VERSION:=0.30.0
PKG_RELEASE:=3

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/UnblockNeteaseMusic/server/tar.gz/v${PKG_VERSION}?
PKG_HASH:=1b31756e7d3a3315aea8d3c05f73de14322285fd1278837ac45ce776ada488c8

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/UnblockNeteaseMusic
  SECTION:=multimedia
  CATEGORY:=Multimedia
  TITLE:=Revive Netease Cloud Music (NodeJS)
  URL:=https://github.com/UnblockNeteaseMusic/server
  DEPENDS:=+node
  PKGARCH:=all
endef

define Package/$(PKG_NAME)/description
Revive Netease Cloud Music (NodeJS)
endef

# 上游 tar 包顶层目录是 server-$(PKG_VERSION)，用 --strip-components 去掉，
# 否则文件会落在 $(PKG_BUILD_DIR)/server-$(PKG_VERSION)/ 下，安装时拷不到。
define Build/Prepare
	mkdir -p $(PKG_BUILD_DIR)
	tar -xzf $(DL_DIR)/$(PKG_SOURCE) -C $(PKG_BUILD_DIR) --strip-components=1
	echo -e $(PKG_VERSION) > $(PKG_BUILD_DIR)/core_ver
endef

define Build/Configure
endef

define Build/Compile
endef

# 只装 webpack 预编译产物：src/ 依赖 pino 等 npm 包，设备上没有 node_modules，
# 直接跑根目录 app.js 会因找不到模块而启动失败。precompiled/app.js 只依赖 node 内置模块。
define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/share/$(PKG_NAME)
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/precompiled/app.js $(1)/usr/share/$(PKG_NAME)/app.js
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/ca.crt $(PKG_BUILD_DIR)/server.crt \
		$(PKG_BUILD_DIR)/server.key $(1)/usr/share/$(PKG_NAME)/
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/core_ver $(1)/usr/share/$(PKG_NAME)/core_ver
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
