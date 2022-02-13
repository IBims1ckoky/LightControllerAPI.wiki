## Info
With that you can find all Rooms connected in your "Hue Network".

## Usage
```java
private void getHueRooms(final HueBridge hueBridge) {
  HueRoomDiscovery hueRoomDiscovery = ServiceAccessor.accessService(HueRoomDiscovery.class);
  
 List<HueRoom> rooms = hueBridge.getRooms();
 List<HueRoom> roomsByService = hueRoomDiscovery.discoverAllRooms(hueBridge); //Does exactly the same
}
```