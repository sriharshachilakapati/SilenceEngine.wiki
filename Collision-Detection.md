Collision Detection is the process of determining whether two objects collide in the game. Unlike most other concepts, Collision Detection is a very vast topic with great depth in the subject. To determine the collisions, SilenceEngine uses the SAT (Separating Axis Theorem) algorithm in both 2D and 3D.

##2D Geometries, a.k.a., Polygons

A `Polygon` is a 2D shape defined by using a set of 2D points known as vertices. SilenceEngine provides `Rectangle`, `Circle` and `Ellipse` as the default geometries because they are more common. If you want, you can create custom polygons by using the `Polygon` class directly. All these geometry classes reside in the `com.shc.silenceengine.math.geom2d` package.

```sh
-- com.shc.silenceengine.math.geom2d  # The 2D Geometry package
   |
   |-- Polygon.java    # The base class for 2D geometry
   |-- Rectangle.java  # A rectangle in 2D
   |-- Ellipse.java    # An ellipse in 2D
   \-- Circle.java     # A circle in 2D as well!
```

To generalize the collision detection in 2D, we consider the `Polygon` class for collisions. Do note that the polygon is treated as a convex polygon, due to the limitation of SAT. If you want concave polygons, you have to split the concave polygon into a set of convex polygons.

##3D Geometries, a.k.a., Polyhedrons

A `Polyhedron` is the  3D counterpart of the polygon, i.e., a polygon with 3D points known as vertices. Unlike polygons, polyhedrons in SilenceEngine are minimal Meshes, and the vertices are defined in the order that they create triangle strips. SilenceEngine provides the most common Polyhedrons `Cuboid` and `Sphere` for you. All these 3D geometry classes reside in the `com.shc.silenceengine.math.geom3d` package.

```sh
-- com.shc.silenceengine.math.geom3d  # The 3D Geometry package
   |
   |-- Polyhedron.java  # The base class for all 3D geometries
   |-- Cuboid.java      # A Cuboid that inherits Polyhedron
   \-- Sphere.java      # A Sphere that inherits Polyhedron
```

To generalize the collision detection in 3D, only Polyhedrons are considered. Just like in the case of 2D, the Polyhedrons are assumed to be a Convex Hull. If not, you have to create multiple polyhedrons such that the total collection becomes a full polyhedron.

##Collision Detection

The collision detection can be divided into two phases, the broad phase, and the narrow phase. The broad phase takes a large list of objects and computes the pairs of objects which are likely to be colliding, by eliminating a large amount of polygons or polyhedrons that are definitely not colliding.

![Collision Detection Graphic](https://github.com/sriharshachilakapati/SilenceEngine/blob/master/wiki-screenshots/collision-detection.png)

Then the pairs that are returned by the broad phase are passed to the narrow phase, where complete checks for intersection are performed as well as collision response is calculated. Let us first take a look at the narrow phase and then discuss the broad phase.

##Narrow Phase

As said above, the narrow phase tests the geometries completely for intersection. There exists a boolean method in both the `Polygon` and `Polyhedron` classes called as `intersects` that tells whether two polygons or polyhedrons intersect. Here is how it would look like.

```java
if (polygonA.intersects(polygonB))
{
    // Polygon A intersects Polygon B
}

if (polyhedronA.intersects(polyhedronB))
{
    // Polyhedron A intersects Polyhedron B
}
```

This test is also fast due to the early out nature of SAT implementation, and is also very very basic and limiting. Internally, these methods delegate to the test methods defineed in the `Collision2D` and `Collision3D` classes which are in the `com.shc.silenceengine.collision` package.

##Collision Response

All the above seems easy, but at the same time, it is also limiting, as it doesn't provide you with collision response. Using algorithms like SAT, we can find some additional information that gives you the collision response. In SilenceEngine, there are two response classes, although they are very much similar, for both 2D and 3D. Here is the explanation.

| Type                  | Name       | Description                                              |
|:----------------------|:-----------|:---------------------------------------------------------|
|`Polygon`/`Polyhedron` | `a`        | The first polygon/polyhedron in the test.                |
|`Polygon`/`Polyhedron` | `b`        | The second polygon/polyhedron in the test.               |
|`Float`                | `overlap`  | The distance that `a` has been penetrated into `b`.      |
|`Vector2`/`Vector3`    | `overlapN` | The unit vector of the axis in which overlap occurred.   |
|`Vector2`/`Vector3`    | `overlapV` | The MTV, or the minimum translation vector of `a`        |
|`Boolean`              | `aInB`     | True if geometry `a` is completely contained inside `b`. |
|`Boolean`              | `bInA`     | True if geometry `b` is completely contained inside `a`. |

The MTV, or the minimum translation vector, is the value that needs to be added to the position of A, to move it back so that they are not in collision anymore. This value is equal to `overlapN.scale(overlap)`. To get this information, you have to pass in a `Response` object to the testing methods of the `Collision2D` and/or `Collision3D` classes like in this example.

```java
Collision2D.Response response2D = new Collision2D.Response();

if (Collision2D.testPolygonCollision(polygonA, polygonB, response2D))
{
    // Collision has occurred, and the response is calculated.
    // Use the response2D object to act accordingly.
}

Collision3D.Response response3D = new Collision3D.Response();

if (Collision3D.testPolyhedronCollision(polyhedronA, polyhedronB, response3D))
{
    // Collision has occurred, and the response is calculated.
    // Use the response3D object to act accordingly.
}
```

That is all there is to the narrow phase. If you do not want the response to be calculated, simply use the intersects method, or pass `null` as the response object. It is now time to take a look at broad phase of the collision detection.

##Broad Phase

The Broad phase is an algorithm used to reduce the number of collision checks. In the world, there are a lot of broad phase implementations, both in 2D and 3D, so normally, it is not possible to fix to only one implementation. And hence, SilenceEngine provides implementations of the most widely used algorithms, namely `Grids`, `QuadTree`s, and `DynamicAABBTree`s. Since the aim of this tutorial is not to teach how they work, but rather to teach you how to use them, I have implemented `SceneCollider`s for each Broad phase implementation.

##Using the SceneColliders

A `SceneCollider` is an object that takes care of the collision detection between entities in a `Scene`. Any found collisions are then notified to the `collision` method of that entity. SilenceEngine provides you with the following SceneCollider implementations, one for 3D and others for 2D.

```sh
-- com.shc.silenceengine.collision.colliders
   |
   |-- GridSceneCollider.java       # Works by dividing the scene into a 2D grid
   |-- QuadTreeSceneCollider.java   # Works by dividing the scene into a quadrant system
   |-- DynamicSceneCollider2D.java  # Works by creating an AABB Tree for 2D Entities
   \-- DynamicSceneCollider3D.java  # Works by creating an AABB Tree for 3D Entities
```

Though every collider has it's advantages and disadvantages, my preference is DynamicSceneColliders, they are more faster than others and will work for any type of the game in general. But you do have your choice! After creating an instance, you have to register the collisions between entities like this.

```java
collider.register(Player.class, Enemy.class);
collider.register(Shot.class, Enemy.class);
collider.register(Player.class, Powerup.class);

// And so on...
```

The collider checks every entity of the registered types, and send the events to the first type in the registered order. For example, in the above code, the collider checks for collisions between all `Player` instances and `Enemy` instances in the scene, and the events are reported to the `Player` instances, not the `Enemy` instances. To check for the collisions, just call the `checkCollisions()` method on the collider after updating the scene.

This is all there is to the collision detection system in SilenceEngine. If you do find any issues or bugs, please report them to the GitHub issue tracker.