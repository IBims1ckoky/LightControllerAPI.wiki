## Usage
```java
private void updateLamp(final HueBridge hueBridge) {
   HueLamp hueLamp = hueBridge.getLampByName("Max Bett").get();

   hueLamp.updateSync(LampUpdateType.ENABLE, true);
   hueLamp.updateAsync(LampUpdateType.ENABLE, true).join();
}
```