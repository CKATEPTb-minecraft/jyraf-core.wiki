The collider system might not be familiar to many of you, but it's quite powerful, and I'll explain it now. You may know what an AxisAlignedBoundingBox is; it's the only collider present in Minecraft. Thanks to it, we understand if an arrow, potion, snowball, or even a simple attack hits a player. However, sometimes this single collider isn't enough, especially if you want to do something interesting. We have a static utility called `Colliders` that allows you to create the most common colliders (`aabb`, `obb`, `sphere`, `ray`, `disc`), or any other using `combined` with properly chosen conditions. By creating such a collider, you can place it in any location, and it opens up the following possibilities: getting all entities and blocks that intersect with this collider, checking if one collider intersects with another, or if it intersects with a specific point. It's a pretty handy thing, and let's take a look at how to work with it through an example.
```java
        SphereBoundingBoxCollider sphere = Colliders.sphere(location, radius);
        AxisAlignedBoundingBoxCollider aabb = Colliders.aabb(player);
        if(sphere.intersects(aabb)) {
            player.sendMessage("Sphere intersects your collider. You saved all the entities inside the sphere.");
        } else {
            sphere.affectEntities(affectedEntities -> affectedEntities
                    .filter(entity -> entity instanceof LivingEntity)
                    .cast(LivingEntity.class)
                    .doFinally(ignore -> player.sendMessage("We didn't detect your presence inside the sphere; all entities in sphere have been destroyed."))
                    .subscribe(Entity::remove));
        }
```
I don't think I need to explain every line, because everything should be intuitively understandable here. You are familiar with `reactor-core`, right?

Colliders are thread-safe, however, it's important to remember that if you're going to call a non-thread-safe method, you'll need to synchronize the call with the server thread, for example, using `SyncScheduler`, which we'll discuss later.