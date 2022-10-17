These example describes creating a virtual service annotated at the test method level, using RRPair, VSM/VSI files, Data files, Active Config and Swagger, Wadl, Raml files and urls.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_WADLFile", workingFolder = "v3/wadl", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
    
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_WADLFile",
            port = "24778",
            workingFolder = "v3/wadl",
            inputFile1 = "os-services.wadl"
    )
    @Test
    public void vsV3_WADLFile() {
        ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778", "/v2/tenant_id/os-services");
        String value = responseParser.getValue("$.Lang");
        assert (responseParser != null);
        assert (value != null && !value.isEmpty());
    }
}
```