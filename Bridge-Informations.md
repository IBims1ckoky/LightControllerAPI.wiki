## Usage
```java
 @SneakyThrows
  private void getHueBridgeFromExistingKey() {
    BridgeDiscovery bridgeDiscovery = ServiceAccessor.accessService(BridgeDiscovery.class);
    String bridgeIp = bridgeDiscovery.discoverBridgeIP();
    HueBridgeCredentialsResponse hueBridgeCredentials = bridgeDiscovery.generateHueBridgeCredentials(bridgeIp);
    if (hueBridgeCredentials.getRespone().equals(HueBridgeCredentialsResponse.Respone.LINK_BUTTON_NOT_PRESSED)) {
      // Credentials could not created
      return;
    }

    //Accessing the HueBridge and get the Hue Bridge Infos
    HueBridge hueBridge = bridgeDiscovery.discoverHueBridge(hueBridgeCredentials.getHueBridgeCredentials());

    BridgeInfo bridgeInfo = hueBridge.getBridgeInfo();
    log.info("Bridge MAC-Adress: " + bridgeInfo.getMac());
  }
```