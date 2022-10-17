These example describes creating a virtual service annotated at the test method level using VSM/VSI files.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_VSMVSI", workingFolder = "v3/vsmvsi", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
   

    @DevTestVirtualServiceV3(
            serviceName = "vsV3_VSMVSI",
            port = "13712",
            workingFolder = "v3/vsmvsi",
            inputFile1 = "Op8AndOp9.vsi",
            inputFile2 = "Op8AndOp9.vsm"
    )
    @Test
    public void vsV3_VSMVSI() {
        ResponseParser op8Response = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "13712", "import/test/operation-8");
        ResponseParser op9Response = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "13712", "import/test/operation-9");
        assert (op8Response != null);
        assert (op8Response.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
        assert (op9Response != null);
        assert (op9Response.getValue("$.TCEntry[0].termsType").equals("Operation 9 terms"));
    }
}
```