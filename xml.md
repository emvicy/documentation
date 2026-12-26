# XML

`\MVC\Xml` provides helpers for checking, converting, formatting and rewriting
XML strings.

- [isValid](#isValid)
- [toArray](#toArray)
- [beautify](#beautify)
- [replaceDC](#replaceDC)

The XML helpers use PHP's SimpleXML and DOM extensions, which are declared as
application dependencies.

---

## `isValid` <a id="isValid"></a>

Checks whether the given string can be parsed as XML. Invalid input returns
`false` and writes an Emvicy notice.

```php
Xml::isValid(string $sString = ''): bool
```

```php
use MVC\Xml;

$bValid = Xml::isValid('<root><item>value</item></root>'); // true
$bValid = Xml::isValid('<root><item></root>');             // false
```

---

## `toArray` <a id="toArray"></a>

Converts XML to an associative array using SimpleXML's JSON representation.
Attributes are returned under the key `attributes`; CDATA is included as text.
`$iKeyCase` may be `CASE_LOWER` or `CASE_UPPER` to change array key casing.
For an array result, pass valid XML whose document element contains child
elements or attributes. The method does not check the parse result; validate
untrusted or uncertain XML with `isValid()` first.

```php
Xml::toArray(string $sXml = '', ?int $iKeyCase = null): array
```

```php
$aXml = Xml::toArray(
    '<root id="42"><Name><![CDATA[A & B]]></Name></root>'
);
```

Result:

```php
[
    'attributes' => ['id' => '42'],
    'Name' => 'A & B',
]
```

To lowercase keys:

```php
$aXml = Xml::toArray('<root><Name>value</Name></root>', CASE_LOWER);
// ['name' => 'value']
```

---

## `beautify` <a id="beautify"></a>

Formats an XML string with indentation and returns the resulting XML text.
The method passes the input to `DOMDocument::loadXML()`; malformed XML can
produce parser warnings or errors.

```php
Xml::beautify(string $sXml): string
```

```php
$sXml = Xml::beautify('<root><item>value</item></root>');
```

Result:

```xml
<?xml version="1.0"?>
<root>
  <item>value</item>
</root>
```

---

## `replaceDC` <a id="replaceDC"></a>

Rewrites colon-separated prefixes in XML element and attribute names. The
input is validated first; invalid XML is returned unchanged.

```php
Xml::replaceDC(
    string $sXml = '',
    bool $bLeaveDCPre = false,
    string $sReplaceDCBy = ''
): string
```

By default, the prefix and colon are removed:

```php
$sXml = Xml::replaceDC(
    '<ns:root xmlns:ns="urn:test"><ns:item>value</ns:item></ns:root>'
);
// <root ns="urn:test"><item>value</item></root>
```

Set `$bLeaveDCPre` to `true` to keep the prefix and replace the colon with
`$sReplaceDCBy`:

```php
$sXml = Xml::replaceDC(
    '<ns:root xmlns:ns="urn:test"><ns:item>value</ns:item></ns:root>',
    true,
    '_'
);
// <ns_root xmlns_ns="urn:test"><ns_item>value</ns_item></ns_root>
```
