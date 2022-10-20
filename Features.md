### **SV-as-Code includes the following key features:**

#### **Version 1.4.0**

Following features are supported with annotations DevTestVirtualServiceV3 and DevTestVirtualServicesV3 and Java API wrapped on Service Virtualization API v3

_**Virtualizing single or multiple virtual services for a test case.**_

Lets you create one or more multiple virtual services for a single test case

_**Virtualizing services at class and method scope level**_

Lets you create virtual service with class rules and method rules

_**Virtual Services from Request/Response pair**_

SV-as-Code lets you gather transactions for virtual services created from request/response pairs or zip of multiple request/response pairs.

_**Virtual Services from Swagger file/url**_

SV-as-Code lets you gather transactions for virtual services created from Swagger file or url.

_**Virtual Services from Rail file/url**_

SV-as-Code lets you gather transactions for virtual services created from Rail file or url.

_**Virtual Services from Wadl file/url**_

SV-as-Code lets you gather transactions for virtual services created from Wall file or url.

_**Virtual Services from VSM/VSI file**_

SV-as-Code lets you create and deploy Virtual Service from existing VSM/VSI files and change the port and documents.

_**Update data and active config file while creating or updating virtual service**_

SV-as-Code lets you create and update Virtual Service and update data and active and config.

_**Undeploy existing Virtual Service before deploying Virtual Service**_

SV-as-Code lets you undeploy existing service and control the behaviour using property devtest.undeploy.ifexist defined in local-svascode.property file.

_**Encrypt password properties defined in property file**_

SV-as-Code encrypts the devtest.password and devtest.keystorePassword properties defined in local-svascode.property file.

_**Connect to DevTest configured in SSL mode**_

SV-as-Code lets you connect to the DevTest configure in SSL mode by defining devtest.protocol, devtest.keystore and devtest.keystorePassword properties defined in local-svascode.property file or the parameters defined in DevTestVirtualServer annotation.

#### **Version 1.3.2**

Following features are supported with annotations DevTestVirtualService, DevTestVirtualServices, DevTestVirtualServiceFromVrs and DevTestVirtualServicesFromVrs and Java API wrapped on DevTest Rest Invoke API 

_**Virtualizing single or multiple virtual services for a test case.**_

Lets you create one or more multiple virtual services for a single test case

_**Virtualizing services at class and method scope level**_

Lets you create virtual service with class rules and method rules

_**Virtual Services from Request/Response pair**_

SV-as-Code lets you gather transactions for virtual services created from request/response pairs.

_**Virtual Services from Virtual service model(.vsm)**_

After virtualization, a VSM must be deployed to the VSE. The VSM defines as how behavior patterns are used and query the service image to determine how to respond. The VSM knows how to navigate the service image.
SV-as-Code lets you gather transactions for virtual service deployed from virtual service model file.

_**Virtual Services from recording session file(.vrs)**_

SV-as-Code lets you gather transactions for virtual service of non-HTTP mode, that is, VRS files.

_**Virtual Services from raw traffic file**_

SV-as-Code lets you gather transactions for virtual service created from raw traffic files.

_**Parameterized DevTest Annotated virtual services**_

Lets you define different parameters for virtual service like port, login information, and so on, which refers to parameters in the response file.

**_Virtualizing both REST and SOAP services_**

SV-as-Code supports virtualizing both REST and SOAP services to completely cover your web service virtualization.

**_Reuse and share virtual assets across teams._**

SV-as-Code also allows developers to import and export Request/Response (RR) pairs to reuse and share virtual assets across teams. This process saves time by eliminating the need to create new assets from scratch.



