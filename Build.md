Ive only tested the build on Debian, so I'm not sure if it will work on any other systems.

#### Install dependencies

`sudo apt install libsdl2-dev`

#### Build

```
git clone https://github.com/marsp0/software-renderer
cd software-renderer
mkdir out
make
./out/renderer
```