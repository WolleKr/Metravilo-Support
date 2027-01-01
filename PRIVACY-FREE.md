# Datenschutzhinweise für Metravilo-Free

Stand: 1. Januar 2027.

## Anbieter und Kontakt

Herausgebername im Microsoft Store: WolleKr.

Anbieter und Ansprechpartner: Wolfgang Krenn, Karlstr. 18, 08451 Crimmitschau, Deutschland.

Kontakt für Support, Datenschutz und vertrauliche Sicherheitsmeldungen:
[Metravilo@outlook.com](mailto:Metravilo@outlook.com).

Metravilo-Free ist eine lokal arbeitende Desktop-Anwendung ohne Benutzerkonto oder Cloudspeicher. Zählerstände, Ablesedaten, optionale Notizen und Einstellungen werden auf dem Gerät gespeichert. Kosten-, Tarif-, Zahlungs-, PV-, Berichts- und Exportfunktionen sind in dieser Ausgabe nicht enthalten. Diese Bereiche zeigen statische Beispielbilder mit synthetischen Daten und einen Link zur separaten Kaufversion.

## Netzwerkzugriffe

Die Oberfläche verwendet einen lokalen HTTP-Server auf der Loopback-Adresse des eigenen Geräts. Es gibt keinen eigenen Online-Updater. Microsoft Store verwaltet Updates der Store-Ausgabe. Beispielbilder werden mitgeliefert und nicht aus dem Internet nachgeladen.

Beim Öffnen eines Store-, Support- oder Dokumentationslinks wird die jeweilige externe Seite aufgerufen. Dabei fallen technisch unter anderem IP-Adresse und Anfragemetadaten beim jeweiligen Anbieter an. Der Kauf-Link enthält keine Zählerstände oder Verbrauchsdaten. Für GitHub gilt die [GitHub-Datenschutzerklärung](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Microsoft Store und WebView2 sind Microsoft-Komponenten; deren Datenverarbeitung richtet sich nach den jeweiligen Einstellungen und [Datenschutzhinweisen](https://privacy.microsoft.com/privacystatement).

Metravilo betreibt keine eigene Analyse-, Werbe- oder Telemetrieplattform.

## Lokale Daten und Löschung

Seit Version 1.0.1 verwenden Metravilo-Free und die Vollversion dieselbe lokale Datenbank, normalerweise unter `%LOCALAPPDATA%\Maelir`. Ein bestehender umgeleiteter Store-Datenbestand oder ein in der Metravilo-Konfiguration hinterlegter Datenbankpfad wird berücksichtigt. In Free erfasste Zählerstände stehen der Vollversion ohne Datenübertragung zur Verfügung. Zusätzliche Daten und Einstellungen der Vollversion bleiben erhalten; Free zeigt und bearbeitet nur die freigegebenen Zählerbereiche. Ein bisheriger separater Free-Datenbestand wird nur ohne Konflikt übernommen, die Originaldatei bleibt erhalten. Entwicklungsstarts können mit `METRAVILO_FREE_DATA_DIR` einen eigenen Ordner verwenden. Die gemeinsam genutzten Daten sollen auch nach der Deinstallation von Free erhalten bleiben. Sie können den Datenordner nach einer gewünschten Sicherung selbst löschen.

Die lokale Datenbank und Einstellungen sind nicht durch Metravilo verschlüsselt. Ihr Schutz hängt auch vom Benutzerkonto, Dateizugriffsrechten und gegebenenfalls der Geräteverschlüsselung des Betriebssystems ab. Die eingebettete Weboberfläche kann außerdem lokale WebView-Profildaten speichern; deren Speicherort wird von der Laufzeit beziehungsweise Paketumgebung bestimmt.

Manuell erstellte `.metravilo-backup`-Dateien enthalten die gemeinsame Datenbank und Einstellungen, damit auch zusätzliche Daten der Vollversion im Sicherungsstand enthalten sind. Free verwendet eine eigene Formatkennung und stellt daraus nur die kostenlosen Zählerdaten und Einstellungen wieder her; aktuelle Tarif-, Kosten-, Zahlungs- und PV-Daten bleiben erhalten. Der Speicherort wird vom Nutzer gewählt. Die Dateien sind nicht verschlüsselt. Vor einer Wiederherstellung erstellt die App eine lokale Rücksicherung im Unterordner `backups`. Diese Dateien werden nicht automatisch gelöscht. Manuelle Backups außerhalb des Datenverzeichnisses müssen am gewählten Speicherort separat gelöscht werden.

## Support

Für allgemeine Fragen ist das öffentliche [Metravilo-Supportrepository](https://github.com/WolleKr/Metravilo-Support/issues) vorgesehen. Bitte niemals Datenbanken, Backups, private Exporte, Rechnungen, Anschriften oder vollständige Konfigurationsdateien an einen öffentlichen Fehlerbericht anhängen. Vertrauliche Datenschutzfragen gehören an die oben genannte Kontaktadresse.

Der Besuch der GitHub-Supportseiten ist von der lokalen Nutzung der App getrennt. GitHub verarbeitet dabei eigene Zugriffsdaten; bei einem öffentlichen Issue sind die dort eingegebenen Inhalte öffentlich. Verwende nur die für die Frage notwendigen Angaben und entferne personenbezogene Inhalte aus Screenshots.

Wenn du uns per E-Mail kontaktierst, erhalten wir deine Absenderadresse und den
Inhalt deiner Nachricht. Wir verwenden diese Angaben zur Bearbeitung deiner
Anfrage, gegebenenfalls zur Vertragsanbahnung oder Vertragserfüllung (Art. 6
Abs. 1 Buchst. b DSGVO), andernfalls auf Grundlage unseres berechtigten Interesses
an der Beantwortung von Anfragen (Art. 6 Abs. 1 Buchst. f DSGVO). Der E-Mail-Dienst
wird von Microsoft bereitgestellt. Wir bewahren Nachrichten nur so lange auf,
wie dies zur Bearbeitung und wegen gegebenenfalls bestehender gesetzlicher
Aufbewahrungspflichten erforderlich ist.

Soweit die gesetzlichen Voraussetzungen vorliegen, kannst du gegenüber uns
Auskunft, Berichtigung, Löschung, Einschränkung und Datenübertragbarkeit verlangen
sowie einer Verarbeitung auf Grundlage berechtigter Interessen widersprechen.
Du kannst dich bei einer Datenschutzaufsichtsbehörde beschweren. Die auf deinem
Gerät gespeicherten App-Daten liegen uns nicht automatisch vor; bitte sende für
solche Anliegen keine vollständigen Datenbanken oder Backups per E-Mail.

Die Anbieterangaben stehen auch im [Impressum](IMPRINT.md).

---

# Privacy information for Metravilo-Free

Updated: 1 January 2027.

## Publisher and contact

Microsoft Store publisher display name: WolleKr.

Provider and contact: Wolfgang Krenn, Karlstr. 18, 08451 Crimmitschau, Germany.

Contact for support, privacy and confidential security reports:
[Metravilo@outlook.com](mailto:Metravilo@outlook.com).

Metravilo-Free is a local desktop application without an account or cloud storage. Meter readings, dates, optional notes and settings remain on your device. Cost, tariff, payment, PV, report and export implementations are not included. These areas display static sample images with synthetic data and a link to the separate paid application.

## Network access

The interface uses a local HTTP server bound to the device's loopback address. There is no built-in online updater; Microsoft Store manages updates of the Store installation. Sample images are bundled with the application. Opening a Store, support or documentation link visits the respective external site, which may receive connection data such as an IP address and request metadata. The purchase link does not include your readings or consumption data. See [GitHub's privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Microsoft Store and the Windows WebView2 runtime are Microsoft components, subject to their respective settings and [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement). Metravilo does not operate its own analytics, advertising, or telemetry service.

## Local storage and deletion

Since version 1.0.1, Free and Full use the same local database, normally under `%LOCALAPPDATA%\Maelir`. An existing redirected Store database or custom path in the Metravilo configuration is recognized. Readings entered in Free are available in Full without a data transfer. Additional Full data and settings are preserved; Free exposes only its basic meter categories. An earlier separate Free database is migrated only without a conflict and its original file is retained. Development runs may use `METRAVILO_FREE_DATA_DIR`. Shared data is intended to persist when Free is uninstalled. After saving any data you want to keep, you can delete the data directory yourself.

Metravilo does not encrypt its local database or settings. Protection also depends on your operating-system account, file permissions and any device encryption. The embedded interface may store local WebView profile data at a location determined by the runtime or package environment.

Manual `.metravilo-backup` files contain the shared database and settings, including additional Full data. Free uses a separate format identifier and restores only basic meter readings and settings; current tariff, cost, payment and PV data is preserved. Backups are saved at a location you choose and are not encrypted. Before restoring, the app creates a local recovery backup in the `backups` subdirectory. These files are not automatically deleted. Manual backups outside the data directory must be deleted separately from their chosen locations.

## Support

General questions can be posted to the public [Metravilo-Support issues](https://github.com/WolleKr/Metravilo-Support/issues). Do not attach databases, backups, private exports, invoices, addresses or complete configuration files. Use the contact address above for confidential privacy requests.

Visiting GitHub support pages is separate from local app use. GitHub processes its own access data, and anything you post in a public issue is public. Include only information necessary for your question and remove personal data from screenshots.

When you contact us by email, we receive your sender address and message content.
We use these details to handle your request, where applicable to take steps before
entering into a contract or perform a contract (GDPR Article 6(1)(b)), otherwise
based on our legitimate interest in answering requests (Article 6(1)(f)). Microsoft
provides the email service. Messages are retained only as needed to handle the
request and meet any applicable statutory retention obligations.

Subject to applicable conditions, you may request access, rectification, erasure,
restriction and portability, and object to processing based on legitimate
interests. You may complain to a data protection supervisory authority. We do not
automatically receive app data stored on your device; do not send complete
databases or backups with these requests.

See also the [legal notice](IMPRINT.md).
