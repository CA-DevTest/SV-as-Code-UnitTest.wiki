These example describes creating a virtual service annotated at the test method level, using WADL url.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_WADLUrl", workingFolder = "v3/wadl", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
    
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_WADLUrl",
            port = "24778",
            workingFolder = "v3/wadl",
            wadlurl = "https://github.com/CA-DevTest/SV-as-Code-UnitTest/blob/master/devtest-unit-test-java/src/test/resources/v3/wadl/os-services.wadl"
    )
    @Test
    public void vsV3_WADLUrl() {
        ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778", "/v2/tenant_id/os-services");
        String value = responseParser.getValue("$.Lang");
        assert (responseParser != null);
        assert (value != null && !value.isEmpty());
    }
}
```