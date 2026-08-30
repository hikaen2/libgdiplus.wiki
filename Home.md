```
sudo apt install libpango1.0-dev

cd ~/src/libgdiplus
make distclean
./autogen.sh --prefix=/usr --with-pango
make -j$(nproc)

# install
sudo make install
sudo ldconfig
```
