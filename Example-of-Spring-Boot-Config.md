### This is just a quick tip on how to configure Jes:

Suppose all of your beans are placed in:

```java
@Configuration
@EnableAutoConfiguration
public class Config {
```

First of all, we need to declare a `JEventStore` bean - its the central component of the framework:
```java
@Bean
public JEventStore eventStore(StoreProvider storeProvider) {
    return new JEventStore(storeProvider);
}
```

JEventStore accepts a StoreProvider as an underlying component that handles all specific communication:
```java
@Bean(destroyMethod = "close")
public StoreProvider storeProvider(DataSource dataSource, SerializationOption[] options) {
    // or byte[].class instead of String.class
    return new JdbcStoreProvider<>(dataSource, String.class, options);
}

// or

@Bean(destroyMethod = "close")
public StoreProvider storeProvider(EntityManagerFactory entityManagerFactory, SerializationOption[] options) {
    // or byte[].class instead of String.class
    return new JpaStoreProvider<>(entityManagerFactory, String.class, options);
}

// or

public StoreProvider storeProvider() {
    return new InMemoryStoreProvider();
}
```

SerializationOptions is an optional parameter, it allows, for example, use event types aliasing when written in the event store:
```java
// You can use any aliases for events. So you don't need to hardcode serialized class name of the event.
// Every client can create its model to deserialize events from the event store just using aliasing.
@Bean
public SerializationOption[] serializationOptions() {
    final TypeRegistry registry = new TypeRegistry();
    registry.addAlias(ItemCreated.class, ItemCreated.class.getSimpleName());
    registry.addAlias(ItemRemoved.class, "ItemRemoved");
    registry.addAlias(OrderPlaced.class, "Any other name I want");
    return new SerializationOption[]{registry};
}
```
If you plan to make some validation against aggregate state you need an `AggregateStore` component:
```java
@Bean
public AggregateStore aggregateStore(JEventStore eventStore) {
    return new AggregateStore(eventStore);
}

// or    

@Bean
public AggregateStore aggregateStore(JEventStore eventStore, SnapshotProvider snapshotProvider) {
    return new AggregateStore(eventStore, snapshotProvider);
}

// or

@Bean
public AggregateStore aggregateStore(JEventStore eventStore, SnapshotProvider snapshotProvider,
                                     SnapshotStrategy snapshotStrategy) {
    return new AggregateStore(eventStore, snapshotProvider, snapshotStrategy);
}
```
Additional `SnapshotProvider` and `SnapshotStrategy` components are responsible for 'how' to make snapshots and 'when' to make it:
```java 
@Bean
public SnapshotProvider snapshotProvider() {
    return new InMemorySnapshotProvider(CACHE_SIZE);
}

// or

@Bean
public SnapshotProvider snapshotProvider(DataSource dataSource) {
    return new JdbcSnapshotProvider<>(dataSource, String.class);
}

// or

@Bean
public SnapshotProvider snapshotProvider(RedissonClient client) {
    return new RedisSnapshotProvider(client);
}
```
and
```java
@Bean
public SnapshotStrategy snapshotStrategy() {
    return new SizeBasedSnapshotStrategy(SNAPSHOT_AFTER_SIZE);
}

// or

@Bean
public SnapshotStrategy snapshotStrategy() {
    return new TimeBasedSnapshotStrategy(Duration.ofMillis(SNAPHOT_AFTER_DURATION));
}

// of just

@Bean
public SnapshotStrategy snapshotStrategy() {
    return new AlwaysSnapshotStrategy();
}
```

