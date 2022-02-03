I always recommend using the Master Branch. All other branches can not contain ready functions.
<br/>

## Gradle (Groovy):
```gradle
repositories {
   maven { url 'https://jitpack.io' }
}

dependencies {
   implementation 'com.github.IBims1ckoky:LightControllerAPI:master-SNAPSHOT'
}
```
  
## Maven:
```maven
<repositories>
   <repository>
     <id>jitpack.io</id>
     <url>https://jitpack.io</url>
   </repository>
</repositories>
  
<dependencies>
  <dependency>
     <groupId>com.github.IBims1ckoky</groupId>
     <artifactId>LightControllerAPI</artifactId>
     <version>master-SNAPSHOT</version>  
  </dependency>
</dependencies>
```