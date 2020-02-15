A fast and simple collision detection system based on the [separating axis theorem (SAT)](https://en.wikipedia.org/wiki/Hyperplane_separation_theorem#Use_in_collision_detection) that depends on [Unity's SIMD-optimized mathematics library](https://github.com/Unity-Technologies/Unity.Mathematics). It features a static class that resolves:

+ [Raycasting against lines and colliders](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Collide/Raycast.cs)
+ [Collider intersects another collider](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Collide/Intersects.cs)
+ [Collider or point contained by another collider](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Collide/ContainedBy.cs)
+ [Depenetration of two intersecting colliders](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Collide/Depenetrate.cs)

for the following:

+ [AABB](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Colliders/AABB.cs)
+ [Circles](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Colliders/CircleCollider.cs)
+ [Polygons](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Colliders/PolygonCollider.cs)
+ [Rectangles](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Colliders/RectangleCollider.cs)

It also features a [collision system](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/CollisionSystem.cs) that groups colliders by a given type and uses a simple space partitioning [broad phase](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Broadphase.cs) and an AABB [narrow phase](https://github.com/Slaktus/Tetra/blob/master/Tetra/Collision2D/Narrowphase.cs) to efficiently prune the number of tests necessary to determine intersection, depenetration and containment between sets of groups.

All collider instances are zero-allocation after construction; simplicity and zero-allocation have been prioritized over raw speed. Rotations are given in radians, and are destructive: Rotating a shape changes the list of points that constitutes the collision geometry, and so a second rotation of a shape rotates the already rotated shape, not the initial shape.

##### Colliders
Quick overview of the features of the different colliders:

#### Base classes
| AbstractCollider | ShapeCollider |
|:---:|:---:|
| Abstract base of all colliders | Abstract base of RectangleCollider and PolygonCollider |

#### Derived classes
| Feature | RectangleCollider | PolygonCollider | CircleCollider |
|---|:---:|:---:|:---:|
| AABB | Yes | Yes | Yes |
| Scaling | Yes | No | Yes |
| Rotation | Yes | Yes | No |
| Set points | Yes | Yes | No |
| Debug visualization | Yes | Yes | Yes |
| Type of centre | Centre | Centroid | Centre |

_Note:_ Unrotated rectangles features an AABB-like collision test faster than polygon tests. Rotated rectangles are treated like polygons.

#### Collide
`Collide` features very simple generic interfaces for all its features that resolves types using pattern matching. Collision is resolved directly without any broad or narrow phase candidate elimination, since it is assumed that you will be using the collision system if you want those features.

_Usage:_
```C#
PolygonCollider polygon = new PolygonCollider(new List<float2>() { new float2(-2, -1), new float2(2, -2), new float2(2, 3), new float2(0, 2), new float2(-2, 2) });
RectangleCollider rectangle = new RectangleCollider(3, 5);
CircleCollider circle = new CircleCollider(4);

polygon.SetPosition(new float2(1,3));
rectangle.SetPosition(new float2(1,2));
circle.SetPosition(new float2(3,1));

rectangle.SetRotation(math.radians(45));
polygon.SetRotation(math.radians(-22.5f));

//Each collider has an AABB for quick candidate elimination
bool aabbTest = Collide.Intersects(circle.aabb, polygon.aabb);

//The order of arguments does not matter in intersection tests
bool rectangleCircleIntersection = Collide.Intersects(rectangle, circle);
bool circleRectangleIntersection = Collide.Intersects(circle, rectangle);

bool polygonRectangleIntersection = Collide.Intersects(polygon, rectangle);
bool rectanglePolygonIntersection = Collide.Intersects(rectangle, polygon);

bool circlePolygonIntersection = Collide.Intersects(circle, polygon);
bool polygonCircleIntersection = Collide.Intersects(polygon, circle);

//Depenetration checks provides a valid depenetration vector for the first argument from the second argument
float2 polygonDepenetration = Collide.Depenetrate(polygon, rectangle);
float2 rectangleDepenetration = Collide.Depenetrate(rectangle, circle);
float2 circleDepenetration = Collide.Depenetrate(circle, polygon);

//Containment checks checks if the first argument is contained by the second
bool polygonContainedByCircle = Collide.ContainedBy(polygon, circle);
bool rectangleContainedByPolygon = Collide.ContainedBy(rectangle, polygon);
bool circleContainedByRectangle = Collide.ContainedBy(circle, rectangle);

//Raycasts are available for all shapes but do not yet report point of intersection
bool raycastIntersectsPolygon = Collide.Raycast(float2.zero, new float2(10, 7), polygon);
bool raycastIntersectsRectangle = Collide.Raycast(new float2(-5, 1), new float2(7, 1), rectangle);
bool raycastIntersectsCircle = Collide.Raycast(new float2(-1, 8), new float2(5, 3), circle);
bool raycastIntersectsLine = Collide.Raycast(new float2(-1,1), new float(3,2), new float2(5,2), new float2(6,0));
```
#### Collision system
The collision system is simple, and allows groups of colliders to be tested against each other. It features simple broad and narrow phases, and features a lookup system that mirrors the working of the `Collide` class explained above. The collision system loosely associates colliders with types. The collision system is entirely free-standing, but is used by the session management system. The goal is to offer maximum flexibility and ease of use, at the price of speed and implementation simplicity.

_Usage:_
```C#
CollisionSystem collisionSystem = new CollisionSystem(gridSize: 10, int groupCount = 5);

collisionSystem.AddCollisionGroup<Trigger>();
collisionSystem.AddCollisionGroup<Avatar>();
collisionSystem.AddCollisionGroup<Bullet>();
collisionSystem.AddCollisionGroup<Enemy>();
collisionSystem.AddCollisionGroup<World>();

collisionSystem.AddGroupToCheck<Avatar, Enemy>(containedBy: false, intersect: true, depenetrate: false);
collisionSystem.AddGroupToCheck<Bullet, Enemy>(containedBy: false, intersect: true, depenetrate: true);
collisionSystem.AddGroupToCheck<Avatar, World>(containedBy: false, intersect: true, depenetrate: true);
collisionSystem.AddGroupToCheck<Bullet, World>(containedBy: false, intersect: true, depenetrate: true);
collisionSystem.AddGroupToCheck<Enemy, World>(containedBy: false, intersect: true, depenetrate: true);
collisionSystem.AddGroupToCheck<Avatar, Trigger>(containedBy: true, intersect: true, depenetrate: false);

collisionSystem.AddCollider<Trigger>(goal.collider);
collisionSystem.AddCollider<Avatar>(avatar.collider);
collisionSystem.AddCollider<Bullet>(bullet.collider);
collisionSystem.AddCollider<Enemy>(enemy.collider);

for (int i = 0; world.colliders.Count > i; i++)
    collision.AddCollider<World>(world.colliders[i]);

collisionSystem.Update();

float2 avatarDepenetrateFromWorld = float2.zero;

for (int i = 0; world.colliders.Count > i; i++)
    avatarDepenetrateFromWorld += collisionSystem.Depenetrate(avatar.collider, world.colliders[i]);
    
bool avatarIntersectsEnemy = collisionSystem.Intersects(avatar, enemy);
bool bulletIntersectsEnemy = collisionSystem.Intersects(bullet, enemy);
bool avatarContainedByGoal = collisionSystem.ContainedBy(avatar, goal);
```

[Back to table of contents](https://github.com/Slaktus/Tetra/wiki)