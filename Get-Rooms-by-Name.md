### Usage
```java
private void getHueRoomByName(final HueBridge hueBridge) {
  HueRoomDiscovery hueRoomDiscovery = ServiceAccessor.accessService(HueRoomDiscovery.class);

  Optional<HueRoom> hueRoomByName = hueBridge.getHueRoomByName("Room");
  Optional<HueRoom> hueRoomByNameByService = hueRoomDiscovery.getHueRoomByName(hueBridge, "Room");

  Optional<HueRoom> hueRoomById = hueBridge.getHueRoomById(UUID.randomUUID());
  Optional<HueRoom> hueRoomByIdByService = hueRoomDiscovery.getHueRoomById(hueBridge, UUID.randomUUID());
}
```