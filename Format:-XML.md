The XML format reads constants from an XML string.

# Content data
The content data should be a valid XML string.

## XML schema
This XML must adhere to a strict schema which is provided as an XSD Schema and is available [here](https://github.com/abapinho/abaK/blob/master/schema/abak.xsd). This schema is (still?) not enforced by `abaK` but the XML data should respected it in order for things to work.

# Examples
## Simple value
Simple values can be declared directly in attribute `value` of the `k` tag:
```xml
<abak name="Global constants">
  <k ricef="GLOBAL" fieldname="BUKRS" context="MAIN" value="1234"/>
</abak>
```

## Range
Multiple values or ranges need to be declared using sub tags `v`:
```xml
<abak name="Project Z">
  <k ricef="PROJZ" fieldname="WRBTR">
    <v sign="I" option="BT" low="1000" high="2000" />
    <v sign="I" option="BT" low="6000" high="9000" />
  </k>
</abak>
```