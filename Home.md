Welcome to the Openwrt-x86_64_firmware wiki!
1. wget -q -O - https://github.com/upx/upx/releases/download/v3.96/upx-3.96-amd64_linux.tar.xz | tar -Jx --strip 1 -f - -C /workdir/openwrt/staging_dir/host/bin upx-3.96-amd64_linux/upx
2. cd ~/work/Openwrt-x86_64_firmware/Openwrt-x86_64_firmware/openwrt/package
3. git clone https://github.com/xiaorouji/openwrt-passwall
4. make menuconfig 
    - Target System (Marvell EBU Armada)
    - Subtarget (Marvell Armada 37x/38x/XP) 
    - Target Profile (Linksys WRT1900ACS (Shelby)