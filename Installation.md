### Requirements
Stonefish library requires a modern multi-core processor to run the physics calculations in realtime.

A modern graphics card with the support for **OpenGL 4.3 or higher** is required to run graphical mode simulations.

### Dependencies
The following dependencies have to be installed prior to building the library.

_Bullet Physics_ (version 2.89, from source)
  1. `git clone https://github.com/bulletphysics/bullet3.git -b 2.89`
  2. `cd bullet3`
  3. `mkdir build`
  4. `cd build`
  5. `cmake -DBUILD_PYBULLET=OFF -DBUILD_SHARED_LIBS=ON -DUSE_DOUBLE_PRECISION=ON -DCMAKE_BUILD_TYPE=Release ..`
  6. `make -jX` (where X equals number of threads)
  7. `sudo make install`

_OpenGL Mathematics_ (libglm-dev, version >= 0.9.9.0)

_SDL2_ (libsdl2-dev, may need the following fix!)
  1. Install SDL2 library from the official repository.
  2. `cd /usr/lib/x86_64-linux-gnu/cmake/SDL2/`
  3. `sudo vim sdl2-config.cmake`
  4. Remove space after "-lSDL2".
  5. Save file.

_Freetype_ (libfreetype6-dev)

### Building
The following steps are needed to build the library.

1. Clone _stonefish_ repository.
2. `cd stonefish`
3. `mkdir build`
4. `cd build`
5. `cmake ..`
6. `make -jX` (where X equals number of threads)
7. `sudo make install`

### Generating documentation
The following steps are needed to generate and open the documentation of the library.

1. Go to "stonefish" directory.
2. `doxygen doxygen`
3. Open "docs/html/index.html".