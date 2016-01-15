= Installation =

== OpenWrt Feed ==
# Change to your OpenWRT buildroot
# Run <tt>./scripts/feeds update</tt>
# Run <tt>./scripts/feeds install -a -p luci</tt>
# Type <tt>make menuconfig</tt>
# You will find all components in the "LuCI" menu

== OpenWrt Package Repository (OpenWrt Builds) ==
* Add the a line like this to your /etc/opkg.conf to enable the openwrt package repository:
 src/gz luci https://downloads.openwrt.org/$release/$version/$target/packages/luci

* Type <tt>opkg update</tt>
* For the ui: <tt>opkg install luci</tt>
* Any modules at your choice: <tt>opkg install luci-app-*</tt>
* For HTTPS support install the <tt>luci-ssl</tt> meta package

Since opkg-installed services are disabled by default,
you have to manually enable the web server to launch it on boot:

 root@OpenWrt:~# /etc/init.d/uhttpd enable
 root@OpenWrt:~# /etc/init.d/uhttpd start