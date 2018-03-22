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
    EnumMap<OSMType, MapObject> getMapObjectsByType();
}
```