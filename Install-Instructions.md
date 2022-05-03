Untested, but it should be something along the lines of...

### Build this forked OpenOCD
```
sudo apt-get install libusb-1.0-0-dev
git clone git@github.com:paaull/openocd.git
cd openocd
./bootstrap
./configure --enable-stlink --disable-werror --disable-gccwarnings --disable-wextra
make -j4
# may need to remove "-Werror" from `openocd/Makefile` if it fails due to some warnings...
sudo make install
```

### OpenOCD Config
(using the nrf9160dk_nrf9160 board, just copy things across for other boards...)

Adjust `board.cmake`
```
vim ~/zephyrproject/zephyr/boards/arm/nrf9160dk_nrf9160/board.cmake
```
```
# SPDX-License-Identifier: Apache-2.0

if(CONFIG_BOARD_NRF9160DK_NRF9160_NS)
  set(TFM_PUBLIC_KEY_FORMAT "full")
endif()

if(CONFIG_TFM_FLASH_MERGED_BINARY)
  set_property(TARGET runners_yaml_props_target PROPERTY hex_file "${CMAKE_BINARY_DIR}/tfm_merged.hex")
endif()

include(${ZEPHYR_BASE}/boards/common/openocd.board.cmake)
include(${ZEPHYR_BASE}/boards/common/jlink.board.cmake)
```
Add OpenOCD config:
```
mkdir ~/zephyrproject/zephyr/boards/arm/nrf9160dk_nrf9160/support
vim ~/zephyrproject/zephyr/boards/arm/nrf9160dk_nrf9160/support/openocd.cfg
```
```
source [find interface/stlink.cfg]

transport select hla_swd

set WORKAREASIZE 0x2000

source [find target/nrf9160.cfg]

# reset_config srst_only

$_TARGETNAME configure -event gdb-attach {
        echo "Debugger attaching: halting execution"
        reset halt
        gdb_breakpoint_override hard
}

$_TARGETNAME configure -event gdb-detach {
        echo "Debugger detaching: resuming execution"
        resume
}
```

And some more OpenOCD config...
```
cp openocd/tcl/target/nrf9160.cfg ~/zephyr-sdk-*/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/target
```

### Build the app

(using the nrf9160dk_nrf9160 board)

```
cd ~/zephyrproject/zephyr/samples/hello_world
west build -b nrf9160dk_nrf9160
west flash --openocd /usr/local/bin/openocd
```