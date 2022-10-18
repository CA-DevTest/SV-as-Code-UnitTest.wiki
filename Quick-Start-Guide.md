CA Service Virtualization As Code (CA SV-as-Code) is available for installation from GitHub. You can clone the example project or download the product directly from the SV-as-Code GitHub page.

## 1. Configure the Project

Choose from one of the setup options below to configure SV-as-Code

### Maven Setup

To add the SV-as-Code product dependency to your Maven project follow these steps:

Modify your pom.xml by adding the CA repository:
```java
	<repositories>
  		<repository>
    		<id>broadcom-artifactory</id>
    		<name>bintray-ca</name>
    		<url>https://packages.broadcom.com/artifactory/sv</url>
  		</repository>
        </repositories>
```

Add the SV-as-Code product dependency:

```java
	<dependency>
		<groupId>com.ca.devtest.sv.devtools</groupId>
		<artifactId>devtest-unit-test-java</artifactId>
		<version>1.4.0</version>
	</dependency>

```
### Gradle Setup

To add SV-as-Code product dependency to your Gradle project follow these steps:

Modify your build.gradle by adding the CA repository:

```java
repositories {
  maven {
    url "https://packages.broadcom.com/artifactory/sv"
  }
}
```
Add the CodeSV product dependency:
```java
dependencies {
  compile 'com.ca.devtest.sv.devtools:devtest-unit-test-java:1.4.0'
}
```
### Manual Setup

1. Access the following URL: https://github.com/CA-DevTest/SV-as-Code-UnitTest.

   The SV-as-Code-UnitTest project page in GitHub opens.
2. Click `Release`.
3. Download the zip file for the latest release. Click `Clone` to clone the project or download on the main page.
4. Extract the downloaded `devtest-unit-test-java-<version>.zip` file.
5. Add the `devtest-unit-test-java-<version>.jar` file in the lib directory as a dependency to your project classpath.

### While creating a new project like lisa demo application, add the following dependencies with devtest-unit-test-java in pom.xml
```java

<dependency>
			<groupId>net.bytebuddy</groupId>
			<artifactId>byte-buddy-agent</artifactId>
			<version>1.6.8</version>
</dependency>
<dependency>
			<groupId>com.fasterxml.jackson.core</groupId>
			<artifactId>jackson-databind</artifactId>
</dependency>
<dependency>
			<groupId>org.apache.cxf</groupId>
			<artifactId>cxf-rt-frontend-jaxws</artifactId>
			<version>${cxf.version}</version>
</dependency>
<dependency>
			<groupId>org.apache.cxf</groupId>
			<artifactId>cxf-rt-transports-http</artifactId>
			<version>${cxf.version}</version>
</dependency>
<dependency>
			<groupId>org.aeonbits.owner</groupId>
			<artifactId>owner</artifactId>
			<version>1.0.12</version>
</dependency>
<dependency>
			<groupId>commons-io</groupId>
			<artifactId>commons-io</artifactId>
			<version>2.7</version>
</dependency>
<dependency>
			<groupId>org.apache.velocity</groupId>
			<artifactId>velocity</artifactId>
			<version>1.7</version>
</dependency>
<dependency>
			<groupId>org.apache.httpcomponents</groupId>
			<artifactId>httpmime</artifactId>
			<version>4.5.3</version>
</dependency>
<dependency>
			<groupId>commons-collections</groupId>
			<artifactId>commons-collections</artifactId>
			<version>3.2.1</version>
</dependency>

```
 
## 2. Ready To Go

Find a quick sample of how to use "SV as code" in your Junit classes:

```java
@RunWith(SpringJUnit4ClassRunner.class)
@SpringApplicationConfiguration(classes = LisaBankClientApplication.class)
@DevTestVirtualServer(registryHost = "localhost", deployServiceToVse = "VSE")

public class SimpleDemo {
	static final Log logger = LogFactory.getLog(SimpleDemo.class);
	@Autowired
	private BankService bankServices;
	@Rule
	public VirtualServicesRule rules = new VirtualServicesRule();

        @DevTestVirtualServiceV3(serviceName = "UserServiceTest-EJB3UserControlBean",
			port = "9081",
			basePath = "/itkoExamples/EJB3UserControlBean",
			workingFolder = "UserServiceTest/getListUser/EJB3UserControlBeanV3",
			inputFile1 = "listUsers-req.xml",
			inputFile2 = "listUsers-rsp.xml",
			dataProtocolsConfig = {
				@DataProtocolConfig(
						typeId = "SOAPDPH"
				)
			}
	)
	@Test
	public void getListUserV3() 
		User[] users = bankServices.getListUser();
		// Then
		printUsers(users);
		assertNotNull(users);
		assertEquals(9, users.length);
		User user = getUser("Admin", users);
		assertEquals("Admin", user.getLname());
	}

	@DevTestVirtualService(serviceName = "UserServiceTest-EJB3UserControlBean",
			port = 9080, basePath = "/itkoExamples/EJB3UserControlBean",
			rrpairsFolder = "UserServiceTest/getListUser/EJB3UserControlBean", 
			requestDataProtocol = {@Protocol(ProtocolType.DPH_SOAP) })
	@Test
	public void getListUser() {
		User[] users = bankServices.getListUser();
		assertNotNull(users);
		assertEquals(9, users.length);
	}
}
```

First, flag your Junit class as a Test using CA Virtual Services. This annotation would be used to refer to the CA DevTest Server:

* **registryHost** : Registry hostname _(default value localhost)_
* **deployServiceToVse** : Name of VSE
* **login** : CA Devtest username _(default value svpower)_
* **password** : CA Devtest password _(default value svpower)_
* *protocol :* Protcol to connect with Registry _(default value http)_
* *keystore :* Keystore location required when Protocol is https
* *keystorePasswored :* Keystore Passwored

All of these parameters are optional. You could set values in local-svascode.properties file file with following properties:

* *devtest.vsename :* Name of VSE
* *devtest.registry :* Registry hostname 
* *devtest.registryUrl :* Registry url
* *devtest.login :* CA Devtest username
* *devtest.password :* CA Devtest password
* *devtest.protocol :* Protocol to connect with Registry
* *devtest.keystore :* Keystore location
* *devtest.keystorePassword :* Keystore password
* *devtest.undeploy.ifexists :* Flag to undeploy existing Virtual Service before deploying 
	
```java
@DevTestVirtualServer()
```

Add *VirtualServices* rule as a field member of Junit class. This rule handles *SV as Code annotations* during Junit life cycle. Rules allow flexible addition or redefinition of the behavior of each test method in a test class.

```java
@Rule
public VirtualServicesRule rules = new VirtualServicesRule();
```

Above of each test method, add virtual service annotations. This annotation should refer to the Requests/Responses folder and define virtual service configuration such as service name, listen port, path, and type of protocols.

```java
   //DevTestVirtualServiceV3 annotation which uses V3 capabilities  
   @DevTestVirtualServiceV3(
            serviceName = "vsV3_SSLConfig",
            description = "Created with annotation provided for function vsV3_RRPairConfigObject",
            port = "24778",
            workingFolder = "v3/rrpair",
            inputFile2 = "operation-8-req.txt",
            inputFile1 = "operation-8-rsp.txt",
            transportProtocolConfig = @TransportProtocolConfig(
                    typeId = "HTTP",
                    useGateway = false,
                    hostHeaderPassThrough = true,
                    recordingEndpoint = @RecordingEndpointConfig(
                            host = "recordinghost",
                            useSSL = true,
                            sslConfig = @SSLConfig (
                                    keystorePassword = "passphrase",
                                    keystoreFile = "/Applications/CA/DevTest/webreckeys.ks",
                                    aliasPassword = "passphrase",
                                    alias = "lisa"
                            )
                    )
            )
    )	

   //DevTestVirtualService annotation which uses DCM capabilities 
   @DevTestVirtualService(serviceName = "UserServiceTest-EJB3UserControlBean",
	port = 9080, basePath = "/itkoExamples/EJB3UserControlBean",
	rrpairsFolder = "UserServiceTest/getListUser/EJB3UserControlBean", 
	requestDataProtocol = {@Protocol(ProtocolType.DPH_SOAP) })
		
```

You can also define a set of Virtual Services with Class scope. In this case, all virtual services would be deployed once at the class level.
First, you should add Junit Class Rule as mentioned
```java
@ClassRule
public static VirtualServiceClassScopeRule ruleClass= new VirtualServiceClassScopeRule();
```

Use DevTestVirtualService annotations on top of your class. 

```java
package com.ca.devtest.lisabank.demo.sv.http;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNotNull;

import org.apache.commons.logging.Log;
import org.apache.commons.logging.LogFactory;
import org.junit.ClassRule;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import com.ca.devtest.lisabank.demo.LisaBankClientApplication;
import com.ca.devtest.lisabank.demo.business.BankService;
import com.ca.devtest.lisabank.wsdl.User;
import com.ca.devtest.sv.devtools.annotation.DevTestVirtualServer;
import com.ca.devtest.sv.devtools.annotation.DevTestVirtualService;
import com.ca.devtest.sv.devtools.annotation.Protocol;
import com.ca.devtest.sv.devtools.annotation.ProtocolType;
import com.ca.devtest.sv.devtools.junit.VirtualServiceClassScopeRule;

@RunWith(SpringJUnit4ClassRunner.class)
@SpringBootTest(classes = LisaBankClientApplication.class)
// Mark as Test using CA Service Virtualization
@DevTestVirtualServer()
// Define Virtual Service with Clazz scope => Deploy once for all methods
@DevTestVirtualService(serviceName = "VSClazzScopeSimpleDemo",
basePath = "/itkoExamples/EJB3UserControlBean",
port = 9081, 
workingFolder = "UserServiceTest/getListUser/EJB3UserControlBean", 
requestDataProtocol = {
		@Protocol(ProtocolType.DPH_SOAP) })

public class VSClazzScopeSimpleDemo {
	static final Log logger = LogFactory.getLog(VSClazzScopeSimpleDemo.class);
	@Autowired
	private BankService bankServices;

	// handle VS with Class scope
	@ClassRule
	public static VirtualServiceClassScopeRule clazzRule = new VirtualServiceClassScopeRule();

	@Test
	public void getListUser() {
		User[] users = bankServices.getListUser();
		assertNotNull(users);
		printUsers(users);
		assertEquals(9, users.length);
	}

	private void printUsers(User[] users) {
		for (User user : users) {
			logger.info(user.getFname() + " " + user.getLname() + " " + user.getLogin());
		}

	}

@DevTestVirtualServiceV3(
            serviceName = "vsV3_SSLConfig",
            description = "Created with annotation provided for function vsV3_RRPairConfigObject",
            port = "24778",
            workingFolder = "v3/rrpair",
            inputFile2 = "operation-8-req.txt",
            inputFile1 = "operation-8-rsp.txt",
            transportProtocolConfig = @TransportProtocolConfig(
                    typeId = "HTTP",
                    useGateway = false,
                    hostHeaderPassThrough = true,
                    recordingEndpoint = @RecordingEndpointConfig(
                            host = "recordinghost",
                            useSSL = true,
                            sslConfig = @SSLConfig (
                                    keystorePassword = "passphrase",
                                    keystoreFile = "/Applications/CA/DevTest/webreckeys.ks",
                                    aliasPassword = "passphrase",
                                    alias = "lisa"
                            )
                    )
            )
    )
    @Test
    public void vsV3_SSLConfig(){
         ResponseParser responseParser = HttpUtils.GET(HttpUtils.URL_FORMAT,  "https", "localhost",
                "24778","import/test/operation-8");
       ResponseParser vsResponseParser = HttpUtils.GET_VS_DETAILS(API_PROTOCOL, "localhost", "1505", "VSE", "V3Test.vsV3_Deploy");
       assert (responseParser!=null);
       assert (responseParser.getValue("$.TCEntry[0].termsType").equals("Operation 8 terms"));
    }
}
```

### More Information:
For more code examples, see Code Library

> For more information, to share ideas, or to raise issues, see the CA Service Virtualization/DevTest community page at the following URL: https://communities.ca.com/community/ca-devtest-community