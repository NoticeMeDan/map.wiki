## Interfaces ##

### MapObjectInterface
```java
public interface MapObjectInterface {
    OSMType getOSMType();
    List<Point2D> getPoints();
}
```
### MapObjectBuilderInterface
```java
public interface MapObjectBuilderInterface {
    Map<OSMType, List<MapObject>> getMapObjectsByType();
}
```

### OSMType
```java
public enum OSMType {
   ROAD, HIGHWAY, WATER, TREE, GRASSLAND, SAND, BUILDING, COASTLINE, TREE_ROW, HEATH, PLAYGROUND, GARDEN, PARK, UNKNOWN
}
```
