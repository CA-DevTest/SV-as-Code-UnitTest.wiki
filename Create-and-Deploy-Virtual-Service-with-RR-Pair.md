These example describes creating a virtual service annotated at the test method level using RR pair


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "getUserWithVrs", workingFolder = "vsV3_Deploy", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
    /**
     * Create and deploy VS with RRPair and with default configuration
     */
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_Deploy",
            port = "24778",
            workingFolder = "v3/rrpair",
            inputFile2 = "operation-8-req.txt",
            inputFile1 = "operation-8-rsp.txt"
    )
    @Test
    public void vsV3_Deploy() throws InterruptedException {

        ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT, "http","localhost",
                "24778", "import/test/operation-8");
        ResponseParser vsResponseParser = HttpUtils.GET_VS_DETAILS(API_PROTOCOL,"localhost", "1505", "VSE", "V3Test.vsV3_Deploy");
        assert (responseParser != null);
        assert (responseParser.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
    }
}
```