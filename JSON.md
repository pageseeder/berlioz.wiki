It is now possible to generate JSON data directly from the XSLT.

Include the [Aeson](https://github.com/pageseeder/aeson) library along with the [JSON Processing API](https://jsonp.java.net/) in your libraries
Update the output declaration of your XSLT to:

```xml
<xsl:output method="xml" media-type="application/json"/>
```