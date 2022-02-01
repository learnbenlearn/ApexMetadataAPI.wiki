ApexMetadataAPI is an unopinionated, packaged, native Apex wrapper for the Salesforce Metadata API. It allows the creation and modification of metadata in the same org directly from Apex code and - unlike the [Apex Metadata namespace](https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_namespace_Metadata.htm) - supports the vast majority of metadata types.

[h/t for inspiration](https://github.com/financialforcedev/apex-mdapi)

## ApexMetadataAPI

The Apex wrapper is split into a [CorePackage](https://github.com/learnbenlearn/ApexMetadataAPI/wiki/CorePackage) containing functionality for invoking calls through the Metadata API and 39 other unlocked packages grouped by related metadata types.

A diagram of package dependencies can be found [here](https://github.com/learnbenlearn/ApexMetadataAPI/wiki/Package-Dependencies).

The wiki pages for the unlocked packages adhere to the following format

```
Dependencies

* CorePackage

MetadataTypes

* List of types
```

Information on specific metadata types can be found from the [Metadata API Developer Guide](
https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_types_list.htm). If a particular metadata type is a subtype that doesn't have it's own page on the developer guide, it is listed in this wiki under its parent type and a link to the page for the parent type is provided. Italics indicate that a particular metadata type has no publicly available documentation.

The Metadata API Developer Guide links and metadata types in the unlocked packages are current as of API version **54.0 (Spring '22 Release)**.

All unlocked package versions are beta because writing tests for WSDL2Apex generated code sounds.... gross.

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

        // because the endpoint is associated with the same org, authentication is straightforward
        // just grab the current session Id from the UserInfo class
        sessionHeader.sessionId = UserInfo.getSessionId();
        metadataWrapper.SessionHeader = sessionHeader;

        // invoke the desired method from the MetadataAPIWrapper.MetadataWrapper instance
        ResultObjects.DescribeMetadataResult describeResult = metadataWrapper.describeMetadata(Double.valueOf(53.0));

        System.debug(describeResult);
    }
}
```