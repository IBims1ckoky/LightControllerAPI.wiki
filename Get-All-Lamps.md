## Usage
```java
private void syncLamps(final HueBridge hueBridge) {
  List<HueLamp> hueLamps = hueBridge.getLamps();

  hueLamps.forEach(hueLamp -> {
    //Sync Lamps
    hueLamp.getId();
    hueLamp.getName();
  });
}

@SneakyThrows
private void asyncLamps(final HueBridge hueBridge) {
 HueLampDiscovery hueLampDiscovery = ServiceAccessor.accessService(HueLampDiscovery.class);
 List<HueLamp> hueLamps = hueLampDiscovery.discoverAllLampsAsync(hueBridge).get();

  hueLamps.forEach(hueLamp -> {
    //Sync Lamps
    hueLamp.getId();
    hueLamp.getName();
  });
}

```