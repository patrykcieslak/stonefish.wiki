### Requirements
Stonefish library requires a modern multi-core processor to run the physics calculations in realtime.

A modern graphics card with the support for **OpenGL 3.3 or higher** is required to run graphical mode simulations.

### Dependencies
The following dependencies have to be installed prior to building the library.

_Bullet Physics_ (version 2.88, from source)
  1. `git clone https://github.com/bulletphysics/bullet3.git -b 2.88`
  2. `cd bullet3`
  3. `mkdir build`
  4. `cd build`
  5. `cmake -DBUILD_PYBULLET=OFF -DBUILD_SHARED_LIBS=ON -DUSE_DOUBLE_PRECISION=ON -DCMAKE_BUILD_TYPE=Release ..`
  6. `make -j4`
  7. `sudo make install`

_OpenGL Mathematics_ (libglm-dev, version >= 0.9.9.0)

_SDL2_ (libsdl2-dev, may need the following fix!)
  1. Install SDL2 library from the official repository.
  2. `cd /usr/lib/x86_64-linux-gnu/cmake/SDL2/`
  3. `sudo vim sdl2-config.cmake`
  4. Remove space after "-lSDL2".
  5. Save file.

_Eigen3_ (libeigen3-dev, version >= 3.3.0)

### Building
The following steps are needed to build the library.

1. Clone _stonefish_ repository.
2. `cd stonefish`
3. `mkdir build`
4. `cd build`
5. `cmake ..`
6. `make -j4`
7. `sudo make install`

### Generating documentation
The following steps are needed to generate and open the documentation of the library.

1. Go to "stonefish" directory.
2. `doxygen doxygen`
3. Open "docs/html/index.html".

### Project files
As stated above the library is prepared for building using the _cmake_ tool, however, the author also provides project files for commonly used IDE: Xcode (Mac) and CodeLite (Linux), located at the top level of the repository. These project files include configuration for building the test applications.