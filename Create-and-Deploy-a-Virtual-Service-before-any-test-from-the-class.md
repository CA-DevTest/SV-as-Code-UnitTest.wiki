This example describes creating a virtual service at the class level.

Below annotation defines rules to create virtual service before any test from class.
```java
@ClassRule
public static VirtualServiceClassScopeRule clazzRule = new VirtualServiceClassScopeRule();

```

The scope of this annotation starts from the execution of the first step until the completion of the last step.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = LisaBankClientApplication.class)
@DevTestVirtualServer()
@DevTestVirtualService(serviceName = "Proxy", type = VirtualServiceType.VSM, 
			workingFolder = "vsm/lisabank", parameters = {
		@Parameter(name = "port", value = "9081") })
public class ExistingVirtualServiceTest {

	// handle VS with Class scope
	@ClassRule
	public static VirtualServiceClassScopeRule clazzRule = new VirtualServiceClassScopeRule();
	@Rule
	public VirtualServicesRule rules = new VirtualServicesRule();

	static final Log logger = LogFactory.getLog(ExistingVirtualServiceTest.class);
	@Autowired
	private BankService bankServices;


	@Test
	public void getListUser() {

		try {
			User[] users = bankServices.getListUser();
			assertNotNull(users);
			printUsers(users);
			assertEquals(9, users.length);
		} finally {
			
		}

	}

	private void printUsers(User[] users) {
		for (User user : users) {
			logger.info(user.getFname() + " " + user.getLname() + " " + user.getLogin());
		}

	}
	
}
```