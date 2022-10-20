These example describes creating a virtual service annotated at the test method level using RRAM url.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_RAMLUrl", workingFolder = "v3/raml", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
    
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_RAMLUrl",
            port = "24778",
            workingFolder = "v3/raml",
            ramlurl = "file:///Users/sachinmaske/Code/SV-as-Code/devtest-unit-test-java/src/test/resources/v3/raml/storage.raml"
    )
    @Test
    public void vsV3_RAMLUrl() {
        ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778", "organizations/S5RnX22D");
        String value = responseParser.getValue("$.name");
        assert (responseParser != null);
        assert (value.equals("name: Acme"));
    }
}
```