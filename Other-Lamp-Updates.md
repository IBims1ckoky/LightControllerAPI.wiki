## Info
There are many different LampUpdates that are regularly expanded. You can find a list of possible updates in the LampUpdateType class. <br/>
All Updates kann be done Sync and Async.

## Usage
```java
private void updateLamp(final HueBridge hueBridge) {
  HueLamp hueLamp = hueBridge.getLampByName("Max Bett").get();
  hueLamp.updateSync(LampUpdateType.COLOR, HueColor.ORANGE);
  hueLamp.updateSync(LampUpdateType.BRIGHTNESS, 100);
  hueLamp.updateSync(LampUpdateType.COLOR_TEMPERATURE, 500);
  hueLamp.updateSync(LampUpdateType.ENABLE, true);
}
```