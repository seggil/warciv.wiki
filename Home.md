Welcome to the warciv wiki!

./autogen.sh
mkdir build
cd build
../configure --disable-debug
make 2>&1 | tee make-1.log
./civ
