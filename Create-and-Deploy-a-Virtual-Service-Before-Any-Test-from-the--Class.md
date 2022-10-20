This example describes creating a virtual service at the class level.

Below annotation defines rules to create virtual service before any test from class.
```java
@ClassRule
public static VirtualServiceClassScopeRule clazzRule = new VirtualServiceClassScopeRule();

```

The scope of this annotation starts from the execution of the first step until the completion of the last step.

```java
@DevTestVirtualServer(deployServiceToVse = "VSE",groupName="V3UpdateTest", protocol = "http")
@DevTestVirtualServiceV3(
                serviceName = "vsV3_Verify",
                port = "24778",
                workingFolder = "v3/rrpair",
                inputFile2 = "operation-8-req.txt",
                inputFile1 = "operation-8-rsp.txt"
        )

public class VirtualServiceV3ClassScopeTest {
    @Rule
    public VirtualServiceClassScopeRule rules = new VirtualServiceClassScopeRule();

    @Test
    public void vsV3_Verify1(){
        ResponseParser op8Response = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778","import/test/operation-8");
        assert (op8Response!=null);
        assert (op8Response.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
    }

    @Test
    public void vsV3_Verify2(){
        ResponseParser op8Response = HttpUtils.GET(HttpUtils.URL_FORMAT, "http", "localhost",
                "24778","import/test/operation-8");
        assert (op8Response!=null);
        assert (op8Response.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
    }
}
```