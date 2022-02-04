## Usage
```java
private void byName(HueBridge hueBridge) {
  Optional<HueLamp> optionalHueLamp = hueBridge.getLampByName("My Lamp");
  optionalHueLamp.ifPresent(hueLamp -> {
    hueLamp.getId();
    hueLamp.getName();
  });
}
```