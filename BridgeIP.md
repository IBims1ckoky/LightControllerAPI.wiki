## How does it works
The BridgeDiscoveryService scans the network for a HueBridge. This also works with the website https://discovery.meethue.com.


## Usage
```java
@SneakyThrows
  private void discoverBridgeIP() {
    BridgeDiscovery bridgeDiscovery = ServiceAccessor.accessService(BridgeDiscovery.class);
    AsyncBridgeDiscovery asyncBridgeDiscovery = ServiceAccessor.accessService(AsyncBridgeDiscovery.class);

    String bridgeIp = bridgeDiscovery.discoverBridgeIP(); //Sync
    List<String> bridgeIps = bridgeDiscovery.discoverAllBridgeIPs(); //Sync

    String asyncBridgeIp = asyncBridgeDiscovery.discoveryBridgeIPAsync().get(); //Async
    List<String> asyncBridgeIps = asyncBridgeDiscovery.discoverAllBridgeIPsAsync().get(); //Async
  }
```