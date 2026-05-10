This article documents the schema of the raw output produced by Berlioz.

# Element guide


## Element: root

The root element wraps the content return by Berlioz.

The service attribute is often used in XSLT to specify which template to apply.

**Attributes**

| name | description |
| --- | --- |
| service | The ID service of the service that was used |
| group | The group the service belongs to |

**Elements**

| name | description |
| --- | --- |
| header | The header contains information about the Berlioz service |
| content | A content element is returned for each content generator defined for the service. |

**Schema**

DTD
```xml
<!ELEMENT root                                          ( header, content* ) >
<!ATTLIST root     service           NMTOKEN                       #REQUIRED
                   group             NMTOKEN                       #REQUIRED >
```
Relax schema
```relax
element root {
  attribute service { xs:string },
  attribute group { xs:string },
  ( header, content* )
}
```

## Element: header

The header element contains metadata about the Service including the parameters being passed, the path information, URL details and the Berlioz version.

```xml
<header>
  <location > ... </location>
  <path />
  <http-parameters> ... </http-parameters>
  <uri-parameters> ... </uri-parameters>
  <berlioz version="" mode="">
</header>
```

**Elements**

| name | description |
| --- | --- |
| location | The location of the service includes URL information |
| path | Information about the Berlioz path |
| http-parameters | Parameters supplied as HTTP query parameters |
| uri-parameters | Parameters extracted from the URI pattern in the path component of the URL |
| berlioz | Berlioz version and current mode |

**Schema**

DTD
```xml
<!ELEMENT header (location, path, http-parameters?, uri-parameters?, berlioz)>
```

Relax
```relax
element header {
  (location, path, http-parameters?, uri-parameters?, berlioz)
}
``` 

## Element: location

The location element contains the URL to the current service split into its different components so that it can be easily extracted in XSLT.

```xml
<location scheme="http"
            host="example.org"
            port="80"
            path="/search.html"
           query="q=test" 
            base="http://example.org"
>http://example.org/search.html?q=test</location>
```

**Attributes**

| name | description |
| --- | --- |
| scheme | The scheme component of the URL: http or https |
| host | The host component of the URL |
| port | The actual port number for the URL even if default port is used (e.g. 80 or 443) |
| path | The path component of the URL |
| query | The query component of the URL (without the '?') |
| base | The scheme, host, port that can be used to reconstruct URLs easily. |

**Schema**

DTD
```xml
<!ELEMENT location                                               ( #PCDATA ) >
<!ATTLIST location  scheme              CDATA                   #REQUIRED
                    host                CDATA                   #REQUIRED   
                    port                CDATA                   #REQUIRED
                    path                CDATA                   #REQUIRED
                    query               CDATA                   #REQUIRED
                    base                CDATA                   #REQUIRED >
```

Relax
```relax
element location {
  attribute scheme { "http" | "https"},
  attribute host { xs:string },
  attribute port { xs:integer },
  attribute path { xs:string },
  attribute query { xs:string },
  attribute base { xs:string },
  text
}
``` 

## Element: path

The path element splits the path component of the URL to expose what part was used to match against the URI pattern (attribute info) and which part  was used for selecting the template (attribute prefix or extension).

Whether the path element will include the prefix or the extension element is based on the Berlioz Servlet mapping and is fixed for the entire application. In the standard mapping, the extension attribute is used.

```xml
<path info="/search" extension=".html"/>
```

**Attributes**
| name | description |
| --- | --- |
| info | The part of the path that is matched against the URI pattern for selecting the service |
| prefix | The prefix of the path used for template selection |
| extension | The suffix (i.e. extension) of the path used for template selection |

**Schema**

DTD

```xml
<!ELEMENT path                                                   ( EMPTY ) >
<!ATTLIST path  info                     CDATA                   #REQUIRED
                prefix                   CDATA                   #REQUIRED
                extension                CDATA                   #REQUIRED >
```

Relax

```relax
element path {
  attribute info { xs:string },
  attribute prefix { xs:string }?,
  attribute extension { xs:integer }?
}
``` 

## Element: http-parameters

The wrapper for the HTTP parameters.

They can be received as part of:
- the query component of the URL (e.g. via method GET)
- and/or the application/x-www-form-urlencoded content (e.g. via POST method)

When multiple parameters have the same name, they are provided in the order they are specified in the query.

**Example**

If the URL sent was /search.html?q=test, than the header will include the following:
```xml
<http-parameters>
   <parameter name="q">test</parameter>
</http-parameters>
```

**Elements**

| name | description |
| --- | --- |
| parameter | individual parameters |

**Schema**

DTD
```xml
<!ELEMENT http-parameters                                     ( parameter* ) >
```

Relax
```relax
element http-parameters {
  parameter*
}
``` 

## Element: uri-parameters

The wrapper for the parameters included in the path component of the URL and extracted from URI pattern matching.

**Example**

If a service matches `/accounts/{account}`, and the URL sent was `/account/jsmith.html`, than the header will include the following:

```xml
<uri-parameters>
   <parameter name="account">jsmith</parameter>
</uri-parameters>
```

**Elements**

| name | description |
| --- | --- |
| parameter | individual parameters |

**Schema**

DTD
```xml
<!ELEMENT uri-parameters                                     ( parameter* ) >
```

Relax
```relax
element uri-parameters {
  parameter*
}
``` 

## Element: parameter

URI and HTTP parameters are included in the header as parameter elements.

> Note: Characters are properly escaped so that they produce valid XML.

**Examples**
```xml
<parameter name="email">test@example.org</parameter>
```
```xml
<parameter name="id">87253402537</parameter>
```
```xml
<parameter name="hack"><script src="alert()"/&gt;</parameter>
```

**Attributes**

| name | description |
| --- | --- |
| name | The name of the parameter |


**Schema**

DTD
```xml
<!ELEMENT parameter                                            ( #PCDATA ) >
<!ATTLIST parameter name                CDATA                    #REQUIRED >
```

Relax
```relax
element parameter {
  attribute name { xs:string},
  text
}
``` 

## Element: berlioz

The berlioz element provides information about the current version and mode of Berlioz in the application. These valued are fixed while the application is running.

**Examples**

```xml
<berlioz version="0.10.2" mode="local"/>
```

**Attributes**

| name | description |
| --- | --- |
| version | The version of Berlioz in use |
| mode | The current mode for the application |


**Schema**

DTD
```xml
<!ELEMENT berlioz                                                  ( EMPTY ) >
<!ATTLIST berlioz version               CDATA                    #REQUIRED
                  mode                  CDATA                    #REQUIRED >
```

Relax
```xml
element berlioz {
  attribute version { xs:string},
  attribute mode { xs:string }
}
```

## Element: content

Each content element corresponds to a generator in the matching service.

The generator, name and target attributes correspond exactly to the same attributes on the generator element in the services.xml.

The etag and status attributes are specified after the generator has been invoked.

Additional profiling attributes are added only when the Berlioz parameter berlioz-profile is specified and set to true. These should not be used in production.

**Examples**
```xml
<content generator="org.example.GetUser"
              name="user"
            target="header"
              etag="gH7rtA83BjxpwJt032"
            status="ok">
  ...
</content>
```

**Attributes**

| name | description |
| --- | --- |
| generator |The full name of the Java class of the ContentGenerator instance |
| name | The name for the generator |
| target | The target for the generator |
| status | The status after the generator was invoked |
| etag | The etag of the response if the generator is Cacheable |
| profile-etag | The time in ms taken to generate the etag for the response of the generator |
| profile-content | The time in ms taken to generate the response content of the generator |
| profile | The time in ms taken by the generator to process (etag+content) |

**Schema**

DTD
```xml
<!ELEMENT content                                                 ( EMPTY ) >
<!ATTLIST content generator            CDATA                    #REQUIRED
                  name                 CDATA                    #REQUIRED
                  target               CDATA                    #REQUIRED
                  status               CDATA                    #REQUIRED
                  etag                 CDATA                    #REQUIRED
                  mode                 CDATA                    #REQUIRED
                  profile-etag         CDATA                    #REQUIRED
                  profile-content      CDATA                    #REQUIRED
                  profile              CDATA                    #REQUIRED
 >
```

Relax
```relax
element berlioz {
  attribute generator { xs:string},
  attribute name { xs:string },
  attribute target { xs:string },
  attribute status { xs:string },
  attribute etag { xs:string },
  attribute profile-etag { xs:string },
  attribute profile-content { xs:string },
  attribute profile { xs:string },
  any
}
```