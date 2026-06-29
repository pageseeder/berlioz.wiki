
## 1. Overview

Berlioz has two distinct error layers. The **generator layer** handles exceptions thrown during content generation (within the XML pipeline). The **framework layer** handles everything the generator layer cannot: no matching service, XSLT failures, configuration errors, or uncaught generator exceptions when catch mode is off.

---

## 2. Configuration Options

All options are set in `WEB-INF/config/config.xml` (or a `.properties` file) using the property name.

### `berlioz.errors.handle` — `ERROR_HANDLER`

**Type:** boolean | **Default:** `true`

Controls where errors go when the framework needs to report one.

- `true` — Berlioz handles it internally, dispatching to `ErrorHandlerServlet` (HTML/XML) or writing `application/problem+json` directly (JSON-typed servlets)
- `false` — delegates to the servlet container via `res.sendError()`, letting `web.xml` `<error-page>` entries take over

| Development | Production |
|---|---|
| `true` | `false` (prefer custom `web.xml` error pages) |

### `berlioz.errors.generator-catch` — `ERROR_GENERATOR_CATCH`

**Type:** boolean | **Default:** `true`

Controls whether generator exceptions are caught by Berlioz or re-thrown.

- `true` — exceptions are caught, converted to a `<problem>` element inline in the XML, and the XSLT pipeline continues
- `false` — exceptions propagate; the servlet layer calls `sendError()` and the XSLT pipeline is bypassed

| Development | Production |
|---|---|
| `false` (see all errors immediately) | `true` (degrade gracefully) |

> **Note:** `HttpException` subclasses (`InvalidParameterException`, `UpstreamException`, custom) are **always** caught and converted regardless of this setting. The flag only affects `Exception`/`BerliozException`.

### `berlioz.errors.detail` — `ERROR_DETAIL`

**Type:** string | **Default:** `"full"`

Controls how much diagnostic information is included in error responses. Applies to both the legacy format and the RFC 9457 problem format.

| Value | What is included |
|---|---|
| `full` | Stack trace, cause chain, HTTP headers, HTTP parameters |
| `standard` | Exception class and message only, no stack trace |
| `minimal` | HTTP status, title, and message only — no exception info |

| Development | Production |
|---|---|
| `full` | `minimal` |

> **Security note:** `minimal` is the safe-by-default fallback. Any unrecognised value also resolves to `MINIMAL`.

### `berlioz.errors.problem` — `ERROR_PROBLEM_FORMAT`

**Type:** boolean | **Default:** `false`

When `true`, `ErrorHandlerServlet` emits an RFC 9457 `<problem>` XML document instead of the legacy `<server-error>` / `<client-error>` format.

Both formats are handled by the built-in failsafe XSLT, so switching does not break error page rendering. The advantage of `true` is a machine-readable, standard format for APIs.

| Development | Production |
|---|---|
| `true` (recommended for new projects) | `true` (recommended for new projects) |

> **Backward compatibility:** defaults to `false` to avoid breaking applications that consume the legacy XML in their own XSLT templates.

### `berlioz.errors.stylesheet` — `ERROR_STYLESHEET`

**Type:** string | **Default:** `""` (empty — use built-in failsafe)

Path relative to `WEB-INF` of a custom XSLT stylesheet for rendering error pages. Only used by `ErrorHandlerServlet` (the HTML/XML path).

**Fallback chain:**
1. `WEB-INF/<configured-value>` — if set and the file exists and is readable
2. Built-in classpath template (`org/pageseeder/berlioz/xslt/failsafe-error-html.xsl`)
3. Raw XML — if neither template loads (content type becomes `application/xml` or `application/problem+xml`)

| Development | Production |
|---|---|
| `""` (use built-in) | `xslt/error.xsl` (branded error page) or `""` |

---

## 3. Error Paths

### 3.1 Generator-Level Errors (Inside the Pipeline)

When a generator throws an exception, `XmlResponse` catches it and converts it to a `ProblemDetails` object. The XSLT pipeline still runs.

**Exception → Problem mapping:**

| Exception | HTTP Code | Problem type URN |
|---|---|---|
| `InvalidParameterException` | 400 | `urn:berlioz:problem:invalid-parameter` |
| `UpstreamException` | 502 | `urn:berlioz:problem:upstream-error` |
| Any `HttpException` subclass | Code from `getHttpCode()` | `urn:berlioz:problem:http-signal` |
| Any other `Exception` | 500 | `urn:berlioz:problem:generator-error` |

For **non-direct services**, the problem is serialised as an inline `<problem>` element inside the `<content>` wrapper element — the full XML document including other generators is still passed to XSLT.

For **direct services** (single generator, no envelope), the problem becomes the entire response document. Content type is `application/problem+xml`.

If `ERROR_GENERATOR_CATCH=false` and the exception is not an `HttpException`, the exception is re-thrown and the framework calls `sendError()` instead.

### 3.2 Framework-Level Errors (Outside the Pipeline)

These include: service not found (404), method not allowed (405), XSLT transformation failure (503), configuration errors (503), and lifecycle errors. All go through `BerliozServlet.sendError()`.

**Decision tree inside `sendError()`:**

```
sendError() called
├── Already in error dispatch? (ERROR_STATUS_CODE attribute set)
│   └── Always: set attributes → dispatch to ErrorHandlerServlet
├── ERROR_HANDLER = false?
│   └── res.sendError(code, message)  →  web.xml error-page handles it
├── Servlet media type is JSON?
│   └── Write application/problem+json directly  (no XSLT)
└── Default (HTML/XML servlets):
    ├── Set ERROR_* request attributes
    └── Dispatch to ErrorHandlerServlet
        ├── resolveErrorStylesheet()
        │   ├── berlioz.errors.stylesheet configured & file exists → custom XSL
        │   └── fallback → built-in failsafe-error-html.xsl
        └── If ERROR_PROBLEM_FORMAT=true → toProblemXML()   (<problem>)
            If ERROR_PROBLEM_FORMAT=false → toLegacyXML()  (<server-error>/<client-error>)
```

### 3.3 XSLT Failure Path

When XSLT transformation fails, `BerliozServlet` calls `sendError()` with a 503 and a `BerliozErrorID` such as `berlioz-transform-not-found` or `berlioz-transform-dynamic-error`. The `ErrorHandlerServlet` picks up that ID and includes it in the error document type URI as `urn:berlioz:problem:<id-without-prefix>`.

---

## 4. Generator-Level Exception API

### Built-in exceptions (`@Beta`, `org.pageseeder.berlioz.error`)

**`InvalidParameterException`** — 400 Bad Request. Use the factory methods:

```java
// Required parameter absent
throw InvalidParameterException.required("q");

// Cannot parse value
throw InvalidParameterException.invalidFormat("page", raw, "integer");

// Value outside allowed range
throw InvalidParameterException.outOfRange("count", raw, "must be >= 1");

// Value not in allowed set
throw InvalidParameterException.notAllowed("format", raw, "json", "xml");

// Custom constraint
throw InvalidParameterException.constraintFailed("id", raw, "must be even");
```

**`UpstreamException`** — 502 Bad Gateway:

```java
throw new UpstreamException("Search index unavailable", "search-api");
throw new UpstreamException("Timed out connecting to CMS", cause);
```

**`HttpException`** (custom subclass) — any code 400–599:

```java
public class LegalHoldException extends HttpException {
  public LegalHoldException(String reason) { super(reason, 451); }
}
```

### Using `ProblemDetails` directly (generator return value)

Generators using the new `Generator` / `XmlGenerator` API can return `Response.problem(...)` instead of throwing:

```java
ProblemDetails problem = ProblemDetails.of(ContentStatus.NOT_FOUND)
    .type("urn:myapp:problem:document-not-found")
    .title("Document Not Found")
    .detail("No document with id '" + id + "' exists")
    .instance("/documents/" + id);
return Response.problem(problem);
```

Use `Problems` factory methods to get framework-standard problem types:

```java
// Inside a catch block
} catch (InvalidParameterException ex) {
  return Response.problem(Problems.forInvalidParameter(ex));
}
```

---

## 5. `BerliozErrorID` Reference

The framework attaches one of these IDs to every error it generates. They appear as the `id` attribute on legacy error elements and as the problem type URI suffix in problem format.

| ID | Situation |
|---|---|
| `berlioz-unexpected` | Catch-all for unidentified errors |
| `berlioz-services-not-found` | `services.xml` file missing |
| `berlioz-services-malformed` | `services.xml` not well-formed |
| `berlioz-services-invalid` | `services.xml` fails validation |
| `berlioz-transform-not-found` | XSLT file does not exist |
| `berlioz-transform-invalid` | XSLT file has compile errors |
| `berlioz-transform-malformed-source-xml` | Generator produced malformed XML |
| `berlioz-transform-dynamic-error` | XSLT runtime error |
| `berlioz-generator-error-unchecked` | Generator threw unchecked exception |
| `berlioz-generator-error-unforced` | Generator threw `BerliozException` |
| `berlioz-invalid-parameter` | `InvalidParameterException` |
| `berlioz-upstream-error` | `UpstreamException` |
| `berlioz-http-signal` | Custom `HttpException` subclass |

---

## 6. Recommended Settings

### Development

```xml
<!-- config.xml -->
<global-settings>
  <berlioz>
    <errors handle="true" 
            generator-catch="false"
            detail="full"
            problem="true" />
  </berlioz>
</global-settings>
```

- `generator-catch=false` — let exceptions surface immediately with full detail rather than being swallowed into a problem response
- `detail=full` — stack traces visible in the browser
- `problem=true` — modern format from the start

### Production

```xml
<global-settings>
  <berlioz>
    <errors handle="false"
            generator-catch="true"
            detail="minimal"
            problem="true"
            stylesheet="xslt/error.xsl"/>
  </berlioz>
</global-settings>
```

- `handle=false` — let the container dispatch to branded `web.xml` error pages
- `generator-catch=true` — degrade gracefully; a single generator failure does not kill the page
- `detail=minimal` — no internal info leaked to clients
- `stylesheet` — custom branded error page when Berlioz does handle an error itself

> If you do not have custom `web.xml` error pages yet, temporarily set `handle=true` in production until they are in place.

---

## 7. Error Format Reference

### Legacy format (`ERROR_PROBLEM_FORMAT=false`)

Root element is `server-error` (5xx) or `client-error` (4xx):

```xml
<?xml version="1.0"?>
<server-error http-code="500" datetime="2026-06-29T..." id="berlioz-transform-dynamic-error">
  <berlioz version="0.13.x"/>
  <title>Internal Server Error</title>
  <message>XSLT dynamic error ...</message>
  <request-uri>/home.html</request-uri>
  <servlet>BerliozServlet</servlet>
  <!-- detail=standard adds: -->
  <exception class="javax.xml.transform.TransformerException">
    <message>...</message>
  </exception>
  <!-- detail=full additionally adds: stack-trace, http-headers, http-parameters -->
</server-error>
```

### Problem format (`ERROR_PROBLEM_FORMAT=true`)

```xml
<?xml version="1.0"?>
<problem>
  <type>urn:berlioz:problem:transform-dynamic-error</type>
  <status>500</status>
  <title>Internal Server Error</title>
  <detail>XSLT dynamic error ...</detail>
  <!-- detail=standard or full adds: -->
  <exception class="javax.xml.transform.TransformerException" type="TransformerException">
    <message>...</message>
    <location line="42" column="7" system-id="/xslt/html/main.xsl"/>
    <!-- detail=full additionally adds: stack-trace, cause -->
  </exception>
</problem>
```

---

## 8. `web.xml` Integration

To use `ERROR_HANDLER=false` with container error pages, map `ErrorHandlerServlet` and add error-page entries:

```xml
<!-- Register the error handler (no URL mapping needed) -->
<servlet>
  <servlet-name>ErrorHandlerServlet</servlet-name>
  <servlet-class>org.pageseeder.berlioz.servlet.ErrorHandlerServlet</servlet-class>
  <load-on-startup>2</load-on-startup>
  <init-param>
    <!-- Extensions that keep their original extension when forwarded -->
    <param-name>forward-extensions</param-name>
    <param-value>.html,.xml</param-value>
  </init-param>
  <init-param>
    <!-- Extensions that get a 0-byte response (no error page needed) -->
    <param-name>ignore-extensions</param-name>
    <param-value>.jpg,.png,.css,.js,.ico</param-value>
  </init-param>
</servlet>

<!-- Route errors to the handler (optional — only when ERROR_HANDLER=true) -->
<error-page>
  <error-code>404</error-code>
  <location>/error.auto</location>
</error-page>
<error-page>
  <error-code>500</error-code>
  <location>/error.auto</location>
</error-page>
```

The `.auto` extension is a special Berlioz convention: `ErrorHandlerServlet` replaces it with the extension of the original request (`.html` → `/error.html`, `.xml` → `/error.xml`), so one error service can serve all formats.
