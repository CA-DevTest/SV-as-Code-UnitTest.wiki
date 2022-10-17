These example describes creating a virtual service annotated at the test method level using RRPair RR pair and SSL configuration.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_SSLConfig", workingFolder = "v3/rrpair", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";

   @DevTestVirtualServiceV3(
            serviceName = "vsV3_SSLConfig",
            description = "Created with annotation provided for function vsV3_RRPairConfigObject",
            port = "24778",
            workingFolder = "v3/rrpair",
            inputFile2 = "operation-8-req.txt",
            inputFile1 = "operation-8-rsp.txt",
            transportProtocolConfig = @TransportProtocolConfig(
                    typeId = "HTTP",
                    useGateway = false,
                    hostHeaderPassThrough = true,
                    recordingEndpoint = @RecordingEndpointConfig(
                            host = "recordinghost",
                            useSSL = true,
                            sslConfig = @SSLConfig (
                                    keystorePassword = "passphrase",
                                    keystoreFile = "/Applications/CA/DevTest/webreckeys.ks",
                                    aliasPassword = "passphrase",
                                    alias = "lisa"
                            )
                    )
            )
    )
    @Test
    public void vsV3_SSLConfig(){
       ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT,  "https", "localhost",
                "24778","import/test/operation-8");
       ResponseParser vsResponseParser = HttpUtils.GET_VS_DETAILS(API_PROTOCOL, "localhost", "1505", "VSE", "V3Test.vsV3_Deploy");
       assert (responseParser!=null);
       assert (responseParser.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
    }
}
```