These example describes creating a virtual service annotated at the test method level using RAML file.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_RAML", workingFolder = "v3/raml", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
   
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_RAML",
            port = "24778",
            workingFolder = "v3/raml",
            inputFile1 = "storage.raml"
    )
    @Test
    public void vsV3_RAML() {
        ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778", "organizations/S5RnX22D");
        String value = responseParser.getValue("$.name");
        assert (responseParser != null);
        assert (value.equals("name: Acme"));
    }
}
```