## Interfaces ##

### MapObjectBuilderInterface

```java
public interface MapObjectCreaterInterface {
    Map<OSMType, List<MapObject>> getMapObjectsByType();
    List<CoastlineObject> getListOfCoastlineObjects();
}
```

### OSMType
```java
public enum OSMType {
   ROAD, HIGHWAY, WATER, TREE, GRASSLAND, SAND, BUILDING, COASTLINE, TREE_ROW, HEATH, PLAYGROUND, GARDEN, PARK, UNKNOWN
}
```

### Forest
```java
public interface ForrestInterface {
    //Returns all map objects within query range
    public List<MapObject> rangeSearch(Rect query);

    //Future implementation!!
    //public List<MapObject> rangeSearch(Rect searchQuery, double zoomLevel);

    //Return the nearst map object of specified point
    public MapObject nearestNeighbor(double x, double y);
}
```