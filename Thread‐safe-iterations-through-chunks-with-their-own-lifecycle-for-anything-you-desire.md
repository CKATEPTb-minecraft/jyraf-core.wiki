Let's now look at one of the most interesting features in Jyraf, which allows us to do many things, such as thread-safe iteration over Entity, or placing PacketEntity, PacketBlock as done in Jyraf.

There is an interesting component called `WorldRepositoryService`, where we can register `WorldRepository` for various tasks, from lifecycle management to iterations. Let's start with an example of how to iterate over `Entity`.
```java
@Component
public class ExampleEntityIteration {
    private final WorldRepositoryService service;

    // Get our WorldRepositoryService from the container, alternatively we can do this by calling IoC.getBean(WorldRepositoryService.class)
    public ExampleEntityIteration(WorldRepositoryService service) {
        this.service = service;
    }

    // This method will toss all living entities in the world upwards
    public void tossLivingEntities(World world) {
        this.service.getRepository(Entity.class, world) // Get the WorldRepository for Entity in the World
                .flatMapMany(Repository::get) // Get all Entities from our WorldRepository
                .filter(entity -> entity instanceof LivingEntity)
                .doOnNext(entity -> entity.setVelocity(ImmutableVector.PLUS_J)) // Toss upwards 
                .subscribe(); // Start the publisher execution
    }

    // This method will toss all living entities within a radius upwards
    public void tossLivingEntities(World world, Location location, double radius) {
        this.service.getRepository(Entity.class, world) // Get the WorldRepository for Entity in the World
                .flatMapMany(repository -> repository.getNearbyChunks(location, radius, radius)) // Get the list of chunks within the range
                .flatMap(Repository::get) // Get all Entities from our chunks
                .filter(entity -> entity instanceof LivingEntity)
                .doOnNext(entity -> entity.setVelocity(ImmutableVector.PLUS_J)) // Toss upwards 
                .subscribe(); // Start the publisher execution
    }
}
```
Reading the comments, you should understand what each part of the code does. I'll add that `tossLivingEntities` with a radius is only provided as an example, and in reality, you could achieve the same functionality much more easily with `Collider#sphere`, as we discussed earlier.

To add your own `WorldRepository`, use `WorldRepositoryService#register`. If your `WorldRepository` implements `Listener`, all handlers will be registered. If your `WorldRepository` implements `Repository.Tickable`, then every game tick, WorldRepository#tick will be triggered.


For example, I'll provide an implementation of `PacketEntityRepository`, but please note that the information in the wiki may not be up-to-date due to the slow update of the wiki. I recommend checking the implementation in the project's code.
```java
public class PacketEntityRepository extends AbstractWorldRepository<UUID, PacketEntity> implements Repository.Tickable {
    public PacketEntityRepository(World world) {
        super(world);
    }

    @Override
    protected boolean isValid(PacketEntity entry) {
        return this.world.getUID().equals(entry.getLocation().getWorld().getUID());
    }

    @Override
    protected UUID getKey(PacketEntity entry) {
        return entry.getUuid();
    }

    @Override
    protected long getChunkKey(PacketEntity entry) {
        return Chunk.getChunkKey(entry.getLocation());
    }

    @Override
    protected ChunkRepository<PacketEntity> createChunkRepository(Long chunkKey) {
        return new PacketEntityChunkRepository(chunkKey);
    }

    @Override
    public void tick() {
        this.getChunks()
                .cast(PacketEntityChunkRepository.class)
                .filter(PacketEntityChunkRepository::shouldTick)
                .doOnNext(PacketEntityChunkRepository::tick)
                .flatMap(Repository::get)
                .filterWhen(entity -> this.getCachedChunkKey(entity.getUuid())
                        .map(chunkKey -> !chunkKey.equals(Chunk.getChunkKey(entity.getLocation()))))
                .flatMap(this::remove)
                .flatMap(this::add)
                .subscribe();
    }

    @Override
    public boolean shouldTick() {
        return true;
    }

    @Override
    public void shouldTick(boolean should) {
    }

    public static class PacketEntityChunkRepository extends AbstractChunkRepository<UUID, PacketEntity> implements Tickable {

        public PacketEntityChunkRepository(Long chunkKey) {
            super(chunkKey);
        }

        @Override
        protected UUID getKey(PacketEntity entry) {
            return entry.getUuid();
        }

        @Override
        protected boolean isValid(PacketEntity entry) {
            Location location = entry.getLocation();
            long chunkKey = Chunk.getChunkKey(location);
            return this.chunkKey.equals(chunkKey);
        }

        @Override
        public void tick() {
            this.get().subscribe(PacketEntity::tick);
        }

        @Override
        public Mono<PacketEntity> remove(PacketEntity entry) {
            return super.remove(entry);
        }

        @Override
        public boolean shouldTick() {
            return this.isLoaded();
        }

        @Override
        public void shouldTick(boolean should) {
            this.setLoaded(should);
        }
    }
}
```





