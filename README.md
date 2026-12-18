# zugferd-client

[![PyPI version](https://img.shields.io/badge/pypi-v0.2.2-blue.svg)](https://pypi.org/project/zugferd-client/)
[![andregrunert-ctrl/zugferd-api-examples MCP server](https://glama.ai/mcp/servers/andregrunert-ctrl/zugferd-api-examples/badges/score.svg)](https://glama.ai/mcp/servers/andregrunert-ctrl/zugferd-api-examples)
[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://pypi.org/project/zugferd-client/)
[![MCP Server](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-green.svg)](https://e-rechnung-cloud.de)
[![Online Validator](https://img.shields.io/badge/Online%20Validator-Kostenlos%20testen-success.svg)](https://e-rechnung-cloud.de/validator)
[![Live API Health Check](https://github.com/andregrunert-ctrl/zugferd-api-examples/actions/workflows/health-check.yml/badge.svg)](https://github.com/andregrunert-ctrl/zugferd-api-examples/actions/workflows/health-check.yml)
[![Standard](https://img.shields.io/badge/Standard-EN%2016931%20%7C%20ZUGFeRD%202.2-blue)](https://e-rechnung-cloud.de)
[![Format](https://img.shields.io/badge/Format-PDF%2FA--3%20%2B%20Factur--X-purple)](https://e-rechnung-cloud.de)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

[![45-Sekunden Video Showcase (1080p)](docs/showcase_video_banner.png)](https://youtu.be/xkDNnPjQxRo)

Der offizielle, leichtgewichtige Python-Client für die [E-Rechnung API](https://e-rechnung-cloud.de). 

> 🔍 **Kostenloser Online-Validator:** Teste und validiere deine ZUGFeRD- & XRechnung-Dateien direkt im Browser ohne Registrierung: [e-rechnung-cloud.de/validator](https://e-rechnung-cloud.de/validator)
>
> ☁️ **Try it live without coding in the Apify Cloud:** Nutze die ZUGFeRD & XRechnung E-Invoice Suite direkt als Cloud-Actor ohne eigene Code-Umgebung: [apify.com/AGrunert/german-e-invoice-zugferd-xrechnung-suite](https://apify.com/AGrunert/german-e-invoice-zugferd-xrechnung-suite)

Erstelle, verarbeite und validiere rechtskonforme elektronische Rechnungen nach **EN 16931** (ZUGFeRD 2.2 / Factur-X & XRechnung) mit nur 3 Zeilen Python-Code.

---

## 📦 Installation

```bash
pip install zugferd-client
```

*(Erfordert Python >= 3.8 und hat keine schweren C-Bibliotheks-Abhängigkeiten).*

---

## ⚡ Schnellstart

Dank des integrierten öffentlichen Test-Keys kannst du sofort ohne API-Key oder Registrierung loslegen:

```python
from zugferd_client import ZugferdClient

# Initialisierung (ohne Argumente wird automatisch der kostenlose Test-Key genutzt)
client = ZugferdClient()

# 1. ZUGFeRD PDF/A-3 Rechnung generieren
pdf_bytes = client.generate_invoice({
    "invoice_number": "RE-2026-001",
    "issue_date": "2026-10-09",
    "seller": {
        "name": "Muster GmbH",
        "street": "Hauptstraße 1",
        "city": "Berlin",
        "zip_code": "10115",
        "country": "DE",
        "vat_id": "DE123456789",
        "iban": "DE12345678901234567890"
    },
    "buyer": {
        "name": "Kunden AG",
        "street": "Nebenstraße 2",
        "city": "München",
        "zip_code": "80331",
        "country": "DE"
    },
    "line_items": [
        {
            "description": "Software-Entwicklung & Beratung",
            "quantity": 10,
            "unit_price": 120.00,
            "tax_rate_percent": 19
        }
    ]
}, output_path="rechnung.pdf")

print("✅ ZUGFeRD-Rechnung erfolgreich gespeichert!")

# 2. Vorhandene Rechnung auf EN 16931 Konformität validieren
report = client.validate("rechnung.pdf")
print("Ist konform:", report.is_valid)
print("Format:", report.format_detected)
```

---

## 🛠️ Funktionen & Methoden

### 1. Rechnungs-PDF generieren (`generate_invoice`)
Erstellt ein vollständiges, druckfertiges deutsches Rechnungs-PDF (PDF/A-3) mit unsichtbar eingebetteter `factur-x.xml` nach europäischer Norm EN 16931.

```python
pdf_bytes = client.generate_invoice(invoice_data, output_path="meine_rechnung.pdf")
```

### 2. ZUGFeRD in bestehendes Kunden-PDF einbetten (`embed_invoice`)
Hast du bereits ein fertiges PDF-Design (z. B. aus InDesign, WeasyPrint oder ReportLab)? Bette das EN 16931 XML verlustfrei ein:

```python
pdf_bytes = client.embed_invoice(
    pdf_file="vorlage.pdf",
    invoice_data=invoice_data,
    output_path="fertige_zugferd_rechnung.pdf"
)
```

### 3. XRechnung XML generieren (`generate_xrechnung`)
Erstellt eine reine EN 16931 XML-Datei (ohne visuelles PDF) – gesetzlich vorgeschrieben für Bundesbehörden und B2G in Deutschland (unterstützt `buyer_reference` / Leitweg-ID `BT-10`).

```python
invoice_data["buyer_reference"] = "04011000-1234512345-06"  # Leitweg-ID (BT-10)
xml_string = client.generate_xrechnung(invoice_data, output_path="xrechnung.xml")
```

### 4. PDF oder XML validieren (`validate`)
Prüft PDF/A-3 Konformität, XMP-Metadaten, strukturelle Pflichtknoten und führt eine offizielle XSD-Schemaprüfung durch.

```python
result = client.validate("eingangsrechnung.pdf")

if result.is_valid:
    print(f"Gültige E-Rechnung ({result.format_detected})")
else:
    print("Fehler gefunden:", result.errors)
```

### 5. Guthaben abfragen (`get_billing_status`)
Fragt das verbleibende Dokumenten-Guthaben deines Keys ab:

```python
status = client.get_billing_status()
print(f"Verbleibende Dokumente: {status.credits_remaining}")
```

### 6. Leitweg-ID prüfen & berechnen (`calculate_leitweg_id`)
Prüft eine bestehende deutsche Leitweg-ID oder berechnet die 2-stellige Prüfziffer nach ISO/IEC 7064 MOD 97-10:

```python
result = client.calculate_leitweg_id("04011000-1234512345-06")
print(result["is_valid"])  # True
print(result["region"])    # Freie Hansestadt Bremen (04)
```

---

## 🤖 MCP-Server (Model Context Protocol für KI-Assistenten)

`zugferd-client` bringt einen integrierten **MCP-Server** (Model Context Protocol) mit. Damit können KI-Assistenten (**Claude Desktop**, **Cursor**, **Antigravity**, **Cline**, **Windsurf**) E-Rechnungen eigenständig erstellen, validieren und Leitweg-IDs prüfen.

### Konfiguration in Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "zugferd": {
      "command": "zugferd-mcp",
      "env": {
        "ZUGFERD_API_KEY": "zg_test_ouroboros_001"
      }
    }
  }
}
```

Oder alternativ direkt via Python:
```json
{
  "mcpServers": {
    "zugferd": {
      "command": "python",
      "args": ["-m", "zugferd_client.mcp"],
      "env": {
        "ZUGFERD_API_KEY": "zg_test_ouroboros_001"
      }
    }
  }
}
```

### Verfügbare MCP-Tools:
* `validate_invoice`: Validiert PDFs oder XMLs zu 100 % flüchtig im RAM (DSGVO-konform, kein Speichern auf Festplatte).
* `calculate_leitweg_id`: Berechnet und validiert die 2-stellige Prüfziffer (ISO 7064 MOD 97-10) und decodiert das Bundesland.
* `generate_zugferd_invoice`: Erzeugt vollwertige ZUGFeRD 2.2 / Factur-X PDF/A-3 Dokumente nach EN 16931.
* `generate_xrechnung`: Erzeugt behördenkonforme XRechnung (CII XML) für B2G.
* `check_billing_status`: Fragt verbleibendes Dokumenten-Guthaben und Status des API-Keys ab.

---

## 🔑 Eigener API-Key & Produktion (Sofort-Upgrade ohne Abo)

Für produktive Rechnungen **ohne Test-Wasserzeichen** und mit vollem Rate-Limit (`100 Req/Min`) holst du dir in 30 Sekunden deinen persönlichen API-Key (z. B. **100 Rechnungen für 10 € Prepaid – kein Abo!**) unter [e-rechnung-cloud.de/#pricing](https://e-rechnung-cloud.de/#pricing) und übergibst ihn per Umgebungsvariable `ZUGFERD_API_KEY`:

```bash
export ZUGFERD_API_KEY="zg_live_..."
```

```python
client = ZugferdClient(api_key="zg_live_...")
```

---

## 🌐 Nützliche Links

* **Live-Web-Validator:** [https://e-rechnung-cloud.de/validator](https://e-rechnung-cloud.de/validator) (Kostenlos EN 16931 & ZUGFeRD im Browser prüfen)
* **Leitweg-ID Prüfer & Generator:** [https://e-rechnung-cloud.de/leitweg-id](https://e-rechnung-cloud.de/leitweg-id) (ISO 7064 MOD 97-10 & Bundesland-Erkennung)
* **Wissens-Hub & Praxis-Guides:** [https://e-rechnung-cloud.de/wissen](https://e-rechnung-cloud.de/wissen) (DATEV, XRechnung REST API, Fehlercodes)
  * [DATEV E-Rechnung & ZUGFeRD API Guide](https://e-rechnung-cloud.de/wissen/datev-e-rechnung-zugferd-api)
  * [XRechnung REST API Guide](https://e-rechnung-cloud.de/wissen/xrechnung-rest-api)
  * [ZUGFeRD Python API erstellen](https://e-rechnung-cloud.de/wissen/zugferd-python-api-erstellen)
* **Interaktive API-Dokumentation (Swagger):** [https://e-rechnung-cloud.de/docs](https://e-rechnung-cloud.de/docs)
* **Preise & Tarife:** [https://e-rechnung-cloud.de/#pricing](https://e-rechnung-cloud.de/#pricing)
* **Offizielle Make.com App:** [E-Rechnung Cloud (ZUGFeRD & XRechnung) im Make-Verzeichnis](https://www.make.com/integrations) *(verifizierte App in allen Make-Zonen: Create a ZUGFeRD invoice, Validate an e-invoice, Make an API call)*
* **Tutorials:**
  * [Python ZUGFeRD Guide](https://e-rechnung-cloud.de/tutorials/python-zugferd)
  * [Make.com No-Code Guide](https://e-rechnung-cloud.de/tutorials/make-zugferd)
  * [n8n Automation Guide](https://e-rechnung-cloud.de/tutorials/n8n-e-rechnung)
  * [PHP / Laravel Guide](https://e-rechnung-cloud.de/tutorials/php-zugferd)
  * [WooCommerce & Shopify Guide](https://e-rechnung-cloud.de/tutorials/woocommerce-e-rechnung)
  * [Power Automate Guide](https://e-rechnung-cloud.de/tutorials/power-automate-zugferd)

### 🛠️ Keine Zeit für eigenes Mapping? Schlüsselfertige Einrichtung zum Festpreis

Wir richten die ZUGFeRD- & XRechnung-Anbindung (EN 16931) für deinen Shop, dein ERP oder deinen Make-/n8n-Workflow schlüsselfertig ein – inklusive 3 validierter Musterrechnungen und 100 Dokumenten Startguthaben (Paket A ab 590 € / Paket B ab 1.190 €). **0 € Anzahlung:** Du zahlst erst, nachdem du deine fertige Ergebnis-Vorschau geprüft hast. Buchungsstart ab 01.01.2027 – [jetzt unverbindlich Januar-Slot vormerken](https://e-rechnung-cloud.de/#integrations-packages).

> 💡 **Nur einzelne Rechnungen ohne eigenen Code konvertieren oder prüfen?** [Direkt-Service auf Fiverr beauftragen →](https://www.fiverr.com/andre_grunert/convert-and-validate-pdf-invoices-into-german-zugferd-and-xrechnung)

---

## 🇬🇧 English Overview & Features

`zugferd-client` is the official Python SDK for the [E-Rechnung API](https://e-rechnung-cloud.de), designed to simplify European e-invoicing compliance under **EN 16931**:

* **Hybrid PDF/A-3 Generation:** Create invoices with embedded `factur-x.xml` (ZUGFeRD 2.2 / Factur-X) in MINIMUM, BASIC, EN 16931 (COMFORT), or EXTENDED profiles.
* **XRechnung (XML-only):** Generate pure CII XML required for German public sector mandates (B2G).
* **Validation Engine:** Validate incoming PDF/A-3 and XML invoices against official XSD schemas and EN 16931 business rules.
* **Free Online Validator:** Test your invoices instantly in your browser at [e-rechnung-cloud.de/validator](https://e-rechnung-cloud.de/validator).
* **Official Make.com App:** Use our verified app **„E-Rechnung Cloud (ZUGFeRD & XRechnung)“** directly across all Make zones via the [Make Integrations Directory](https://www.make.com/integrations) (*Create a ZUGFeRD invoice*, *Validate an e-invoice*, *Make an API call*).
* **Zero Heavy Dependencies:** Pure Python package with fast HTTP client and typed models.

### 🛠️ Done-For-You Integration Setup (Fixed Price, 0 € Deposit)

Prefer a turnkey setup instead of building the CSV/JSON mapping or Make/n8n/WooCommerce flow yourself? We configure and validate your EN 16931 / ZUGFeRD / XRechnung pipeline end-to-end (including 3 validated sample invoices and 100 starter credits, starting at 590 €). **0 € upfront deposit** – pay only after reviewing your working preview. Available from Jan 1, 2027: [Reserve a January onboarding slot](https://e-rechnung-cloud.de/#integrations-packages).

> 💡 **Just need ad-hoc invoice conversions or validation without writing code?** [Order directly on Fiverr →](https://www.fiverr.com/andre_grunert/convert-and-validate-pdf-invoices-into-german-zugferd-and-xrechnung)

---

## 📄 Lizenz

MIT License - Siehe [LICENSE](LICENSE) für Details.

---

## ⚖️ Markenhinweis & Disclaimer

ZUGFeRD ist eine eingetragene Marke der **AWV e.V.** (*Arbeitsgemeinschaft für wirtschaftliche Verwaltung e.V.*) / FeRD. Dieses Projekt (`zugferd-client`) ist ein unabhängiges Open-Source-Projekt und steht in keiner geschäftlichen oder offiziellen Verbindung zur AWV e.V. oder dem Forum elektronische Rechnung Deutschland. Die Nennung der Marke erfolgt ausschließlich zur beschreibenden Angabe der Formatkompatibilität im Sinne von § 23 Abs. 1 Nr. 3 MarkenG.
