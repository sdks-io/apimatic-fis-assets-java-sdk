
# Getting Started with AssetMasterServices-Assets

## Introduction

The Assets API enables users to retrieve information related to assets. It enables users to query the search identifiers and query assets based on different criteria. The Asset APIs enable users to create new asset requests, edit or delete current asset requests, as well as check the status of their requests.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-fis-assets-sdk</artifactId>
  <version>0.0.1</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-fis-assets-sdk/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| bearerCredentials | [`BearerCredentials`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| defaultCredentials | [`DefaultCredentials`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/auth/oauth-2-implicit-grant.md) | The Credentials Setter for OAuth 2 Implicit Grant |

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

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| ENVIRONMENT2 | - |

## Authorization

This API uses the following authentication schemes.

* [`Bearer (Custom Header Signature)`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)
* [`default (OAuth 2 Implicit Grant)`](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/auth/oauth-2-implicit-grant.md)

## List of APIs

* [Asset Information](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/controllers/asset-information.md)
* [Asset Request](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/controllers/asset-request.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-fis-assets-java-sdk/tree/0.0.1/doc/date-time-helper.md)

