## Info - Deprecated
The current BridgeCredentaislScanner is deprecated. It will be replaced with the HueEvent System soon.

## Usage
```java
@Deprecated
void startScanning() {
    BridgeDiscovery bridgeDiscovery = ServiceAccessor.accessService(BridgeDiscovery.class);
    String bridgeIp = bridgeDiscovery.discoverBridgeIP();

    BridgeScanner bridgeScanner = ServiceAccessor.accessService(BridgeScanner.class);
    bridgeScanner.scanForHueBridgeCredentials(bridgeIp, hueBridgeCredentialsResponse -> {
      //HANDLE LIKE THE USERNAME & CLIENTKEY
    });
  }
```