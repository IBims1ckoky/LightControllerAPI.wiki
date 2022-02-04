## Usage
```java
private void updateLamp(final HueBridge hueBridge) {
  HueLamp hueLamp = hueBridge.getLampByName("My Lamp").get();
  //The Number Value is a value from 1-100
  hueLamp.updateSync(LampUpdateType.BRIGHTNESS, 100);
}
```