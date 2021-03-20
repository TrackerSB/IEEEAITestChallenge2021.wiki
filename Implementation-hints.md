# Pitfalls during implementation of test cases
## LGSVL
* The world is represented in as XZ plane
* Angles are given in degree
* Angles grow __clockwise__
* A vector with angle 0° points along the positive Z axis
* Pedestrians do __not__ strictly follow waypoints. Instead they follow the nearest positions as defined in the underlying navigation mesh.