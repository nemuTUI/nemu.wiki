## Getting latest release

1. $ git clone https://github.com/nemuTUI/nemu.git
2. $ cd nemu
3. $ git checkout release

## Building
1. $ mkdir build
2. $ cd build
3. $ cmake ../ -D\<option\>\=\<ON\\OFF\>
4. $ cmake --build .

### Possible options
<details>
<summary>Turned ON by default</summary>
<lo>
<li><b>NM_WITH_OVF_SUPPORT</b> - enables import of OVA virtual machine images<\li>
<li><b>NM_WITH_VNC_CLIENT</b> - enables VNC protocol support<\li>
<li><b>NM_WITH_SPICE</b> - enables SPICE protocol support (works only if VNC protocol support is ON)<\li>
</lo>
</details>

<details>
<summary>Turned OFF by default</summary>
<lo>
<li><b>NM_WITH_NETWORK_MAP</b> - enables saving network map as svg (requires graphviz library, linux only)<\li>
<li><b>NM_WITH_DBUS</b> - enables notifications via dbus (requires dbus library)<\li>
<li><b>NM_WITH_REMOTE</b> - enables remote control via <a href="https://github.com/nemuTUI/nemu-droid">nemu-droid</a> (requires openssl library)<\li>
<li><b>NM_WITH_UNICODE_GLYPHS</b> - enables unicode glyphs<\li>
<li><b>NM_WITH_QEMU</b> - build with embedded QEMU (requires everything needed for QEMU build)<\li>
<li><b>NM_WITH_NCURSES</b> - build with statically linked and build from scratch ncurses<\li>
</lo>
</details>


<details>
<summary>Additional build options</summary>
<lo>
<li><b>CMAKE_BUILD_TYPE=Debug</b> - build with debug info<\li>
<li><b>CMAKE_INSTALL_PREFIX=/usr</b> - install to /usr instead of /usr/local<\li>
</lo>
</details>


## Building and installing RPM package
0. Build with -DCMAKE_INSTALL_PREFIX=/usr
1. $ make package
2. \# yum install \<path_to_created_rpm\>

## Installing via "make install" (DON'T USE PLEASE)
\# make install

## Uninstalling via "make install"
\# make uninstall


