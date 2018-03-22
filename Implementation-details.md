## Interfaces ##

### MapObjectInterface
```java
public interface MapObjectInterface {
    OSMType getOSMType();
    Path getPath();
}
```
### MapObjectBuilderInterface
```java
public interface MapObjectBuilderInterface {
    Map<OSMType, MapObject> getMapObjectsByType();
}
```

### OSMType
```java
public enum OSMType {
ROAD, HIGHWAY, WATER, TREE, GRASSLAND, SAND, BUILDING, UNKNOWN;
}
```
