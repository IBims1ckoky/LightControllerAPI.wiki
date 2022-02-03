## How does it works
The BridgeDiscoveryService scans the network for a HueBridge. This also works with the website https://discovery.meethue.com.


## Usage
```java
  @SneakyThrows
  private void discoverBridgeIP() {
    BridgeIpDiscovery bridgeIpDiscovery = ServiceAccessor.accessService(BridgeIpDiscovery.class);

    String bridgeIp = bridgeIpDiscovery.discoverBridgeIP(); //Sync
    List<String> bridgeIps = bridgeIpDiscovery.discoverAllBridgeIPs(); //Sync

    String asyncBridgeIp = bridgeIpDiscovery.discoveryBridgeIPAsync().get(); //Async
    List<String> asyncBridgeIps = bridgeIpDiscovery.discoverAllBridgeIPsAsync().get(); //Async
  }
```