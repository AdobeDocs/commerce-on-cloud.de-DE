---
title: Umgebung konfigurieren
description: Erfahren Sie, wie Sie mithilfe von Umgebungsvariablen Aktionen für alle Commerce in Cloud-Infrastrukturumgebungen konfigurieren, erstellen und bereitstellen, einschließlich Pro Staging und Produktion.
feature: Cloud, Build, Configuration, Deploy, SCD
role: Developer
exl-id: f39c73fc-351a-41ed-9e74-2c3f14871246
TQID: 'https://experienceleague.adobe.com/Ub0FWkUN9uOVzLhVbNbPhUV5kj808ODlbjVrRDDA-4E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: d05f97c9-0a96-5792-92cf-f66ce7326e3a
    internal-label: SCD
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e6e0bd8e116b2f0b93557b6aeb2aac7cbb8e1d8a
workflow-type: tm+mt
source-wordcount: '706'
ht-degree: 0%
---
# Konfigurieren von Umgebungsvariablen für die Bereitstellung

Die Datei `.magento.env.yaml` verwendet Umgebungsvariablen, um die Verwaltung von Build- und Bereitstellungsaktionen in allen Ihren Umgebungen zu zentralisieren, einschließlich Pro-Staging und Produktion. Um eindeutige Aktionen in jeder Umgebung zu konfigurieren, müssen Sie diese Datei in jeder Umgebung ändern.

>[!TIP]
>
>Bei YAML-Dateien wird zwischen Groß- und Kleinschreibung unterschieden und es werden keine Registerkarten zugelassen. Achten Sie darauf, in der gesamten Datei `.magento.env.yaml` einen konsistenten Einzug zu verwenden, da Ihre Konfiguration sonst möglicherweise nicht wie erwartet funktioniert. Für die Beispiele in der Dokumentation und in der Beispieldatei wird eine _Einrückung mit zwei Leerzeichen_ verwendet. Verwenden Sie den Befehl [ece-tools validate](#validate-configuration-file), um Ihre Konfiguration zu überprüfen.

## Dateistruktur

Die Datei `.magento.env.yaml` enthält zwei Abschnitte: `stage` und `log`. Der Abschnitt `stage` steuert Aktionen, die während der Phasen des [Cloud-Bereitstellungsprozesses](../deploy/process.md) auftreten.

- `stage` - Verwenden Sie den Abschnitt „Phase“, um bestimmte Aktionen für die folgenden Bereitstellungsphasen zu definieren:
  - `global` - Steuert Aktionen sowohl in der Erstellungs-, der Bereitstellungs- als auch in der Nachbereitstellungsphase. Sie können diese Einstellungen in den Abschnitten Erstellen, Bereitstellen und Nach der Bereitstellung überschreiben.
  - `build` - Steuert Aktionen nur in der Build-Phase. Wenn Sie in diesem Abschnitt keine Einstellungen angeben, verwendet die Build-Phase Einstellungen aus dem Abschnitt Global .
  - `deploy` - Steuert Aktionen nur in der Bereitstellungsphase. Wenn Sie in diesem Abschnitt keine Einstellungen angeben, verwendet die Bereitstellungsphase Einstellungen aus dem Abschnitt „Global“.
  - `post-deploy` - Steuert Aktionen _nach_ der Bereitstellung der Anwendung und _nach_ beginnt der Container mit der Annahme von Verbindungen.
- `log` - Verwenden Sie den Protokollabschnitt, um [Benachrichtigungen](set-up-notifications.md) zu konfigurieren, einschließlich Benachrichtigungstypen und Detaillierungsgrad.
  - `slack` - Konfigurieren Sie eine Nachricht, die an einen Slack-Bot gesendet werden soll.
  - `email` - Konfigurieren Sie eine E-Mail, die an einen oder mehrere E-Mail-Empfänger gesendet werden soll.
  - [Protokoll-Handler](log-handlers.md): Konfigurieren von Meldungen zu Hardware- und Softwareanwendungen, die an einen Remote-Protokollierungsserver gesendet werden.

### Umgebungsvariablen

Das Paket `ece-tools` legt Werte in der Datei `env.php` auf der Grundlage von Werten aus [Cloud-Variablen](variables-cloud.md), in der Datei [!DNL Cloud Console] festgelegten Variablen und der Konfigurationsdatei `.magento.env.yaml` fest. Die Umgebungsvariablen in der Datei `.magento.env.yaml` passen die Cloud-Umgebung an, indem sie Ihre bestehende Commerce-Konfiguration überschreiben. Wenn ein Standardwert `Not Set` ist, führt das `ece-tools`-Paket die Aktion **NEIN** durch und verwendet den [!DNL Commerce]-Standardwert oder den Wert aus der MAGENTO_CLOUD_RELATIONSHIPS-Konfiguration. Wenn der Standardwert festgelegt ist, dient das Paket `ece-tools` dazu, diesen Standardwert festzulegen.

Die folgenden Themen enthalten detaillierte Definitionen aller Variablen, die Sie in der Datei `.magento.env.yaml` verwenden können, z. B. ob ein Standardwert festgelegt ist oder nicht:

- [Global](variables-global.md) - Variablen steuern Aktionen in jeder Phase: erstellen, bereitstellen und nach der Bereitstellung
- [Build](variables-build.md) - Variablen steuern Build-Aktionen
- [Bereitstellen](variables-deploy.md) - Variablen steuern Bereitstellungsaktionen
- [Nach der Bereitstellung](variables-post-deploy.md): Variablen steuern Aktionen nach der Bereitstellung

### Erstellen einer Konfigurationsdatei über CLI

Sie können eine `.magento.env.yaml`-Konfigurationsdatei für eine Cloud-Umgebung mithilfe der folgenden `ece-tools`-Befehle generieren.

>Erstellt eine Konfigurationsdatei

```bash
php ./vendor/bin/ece-tools cloud:config:create `<configuration-json>`
```

>Aktualisieren von Werten in der Konfigurationsdatei

```bash
php ./vendor/bin/ece-tools cloud:config:update `<configuration-json>`
```

Beide Befehle erfordern ein einziges Argument: ein JSON-formatiertes Array, das einen Wert für mindestens eine Build-, Bereitstellungs- oder Post-Bereitstellungsvariable angibt. Der folgende Befehl legt beispielsweise Werte für die Variablen `SCD_THREADS` und `CLEAN_STATIC_FILES` fest:

```bash
php vendor/bin/ece-tools cloud:config:create '{"stage":{"build":{"SCD_THREADS":5}, "deploy":{"CLEAN_STATIC_FILES":false}}}'
```

und erstellt eine `.magento.env.yaml`-Datei mit den folgenden Einstellungen:

```yaml
stage:
  build:
    SCD_THREADS: 5
  deploy:
    CLEAN_STATIC_FILES: false
```

Sie können den Befehl `cloud:config:update` verwenden, um die neue Datei zu aktualisieren. Beispielsweise ändert der folgende Befehl den Wert `SCD_THREADS` und fügt die Konfiguration `SCD_COMPRESSION_TIMEOUT` hinzu:

```bash
php vendor/bin/ece-tools cloud:config:update '{"stage":{"build":{"SCD_THREADS":3, "SCD_COMPRESSION_TIMEOUT":1000}}}'
```

Die aktualisierte Datei enthält die folgende Konfiguration:

```yaml
stage:
  build:
    SCD_THREADS: 3
    SCD_COMPRESSION_TIMEOUT: 1000
  deploy:
    CLEAN_STATIC_FILES: false
```

### Konfigurationsdatei validieren

Verwenden Sie den folgenden `ece-tools`-Befehl, um die Konfigurationsdatei `.magento.env.yaml` zu validieren, bevor Sie Änderungen an die Remote-Cloud-Umgebung pushen.

```bash
php ./vendor/bin/ece-tools cloud:config:validate
```

Die folgende Beispielantwort enthält eine Liste der zu korrigierenden Elemente:

```
Environment configuration is not valid. Correct the following items in your .magento.env.yaml file:
The SCD_THREADS variable contains an invalid value of type string. Use the following type: integer.
The SCD_STRATEGY variable contains an invalid value fast. Use one of the available value options: compact, quick, standard.
The NOT_EXIST_OPTION variable is not allowed in configuration.
```

## PHP-Konstanten

Sie können PHP-Konstanten in `.magento.env.yaml` Dateidefinitionen anstelle von hartcodierten Werten verwenden. Das folgende Beispiel definiert den `driver_options` mithilfe einer PHP-Konstante:

```yaml
stage:
  deploy:
    DATABASE_CONFIGURATION:
      connection:
        default:
          driver_options:
            !php/const:\PDO::MYSQL_ATTR_LOCAL_INFILE : 1
        indexer:
          driver_options:
            !php/const:\PDO::MYSQL_ATTR_LOCAL_INFILE : 1
      _merge: true
```

>[!WARNING]
>
>Das konstante Parsen funktioniert nicht, wenn eine `symfony/yaml`-Paketversion vor 3.2 verwendet wird.

## Fehlerbehandlung

Wenn ein Fehler aufgrund eines unerwarteten Werts in der Konfigurationsdatei `.magento.env.yaml` auftritt, erhalten Sie eine Fehlermeldung. Beispielsweise enthält die folgende Fehlermeldung eine Liste empfohlener Änderungen an jedem Element mit einem unerwarteten Wert, wobei manchmal gültige Optionen bereitgestellt werden:

```
- Environment configuration is not valid. Please correct .magento.env.yaml file with next suggestions:
  Item CRON_CONSUMERS_RUNNER is not supposed to be in stage build. Please move it to one of possible stages: global, deploy
  Item SKIP_SCD has unexpected type string. Please use one of next types: boolean
  Item VERBOSE_COMMANDS has unexpected type boolean. Please use one of next types: string
  Item SKIP_HTML_MINIFICATION has unexpected type string. Please use one of next types: boolean
  Item CRON_CONSUMERS_RUNNER has unexpected type boolean. Please use one of next types: array
  Item VAR_WARM_UP_PAGES is not allowed in configuration.
  Item WARM_UP_PAGES has unexpected type string. Please use one of next types: array
```

Nehmen Sie Korrekturen vor, übertragen Sie die Änderungen und übertragen Sie sie. Wenn Sie keine Fehlermeldung erhalten, übergeben die Änderungen an Ihrer Konfigurationsdatei die Validierung.

## Optimierung der Konfigurationsverwaltung

Wenn Sie die Konfigurationsverwaltung nach dem Speichern der Konfigurationen aktiviert haben, sollten Sie die SCD_*-Variablen von der Bereitstellung in die Build-Phase verschieben. Siehe [Strategien zur Bereitstellung statischer Inhalte](../deploy/static-content.md).

>Vor der Konfigurationsverwaltung:

```yaml
  deploy:
    CRON_CONSUMERS_RUNNER:
      cron_run: true
      consumers: []
    SCD_STRATEGY: compact
    SCD_MATRIX:
      ...
    MYSQL_USE_SLAVE_CONNECTION: 1
```

>Verschieben Sie nach der Aktivierung der Konfigurationsverwaltung die SCD_*-Variablen in den Build-Schritt:

```yaml
  deploy:
    CRON_CONSUMERS_RUNNER:
      cron_run: true
      consumers: []
    MYSQL_USE_SLAVE_CONNECTION: 1
  build:
    SCD_STRATEGY: compact
    SCD_MATRIX:
      ...
```
