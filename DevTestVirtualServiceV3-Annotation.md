New Annotation DevTestVirtualServiceV3 has been supported in version 1.4.0, it supports same parameter as V3 API.

```java

@DevTestVirtualServiceV3(
            serviceName = "vsV3_RRPairConfigObject",
            description = "Created with new V3 annotation",
            port = "24778",
            workingFolder = "v3/rrpair",
            inputFile2 = "operation-8-req.txt",
            inputFile1 = "operation-8-rsp.txt",
            transportProtocolConfig = @TransportProtocolConfig(
                    typeId = "HTTP",
                    useGateway = false,
                    hostHeaderPassThrough = true,
                    targetEndpoint = @EndpointConfig(
                            host = "livehost",
                            port = "8080",
                            useSSL = true,
                            sslConfig = @SSLConfig (
                                    keystorePassword = "passphrase",
                                    keystoreFile = "/Applications/CA/DevTest/webserver.ks",
                                    aliasPassword = "passphrase",
                                    alias = "lisa"
                            )
                    ),
                    recordingEndpoint = @EndpointConfig(
                            host = "recordinghost",
                            useSSL = true,
                            sslConfig = @SSLConfig (
                                    keystorePassword = "passphrase",
                                    keystoreFile = "/Applications/CA/DevTest/webserver.ks",
                                    aliasPassword = "passphrase",
                                    alias = "lisa"
                            )
                    )
            ),
            dataProtocolConfig = @DataProtocolConfig(
                    typeId = DataProtocolConfig.RESTDPH;
            )
    )
```
