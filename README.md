# Pluxee Benefits — MoneyMoney-Erweiterung

Pluxee-Benefits (Saldo und Umsätze) in MoneyMoney.

Version: **1.01**
Voraussetzung: **MoneyMoney ≥ 2.5.2** (PKCE nutzt `MM.sha256` / `MM.hexToBin` / `MM.base64urlencode` / `MM.random`)
Repository: https://github.com/rosch100/Pluxee-MoneyMoney
Gemeinsame Infos: https://github.com/rosch100/moneymoney-extensions

## Installation

Datei (inkl. MoneyMoney Signatur, wie auf moneymoney-app.com):
[Pluxee Benefits.lua](https://raw.githubusercontent.com/rosch100/Pluxee-MoneyMoney/main/Pluxee%20Benefits.lua)

Datei nach
`~/Library/Containers/com.moneymoney-app.retail/Data/Library/Application Support/MoneyMoney/Extensions`
**kopieren** (keine Hardlinks — die Sandbox lädt sie oft nicht), oder im Klon
`./link_ext.sh` ausführen. Danach MoneyMoney neu starten.

Entwicklungs-Plugins ohne gültige Signatur: MoneyMoney-**Beta**, Signaturprüfung unter
*MoneyMoney → Einstellungen → Erweiterungen* ausschalten.

## Einrichten

*Konto hinzufügen* → *Andere* (nicht IBAN/BLZ) → **Pluxee Benefits**.

Benutzername = E-Mail. Passwort nur setzen, wenn das Portal danach fragt;
sonst kann das Feld leer bleiben. Captcha und E-Mail-Code erscheinen bei Bedarf
in MoneyMoney — den Code aus der E-Mail eingeben.

Mehrere Logins: je einen Bankzugang mit eigener E-Mail anlegen.

## Nutzung

Jeder Benefit erscheint als eigenes Konto. Bei mehreren Benefits mit gleicher
Kartennummer unterscheidet MoneyMoney sie anhand des Namens bzw. der letzten
Ziffern.

Nur bestätigte Umsätze werden übernommen. Spätere Abrufe nutzen die gespeicherte
Anmeldung, bis erneut Captcha oder Code nötig sind.

## Fehler & Ideen

Issues bitte über GitHub melden:
[Neues Issue](https://github.com/rosch100/Pluxee-MoneyMoney/issues/new/choose).
Keine MoneyMoney-Logdateien anhängen — Details stehen im Bug-Formular.

## Buy me a coffee

Gefällt dir diese Erweiterung? Dann lade mich gerne auf einen Kaffee ein! ☕ Deine Unterstützung hilft mir dabei, weiter an coolen Features zu arbeiten.

[![Buy Me A Coffee](https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=rosch100&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff)](https://buymeacoffee.com/rosch100)

## Lizenz

MIT — siehe [LICENSE](LICENSE).
