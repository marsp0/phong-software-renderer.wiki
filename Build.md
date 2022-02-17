I've only tried building it on Debian so I'm pretty sure some changes will be needed to build it on Windows/macOS/other.

## Debian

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