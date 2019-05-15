This example describes creating a virtual service annotated at the test method level. 


Below annotation defines rules to create virtual service before tests. 
```java 
@Rule public VirtualServicesRule rules = new VirtualServicesRule();
```

The scope of this annotation remains till the method executes.
```java
@DevTestVirtualServiceFromVrs(serviceName = "getUserWithVrs", workingFolder = "soapWithVrs", vrsConfig = @Config(value = "transport.vrs", parameters = {
			@Parameter(name = "port", value = "9081"),
			@Parameter(name = "basePath", value = "/itkoExamples/EJB3UserControlBean") }))
```

```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = LisaBankClientApplication.class)
@DevTestVirtualServer()
public class BasicTest {
	static final Log logger = LogFactory.getLog(BasicTest.class);
	@Autowired
	private BankService bankServices;

	@Rule
	public VirtualServicesRule rules = new VirtualServicesRule();
	
	@DevTestVirtualService(serviceName = "getListUser0",
			basePath = "/itkoExamples/EJB3UserControlBean",
			port = 9081, 
			workingFolder = "UserServiceTest/getListUser/EJB3UserControlBean", 
			requestDataProtocol = {
			@Protocol(ProtocolType.DPH_SOAP) })
	
	@Test
	public void getListUser() {
		User[] users = bankServices.getListUser();
		assertNotNull(users);
		printUsers(users);
		assertEquals(9, users.length);
	}

	@DevTestVirtualService(serviceName = "getListUser1",
			basePath = "/itkoExamples/EJB3UserControlBean", 
			port = 9081, 
			workingFolder = "UserServiceTest/getListUser/EJB3UserControlBean1", 
			requestDataProtocol = {
			@Protocol(ProtocolType.DPH_SOAP) })
	@Test
	public void getListUser1() {
		User[] users = bankServices.getListUser();
		assertNotNull(users);
		printUsers(users);
		assertEquals(0, users.length);
	}
```