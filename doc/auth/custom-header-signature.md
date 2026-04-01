
# Custom Header Signature



Documentation for accessing and setting credentials for Bearer.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `String` | Please insert JWT with Bearer into field | `authorization` | `getAuthorization()` |



**Note:** Auth credentials can be set using `bearerCredentials` in the client builder and accessed through `getBearerCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.fisglobal.apigwuat.AssetMasterServicesAssetsClient;
import com.fisglobal.apigwuat.authentication.BearerModel;

public class Program {
    public static void main(String[] args) {
        AssetMasterServicesAssetsClient client = new AssetMasterServicesAssetsClient.Builder()
            .bearerCredentials(new BearerModel.Builder(
                    "Authorization"
                )
                .build())
            .build();
    }
}
```


