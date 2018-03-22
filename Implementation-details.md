## Interfaces ##

`public interface MapObjectInterface {
    OSMType getOSMType();
    Path getPath();
}`

`public interface MapObjectBuilderInterface {
    EnumMap<OSMType, MapObject> getMapObjectsByType();
}`