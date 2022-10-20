This example describes deploying and undeploying virtual service using virtual service image created from a Swagger document.

Steps to test this scenario:
1. Create a virtual service model(VSM), virtual service image(VSI) and project.config file and place it in resources folder of the project. 
2. Create and deploy VSM uses @DevTestVirtualService annotation with type attribute as VirtualServiceType.VSM.
3. Provide mandatory attributes like service name which can be given any name, working folder should include directory path where VSM, VSI and project.config files are placed and type should be .vsm. 
4. Optional attributes can also be provided like parameters, requestDataProtocol, responseDataProtocol, etc.

**Notes:**
1. Generated VSI should be in the same path as VSM. Search for this xml tag in VSM 
**<vsiSource>{{LISA_RELATIVE_PROJ_ROOT}}/example.vsi</vsiSource>**
2. Deployment port can be added dynamically in project.config by giving $port and using it in the parameters attribute


```java
import com.ca.devtest.lisabank.demo.LisaBankClientApplication;
import com.ca.devtest.lisabank.demo.business.StoreServiceImp;
import com.ca.devtest.lisabank.demo.model.StoreInventory;
import com.ca.devtest.sv.devtools.annotation.*;
import com.ca.devtest.sv.devtools.junit.VirtualServicesRule;
import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.junit.Rule;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import java.util.List;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;

@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = LisaBankClientApplication.class)
@DevTestVirtualServer(registryHost = "localhost",deployServiceToVse = "VSE", login = "admin", password="admin")
public class InventoryVirtualServiceTest {

    // handle VS with Class scope
    static final Log logger = LogFactory.getLog(com.ca.devtest.lisabank.demo.sv.vsm.InventoryVirtualServiceTest.class);
    @Autowired
    private StoreServiceImp storeService;

    @Rule
    public VirtualServicesRule rules = new VirtualServicesRule();

    @DevTestVirtualService(serviceName = "getStoresInventory", type = VirtualServiceType.VSM,
            workingFolder = "storeInventoryVSM", basePath = "/", parameters = {
            @Parameter(name = "port", value = "19804")},requestDataProtocol = {
            @Protocol(ProtocolType.DPH_JSON) },
            responseDataProtocol = {@Protocol(ProtocolType.DPH_JSON)})
    @Test
    public void getStoresInventory() {

        try {
            StoreInventory store = storeService.getStoreInventory();
            assertNotNull(store);
            printUsers(store);
            assertEquals(new Integer(1), store.getInteger_0());
        } finally {

        }

    }

    private void printUsers(StoreInventory store) {
       // for (StoreInventory inv : stores) {
            logger.info(store.getInteger_0());
       // }

    }

}
```