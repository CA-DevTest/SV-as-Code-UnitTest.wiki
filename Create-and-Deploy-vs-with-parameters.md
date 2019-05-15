Below example describes on how to create and deploy virtual service by passing values through parameters to response file.

Add the below virtual service annotation above each test method. This annotation should refer to the Requests/Responses pair folder and define virtual service configuration such as service name, listening port, path, type of protocol and parameters. 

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
@DevTestVirtualService(serviceName = "getListUserTemplate", 
			basePath = "/itkoExamples/EJB3UserControlBean", 
			port = 9081, workingFolder = "UserServiceTest/getListUser/template", 
			parameters={@Parameter(name="email", value="pascal.gasp@gmail.com"),
			@Parameter(name="nom", value="Gasp"),
			@Parameter(name="login", value="pgasp"),
			@Parameter(name="pwd", value="HELLO")},
			requestDataProtocol = {
			@Protocol(ProtocolType.DPH_SOAP) })
	@Test
	public void getListUserTemplate() {
		User[] users = bankServices.getListUser();
		assertNotNull(users);
		assertEquals(1, users.length);
		printUsers(users);
	}
	private void printUsers(User[] users) {
		for (User user : users) {
			logger.info(user.getFname() + " " + user.getLname() + " " + user.getLogin());
		}

	}
}
```
The parameters values passed in the virtual service annotation will replace the value in the response file. The response file contains these same arguments as in the virtual service annotation with $ sign. Below is the example of a response file.

```xml
<env:Envelope xmlns:env='http://schemas.xmlsoap.org/soap/envelope/'>
	<env:Header></env:Header>
	<env:Body>
		<ns2:listUsersResponse xmlns:ns2="http://ejb3.examples.itko.com/">
			<return>
				<email>$email</email>
				<fname>$nom</fname>
				<lname>$login</lname>
				<login>$pwd</login>
				<newFlag>true</newFlag>
				<phone>123-4567</phone>
				<pwd>0DPiKuNIrrVmD8IUCuw1hQxNqZc=</pwd>
				<roleKey>ADMIN</roleKey>
				<ssn>434-47-5409</ssn>
			</return>
			
		</ns2:listUsersResponse>
	</env:Body>
</env:Envelope>
```