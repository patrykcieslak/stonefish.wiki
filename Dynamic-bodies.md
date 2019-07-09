### Common properties
Dynamic bodies are bodies which are not fixed to the global frame (subclasses of `class SolidEntity`). These kind of bodies are affected by different forces, depending on the type of environment and the type of body physics simulation selected. Dynamic bodies can be created standalone or used as links of a robot. 

An important feature of the body creation process is that its mechanical properties are computed based on provided geometry: mass, moments of inertia, volume, location of the centre of gravity (CG) and location of the centre of buoyancy (CB). It is possible to override some of the properties by using following methods of the `class SolidEntity`:

- `void ScalePhysicalPropertiesToArbitraryMass(Scalar mass)` - changes mass and scales moments of inertia accordingly
- `void SetArbitraryPhysicalProperties(Scalar mass, const Vector3& inertia, const Transform& CG)` - changes mass, moments of inertia and CG location to arbitrary values

The following diagram presents the coordinate frames defined for each of the dynamic bodies. The location of the frames is not realistic but only for illustration purposes. The shape of each body is described by: a graphical mesh (black), a mesh used for physics computations (green) and an approximation of the body geometry (dashed blue). There are 3 frames associated with these meshes: _frame G_, _frame C_ and _frame H_ respectively. The origin of the body is defined by _frame O_, which is used as a handle, to position the body in the _world frame W_.

[[images/frames.svg]]

### Parametric solids
The simplest rigid bodies that can be created are parametric solids, which include: box, sphere, cylinder, torus and wing. The physical geometry of parametric solids is the same as the graphical mesh. Besides the wing body, the collisions of parametric solids are computed analytically, with simple formulas, which makes them very efficient to use. 

- `Sphere` - a ball or sphere with a given radius
- `Box` - a box described by 3 lengths along X,Y,Z axes
- `Cylinder` - a cylinder parametrised with radius and height, aligned with the Z axis
- `Torus` - a torus parametrised with its major and minor radius, aligned with the Y axis
- `Wing` - a solid based on an extruded NACA profile (4-digit system), aligned with Y axis 

### Models loaded from geometry files
Another way of creating a rigid body is by loading its geometry from a Wavefront OBJ file or an STL file (only text files supported), which is possible by using `class Polyhedron`. The user can provide different geometry for rendering and physics computation, to deliver pleausible visualisation and efficient simulation at the same time. It should be noticed that the collision geometry is always a convex hull around the physical geometry. Assuming that a physical material called "Steel" and a graphical look called "grey" where defined before, a rigid body based on a geometry file can be created writing:
```
sf::Polyhedron* poly = new sf::Polyhedron("Poly", "geometry_file_name.obj", sf::Scalar(1), sf::I4(), getMaterialManager()->getMaterial("Steel"), sf::BodyPhysicsType::SUBMERGED_BODY, grey, false);
```

### Compound bodies
Sometimes it is useful to define a rigid body as a combination of multiple rigid bodies, e.g., when creating a base of a mobile robot. It is also a way of creating a concave mesh which will respond to collisions correctly. In the _Stonefish_ library such body can be defined using `class Compound`. User can define a rigid body composed of external and internal parts, which influences the performed physics computations, e.g., drag forces are only computed for external parts. 

Example:
```
//Define components of the compound body
sf::Cylinder* cylinder1 = new sf::Cylinder("Cylinder1", 0.4, 0.5, sf::I4(), getMaterialManager()->getMaterial("Steel"), sf::BodyPhysicsType::SUBMERGED_BODY, grey);
sf::Cylinder* cylinder2 = new sf::Cylinder("Cylinder2", 0.3, 1.0, sf::I4(), getMaterialManager()->getMaterial("Steel"), sf::BodyPhysicsType::SUBMERGED_BODY, grey);
sf::Cylinder* cylinder3 = new sf::Cylinder("Cylinder3", 0.1, 0.3, sf::I4(), getMaterialManager()->getMaterial("Steel"), sf::BodyPhysicsType::SUBMERGED_BODY, grey);

//Build compound body
sf::Compound* comp = new sf::Compound("Compound", cylinder1, sf::I4(), sf::BodyPhysicsType::SUBMERGED_BODY);
comp->AddExternalPart(cylinder2, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.6,0.0)));
comp->AddInternalPart(cylinder3, sf::I4());
```