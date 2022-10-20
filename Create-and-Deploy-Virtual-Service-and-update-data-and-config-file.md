These example describes How to create a virtual service annotated at the test method level using VSM/VSI file and update active config and data file.


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceV3(serviceName = "vsV3_Data_Config_Create", workingFolder = "v3/activeconfig_data", port=24778
```

```java

@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3Test")
public class VirtualServiceV3CreateTest {

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();
    String API_PROTOCOL = "http";
   
    @DevTestVirtualServiceV3(
            serviceName = "vsV3_Data_Config_Create",
            port = "8001",
            workingFolder = "v3/activeconfig_data",
            inputFile2 = "DataDriven.vsi",
            inputFile1 = "DataDriven.vsm",
            dataFile = "Data.xlsx",
            activeConfig = "project.config"
    )
    @Test
    public void vsV3_Data_Config_Create() {
        ResponseParser op8Response = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "8001", "import/test/operation-8");
        assert (op8Response != null);
        assert (op8Response.getValue("$.Id").equals("1"));
        assert (op8Response.getValue("$.Movie").equals("Avatar"));
        assert (op8Response.getValue("$.LIVE_INVOCATION_SERVER").equals("localhost"));
        assert (op8Response.getValue("$.LIVE_INVOCATION_PORT").equals("8080"));
    }
}
```