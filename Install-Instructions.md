Un-tested, but it should be something along the lines of:

```
sudo apt-get install libusb-1.0-0-dev
git clone git@github.com:paaull/openocd.git
cp openocd/tcl/target/nrf9160.cfg ~/zephyr-sdk-*/sysroots/x86_64-pokysdk-linux/usr/share/openocd/scripts/target
./bootstrap
./configure --enable-stlink --disable-werror --disable-gccwarnings --disable-wextra
# may need to remove "-Werror" from openocd/Makefile
make -j4
sudo make install
cd ~/zephyrproject/zephyr/samples/hello_world
west build -b nrf9160dk_nrf9160
west flash --openocd /usr/local/bin/openocd
```