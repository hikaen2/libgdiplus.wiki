```
sudo apt-get build-dep libgdiplus

cd ~/src/libgdiplus
make distclean
./autogen.sh --prefix=/usr --with-pango
make -j$(nproc)

# install
sudo make install
sudo ldconfig
```
