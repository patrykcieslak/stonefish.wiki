### Mathematical types (physics)
Throughout the simulation library the same basic types are being used, defined in "_StonefishCommon.h_" file:

- `sf::Scalar` - a single floating-point value
- `sf::Vector3` - a 3D vector of floating-point values
- `sf::Quaternion` - a quaternion
- `sf::Matrix3` - a 3 by 3 matrix (used mostly as rotation matrix)
- `sf::Transform` - a linear transformation matrix (dimension 4 by 4)
- `sf::VectorX` - an X-dimensional vector of floating-point values
- `sf::MatrixX` - an X-dimensional square matrix

All of these types use double precision floating-point numbers as standard (`BT_USE_DOUBLE_PRECISION` flag is set).

Some utility definitions are provided to shorten the code:
- `sf::IQ()` - creates an identity quaternion
- `sf::I3()` - creates an identity matrix of size 3 by 3
- `sf::I4()` - creates an identity matrix of size 4 by 4 (identity transformation)
- `sf::V0()` - creates a zero length 3D vector
- `sf::VX()` - creates a 3D versor parallel to the X axis
- `sf::VY()` - creates a 3D versor parallel to the Y axis
- `sf::VZ()` - creates a 3D versor parallel to the Z axis.

### Useful structures (graphics)
There are a couple of useful structures connected with the rendering pipeline, defined in "_graphics/OpenGLDataStructs.h_" file. Contrary to the physical simulation types, these structures are using single precision floating-point numbers of `GLfloat` type. This property results from the construction of the GPU.

- `sf::RenderSettings` - holds all of the settings defining the resolution of the main simulation window and rendering quality
- `sf::HelperSettings` - holds flags that indicate if a particular debugging information is displayed in the main simulation window
- `sf::Color` - used to define reflectance of materials and colour of lights, by providing RGB values, HSV values or blackbody temperature