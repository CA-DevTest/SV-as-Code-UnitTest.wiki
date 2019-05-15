This utility takes raw-traffic.xml file and converts it into RR pairs.

```java
public static void main(String[] args)  {
     try {
      FromRawTrafficTestReferentialGenerator.generateRRPairFromRawFiles((GenerateRRPairs.class.getProtectionDomain().getCodeSource().getLocation().getPath()).replaceAll("%20", " ") + ".."
              + File.separatorChar + ".." + File.separatorChar + ".." + File.separatorChar
              + "lisabank-demo/src/test/resources/rawtraffic");
    } catch (XPathExpressionException e) {
      // TODO Auto-generated catch block
      e.printStackTrace();
    } catch (ParserConfigurationException e) {
      // TODO Auto-generated catch block
      e.printStackTrace();
    } catch (SAXException e) {
      // TODO Auto-generated catch block
      e.printStackTrace();
    } catch (IOException e) {
      // TODO Auto-generated catch block
      e.printStackTrace();
    }
  }
```