# Coding Standard für Emvicy3

Diese Dokumentation beschreibt die in `application/library/*` erkennbaren PHP-Konventionen. Emvicy enthält sowohl neuere als auch ältere und generierte Dateien. Bei Änderungen hat deshalb das Muster der betroffenen Komponente Vorrang; neue Codeabschnitte sollen die unten beschriebenen Konventionen konsistent anwenden.

## Inhaltsverzeichnis

- [Dateien, Klassen und Namespaces](#dateien-klassen-und-namespaces)
- [Methoden](#methoden)
- [Namenskonventionen](#namenskonventionen)
- [Klammersetzung](#klammersetzung)
- [Einrückung](#einrückung)
- [Zeilenabstände](#zeilenabstände)
- [PHPDoc und Typen](#phpdoc-und-typen)

## Dateien, Klassen und Namespaces

- Eine PHP-Datei enthält in der Regel eine zentrale Klasse, ein Interface oder ein Trait. Der Dateiname entspricht exakt dem Namen des Typs und verwendet dieselbe Groß-/Kleinschreibung, zum Beispiel `Application.php` für `MVC\Application`.
- Der Namespace folgt der Verzeichnisstruktur unter `application/library`. So liegt `MVC\MVCAbstract\AbstractRouteConcrete` in `MVC/MVCAbstract/AbstractRouteConcrete.php`.
- Typnamen verwenden PascalCase: `Application`, `AbstractRouteConcrete`, `TraitDbInit`.
- Abstract-Klassen tragen in vorhandenen Komponenten häufig das Präfix `Abstract`; Interfaces das Präfix `Interface`; Traits je nach Komponente `Trait`. Diese Präfixe sind Teil des bestehenden Emvicy-Namensschemas.
- Deklarationen sind explizit: `abstract class`, `interface` und `trait`. Sichtbarkeit von Klassenmitgliedern wird angegeben (`public`, `protected`, `private`).
- Bestehende Dateien enthalten meist einen PHP-Dateikopf mit Dateiname, Paket, Copyright, Autor und Lizenz. Bei neuen Dateien den Kopf des nächstliegenden Typs übernehmen und sachlich anpassen.

## Methoden

- Methoden werden normalerweise in lowerCamelCase benannt, etwa `initSession()` oder `recursiveFind()`.
- Emvicy besitzt außerdem etablierte API- und Generatornamen mit Unterstrichen oder Großschreibung, darunter `get_MVC_*()`, `set_aRoute()` und HTTP-Methoden wie `GET()`. Bei Erweiterungen dieser APIs das vorhandene Schema beibehalten.
- Konstruktoren heißen `__construct()`. Magische Methoden behalten die von PHP vorgegebenen Namen und Signaturen.
- Die Sichtbarkeit steht vor `static` und dem Funktionsnamen, zum Beispiel `public static function initSession()`.
- Parameter und Rückgaben sollen, wo die bestehende API es zulässt, native Typdeklarationen tragen. Optionale Werte erhalten einen Default-Wert; nullable Typen werden passend zur tatsächlichen Null-Zulässigkeit angegeben.
- Namen sollen die Aufgabe und den Inhalt ausdrücken. Für lokale Hilfslogik kurze, aber aussagekräftige Namen verwenden und bestehende Bezeichner nicht beiläufig umbenennen.

## Namenskonventionen

Emvicy verwendet überwiegend beschreibende Präfixe, die den Typ oder die Rolle eines Bezeichners erkennen lassen. Die Präfixe sind Teil der Projektkonvention und sollen in bestehendem Code beibehalten werden.

| Präfix | Übliche Bedeutung | Beispiel |
| --- | --- | --- |
| `s` | String | `$sRoute`, `$sMessage` |
| `i` | Integer | `$iIndex`, `$iLimit` |
| `b` | Boolean | `$bInit`, `$bReverse` |
| `a` | Array | `$aConfig`, `$aRoute` |
| `o` | Objekt | `$oSession`, `$oDTValue` |
| `m` | Gemischter oder nicht enger festgelegter Wert | `$mValue`, `$mData` |
| `f` | Fließkommazahl  | `$fMicrotime` |
| `c` | Callable / Closure | `$cClosure = function() {…}` |
| `r` | Resource | `$rFile = fopen("test.txt", "w");` |
| `h` | Handle | `$hCurl = curl_init();` |
| `e` | Enum-Wert | `$eRequestMethod` |

Variablen, Parameter und Eigenschaften beginnen mit `$`; lokale und Instanzbezeichner verwenden in der Regel das Präfixschema plus einen verständlichen Namen. Konstanten werden in Großbuchstaben geschrieben, häufig mit Unterstrichen, zum Beispiel `CASE_LOWER` oder `DTHASH`. Bei bereits vorhandenen abweichenden Konstantennamen das lokale Muster fortführen.

## Klammersetzung

- Klassen-, Interface-, Trait-, Methoden- und Kontrollflussklammern beginnen üblicherweise in einer neuen Zeile (Allman-Stil):

  ```php
  if (true === $bEnabled)
  {
      runTask();
  }
  ```

- Bei Closures steht die öffnende Klammer direkt hinter der Parameterliste auf derselben Zeile:

  ```php
  $cClosure = function (string $sValue) {
      return trim($sValue);
  };
  ```

- `else`, `elseif` und `catch` folgen dem schließenden Block in einer neuen Zeile. Kontrollflussblöcke erhalten auch bei einer einzelnen Anweisung Klammern.
- Bei anonymen Klassen, Attributen und mehrzeiligen Funktionsaufrufen die Syntax klar an der umgebenden Datei ausrichten.

## Einrückung

- Standard: Vier Leerzeichen pro Ebene.
- In älteren und generierten Klassen kommen Tabs sowie andere Formatierungen vor. Bestehende Bereiche nicht allein für eine Formatangleichung umformatieren; bei einer gezielten Änderung das direkte Umfeld beachten.
- Inhalte innerhalb von Klassen, Methoden, Kontrollflussblöcken und Closures werden jeweils um eine Ebene eingerückt.
- Mehrzeilige Argumentlisten und Arrays werden so ausgerichtet, dass Elemente klar erkennbar bleiben. Benannte Argumente werden dort verwendet, wo sie in der jeweiligen Komponente bereits zum Muster gehören.

## Zeilenabstände

- Zwischen Namespace-Importen und Typdeklaration steht eine Leerzeile.
- Eigenschaften, Methoden und logisch getrennte Abschnitte einer Klasse werden durch Leerzeilen getrennt. PHPDoc steht direkt oberhalb des zugehörigen Elements.
- Vor einer Kontrollflussanweisung und nach ihrem abgeschlossenen Block steht jeweils eine Leerzeile, wenn davor oder danach weitere Anweisungen im selben Block folgen. Zwischen Bedingung und öffnender Klammer steht keine Leerzeile.
- Innerhalb eines Blocks keine Leerzeile direkt nach der öffnenden oder direkt vor der schließenden Klammer ergänzen, sofern der bestehende Abschnitt kein bewusst abgesetztes Layout nutzt.
- Keine Leerzeilen in eine mehrzeilige Signatur oder einen zusammengehörigen Ausdruck einfügen, wenn dadurch die Struktur schwerer lesbar wird.

## PHPDoc und Typen

- PHPDoc-Blöcke verwenden `/** ... */` und beschreiben Parameter, Rückgaben, Ausnahmen und Beispiele, wenn diese Information für die API oder den Aufruf relevant ist.
- PHPDoc ergänzt native Typen, statt ihnen zu widersprechen. Bei Arrays einen Elementtyp angeben, beispielsweise `array<array-key, mixed>` oder einen engeren Typ, wenn die Implementierung ihn belegt.
- `@param`-Tags müssen exakt die Namen der tatsächlichen Parameter verwenden. Rückgabetypen und Nullable-Angaben müssen zum Verhalten der Methode passen.
- Ausnahmen mit `@throws` dokumentieren, wenn sie Teil des bekannten Verhaltens sind oder bereits im betreffenden Bereich dokumentiert werden.
- PHPStan-Konfiguration und das in `AGENTS.md` festgelegte Mindestlevel beachten. Fehler an der Ursache beheben und Typinformationen nicht nur zur Unterdrückung einer Meldung ergänzen.

