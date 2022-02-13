## Info
Updating Rooms does work exactly like updating Lamps.

## Usage
```java
private void updateRooms(final HueBridge hueBridge) {
  HueRoomDiscovery hueRoomDiscovery = ServiceAccessor.accessService(HueRoomDiscovery.class);

  Optional<HueRoom> hueRoomByName = hueBridge.getHueRoomByName("Room");
    hueRoomByName.ifPresent(hueRoom -> {
    hueRoom.turnOn();
     
    hueRoom.updateRoomLamps(LampUpdateType.COLOR, Color.RED);
    hueRoom.updateRoomLamps(LampUpdateType.BRIGHTNESS, 50);
  });
}
```