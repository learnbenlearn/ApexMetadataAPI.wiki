ApexMetadataAPI is an unopinionated, packaged, Apex wrapper for the Salesforce Metadata API. It allows the creation and modification of metadata in the same org directly from Apex code.

## This Wiki

## Deployment Instructions

1. Create a Remote Site Setting in your org with your org's domain as the Remote Site URL.
2. Install the CorePackage unlocked package and any packages for the metadata types you wish to work with.
3. Go!

## Starter Code

```java
public with sharing class MetadataUtility {
    public static void testMetadata() {
        MetadataAPIWrapper.MetadataWrapper metadataWrapper = new MetadataAPIWrapper.MetadataWrapper();

        // get org domain (add /services/Soap/m/[desired API version] to hit the SOAP endpoint)
        metadataWrapper.endpoint_x = URL.getOrgDomainUrl().toExternalForm() + '/services/Soap/m/53.0';
        
        // add necessary/desired headers
        Headers.SessionHeader_element sessionHeader = new Headers.SessionHeader_element();

        // because the endpoint is associated with the same org, authentication is straightforward - just grab the current session Id from the UserInfo 
        // class
        sessionHeader.sessionId = UserInfo.getSessionId();
        metadataWrapper.SessionHeader = sessionHeader;

        // invoke the desired method from the MetadataAPIWrapper.MetadataWrapper instance
        ResultObjects.DescribeMetadataResult describeResult = metadataWrapper.describeMetadata(Double.valueOf(53.0));

        System.debug(describeResult);
    }
}
```