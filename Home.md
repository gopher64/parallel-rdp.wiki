```
mkdir build
cd build
cmake .. -DGRANITE_RENDERER=OFF -DCMAKE_BUILD_TYPE=Release -G Ninja
ninja -j16
```