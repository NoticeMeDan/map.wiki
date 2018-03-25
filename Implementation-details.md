## Interfaces ##

### MapObjectBuilderInterface
```java
public interface MapObjectCreaterInterface {
    Map<OSMType, List<MapObject>> getMapObjectsByType();
}
```

### OSMType
```java
public enum OSMType {
   ROAD, HIGHWAY, WATER, TREE, GRASSLAND, SAND, BUILDING, COASTLINE, TREE_ROW, HEATH, PLAYGROUND, GARDEN, PARK, UNKNOWN
}
```
