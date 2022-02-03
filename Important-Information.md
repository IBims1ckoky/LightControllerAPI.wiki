## API-Version
This Java API uses the [RestAPI v2](https://developers.meethue.com/develop/hue-api-v2/) from Phillips Hue. The v2 API is a full rework. <br/>
The [v1 API](https://developers.meethue.com/develop/hue-api/) worked with an API-Key which was in the URL from the Requests. The v2 has an other System. To POST or GET Informations from Hue-Components you need a header in the HttpRequest which contains the hue-application-key

## Bridge Compatibility
To use the v2 API (and this) make sure that your bridge version is at least 1948086000.