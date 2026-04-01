
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerCredentials | [`BearerCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| defaultCredentials | [`DefaultCredentials`](auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

The API client can be initialized as follows:

```java
import com.fisglobal.apigwuat.AssetMasterServicesAssetsClient;
import com.fisglobal.apigwuat.Environment;
import com.fisglobal.apigwuat.authentication.BearerModel;
import com.fisglobal.apigwuat.authentication.DefaultModel;
import com.fisglobal.apigwuat.exceptions.ApiException;
import com.fisglobal.apigwuat.http.response.ApiResponse;
import com.fisglobal.apigwuat.models.OauthToken;
import java.io.IOException;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        AssetMasterServicesAssetsClient client = new AssetMasterServicesAssetsClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerCredentials(new BearerModel.Builder(
                    "Authorization"
                )
                .build())
            .defaultCredentials(new DefaultModel.Builder(
                    "OAuthClientId",
                    "OAuthRedirectUri"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## AssetMasterServices-AssetsClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAssetInformationApi()` | Provides access to AssetInformation controller. | `AssetInformationApi` |
| `getAssetRequestApi()` | Provides access to AssetRequest controller. | `AssetRequestApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getBearerCredentials()` | The credentials to use with Bearer. | [`BearerCredentials`](auth/custom-header-signature.md) |
| `getDefaultCredentials()` | The credentials to use with Default. | [`DefaultCredentials`](auth/oauth-2-implicit-grant.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

