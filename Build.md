I've only tried building it on Debian so I'm pretty sure some changes will be needed to build it on Windows/macOS/other.

## Debian

### 1. Install dependencies

`sudo apt install libsdl2-dev`

### 2. Compile and run

Pass the `shader` and `reflection` parameters to the `make` command to indicate the desired options.

Shader options
- gouraud
- phong
- pbr

Reflection options
- phong - applicable to Phong and Gouraud shaders
- blinn - applicable to Phong and Gouraud shaders

```
git clone https://github.com/marsp0/software-renderer
cd software-renderer
mkdir out
make shader=gouraud reflection=phong
./out/renderer
```