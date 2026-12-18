---
title: Konfigurieren von Services
description: Erfahren Sie, wie Sie Services konfigurieren, die von Adobe Commerce in Cloud-Infrastrukturen wie MySQL, Redis und Elasticsearch verwendet werden.
feature: Cloud, Configuration, Services
exl-id: ddf44b7c-e4ae-48f0-97a9-a219e6012492
last-update: 2026-09-01
TQID: 'https://experienceleague.adobe.com/qvCjqNc8E9QGme-zM42vMg-kb1WjwTlWUqjbm-NI2bg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: da76473c-f99b-5ad0-9b14-896aed473f8a
    internal-label: Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 0cc9fc7a7e7c02d42104727aa3fb3dd4430f0888
workflow-type: tm+mt
source-wordcount: '1229'
ht-degree: 0%
---
# Konfigurieren von Services

Die Datei `services.yaml` definiert die Services, die von Adobe Commerce in Cloud-Infrastrukturen wie MySQL, Redis oder Valkey sowie Elasticsearch oder OpenSearch unterstützt und verwendet werden. Sie müssen keine externen Dienstleister abonnieren.

>[!NOTE]
>
>Die Datei `.magento/services.yaml` wird lokal im Verzeichnis `.magento` Ihres Projekts verwaltet. Während der Bereitstellung verwendet Adobe Commerce in der Cloud-Infrastruktur diese Konfiguration, um unterstützte Services für die Zielumgebung bereitzustellen. Das Verzeichnis `.magento` wird nach der Bereitstellung vom Remote-Server entfernt, sodass `services.yaml` in der bereitgestellten Umgebung nicht vorhanden ist.

Das Bereitstellungsskript verwendet die Konfigurationsdateien im Verzeichnis `.magento`, um die Umgebung mit den konfigurierten Services bereitzustellen. Ein Dienst wird für Ihre Anwendung verfügbar, wenn er in der Eigenschaft [`relationships`](../application/properties.md#relationships) der Datei `.magento.app.yaml` enthalten ist. Die Datei `services.yaml` enthält die Werte _type_ und _Disk_. Der Diensttyp definiert den Dienst _namen_ und _Version_.

Die Service-Konfiguration in `.magento/services.yaml` ist getrennt von den PHP- und Composer-Paketabhängigkeiten, die in `composer.json` definiert und in `composer.lock` gesperrt sind.

## Wo Service-Änderungen gelten

Wenn Sie eine Service-Konfiguration ändern, stellt eine -Bereitstellung die Umgebung mit den aktualisierten Services bereit, was sich auf die folgenden Umgebungen auswirkt:

- Alle Starter-Umgebungen einschließlich Produktion `master`
- Pro-Integrationsumgebungen

{{$include /help/_includes/pro-services-support.md}}

## Standard- und unterstützte Services

Adobe Commerce in Cloud-Infrastrukturen unterstützt die folgenden Services, die für Ihr Projekt konfiguriert werden können:

- [ActiveMQ](activemq.md)
- [MySQL](mysql.md)
- [Redis](redis.md) oder [Valkey](valkey.md)
- [RabbitMQ](rabbitmq.md)
- [Elasticsearch](elasticsearch.md)
- [OpenSearch](opensearch.md)

>[!NOTE]
>[RabbitMQ sequenziell zwischen verfügbaren Versionen aktualisieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure/service/rabbitmq#upgrading-the-rabbitmq-service). Aktualisieren Sie beispielsweise nicht von 3.9 direkt auf 4.1.
>
>Um sicherzustellen, dass Ihre benutzerdefinierten Nachrichtenwarteschlangen nach dem Upgrade auf eine neue Version in RabbitMQ neu erstellt werden, erstellen Sie einen Trigger für eine vollständige Bereitstellung.

## Anzeigen konfigurierter Services und Versionen

Beispielhafte Service-Definitionen und Datenträgerwerte können in der aktuellen Vorlagendatei [`services.yaml` &#x200B;](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml) angezeigt werden. Die tatsächlichen standardmäßigen und unterstützten Dienstversionen hängen von Ihrer Adobe Commerce-Version und Ihrer aktuellen Cloud-Vorlage ab.

Das folgende Beispiel zeigt Dienstdefinitionen in der Konfigurationsdatei `services.yaml`:

```yaml
mysql:
    type: mysql:11.8
    disk: 5120

cache:
    type: valkey:9.0

opensearch:
    type: opensearch:3  # minor version not required; uses latest
    disk: 1024

rabbitmq:
    type: rabbitmq:4.3
    disk: 1024

activemq-artemis:
    type: activemq-artemis:2.42
    disk: 1024
```

## Service-Werte

Geben Sie die Service-ID und die Konfiguration des Diensttyps `type: <name>:<version>` an. Wenn der Service persistenten Speicher verwendet, müssen Sie einen Datenträgerwert angeben.

Verwenden Sie das folgende Format:

```yaml
<service-id>:
    type: <name>:<version>
    disk: <value-MB>
```

### `service-id`

Der Wert `service-id` identifiziert den Service im Projekt. Sie können nur alphanumerische Kleinbuchstaben verwenden: `a` bis `z` und `0` bis `9`, z. B. `valkey`.

Dieser _service-id_-Wert wird in der Eigenschaft [`relationships`](../application/properties.md#relationships) der Konfigurationsdatei `.magento.app.yaml` verwendet:

```yaml
relationships:
    valkey: "valkey:valkey"
```

Sie können mehrere Instanzen jedes Service-Typs benennen. Sie können beispielsweise mehrere Valley-Instanzen verwenden, eine für die Sitzung und eine für den Cache.

```yaml
valkey:
    type: valkey:<version>

valkey2:
    type: valkey:<version>
```

Umbenennen eines Dienstes in der Datei `services.yaml`:

- Öffnen Sie den vorhandenen Dienst, bevor Sie einen Dienst mit dem von Ihnen angegebenen neuen Namen erstellen.
- Alle vorhandenen Daten für den Service werden entfernt. Adobe empfiehlt, [die Starterumgebung](../storage/snapshots.md) zu sichern, bevor Sie den Namen eines bestehenden Services ändern.

### `type`

Der Wert `type` gibt den Namen und die Version des Services an. Beispiel:

```yaml
mysql:
    type: mysql:10.4
```

### `disk`

Der Wert `disk` gibt die Größe des persistenten Festplattenspeichers (in MB) an, der dem Service zugewiesen werden soll. Dienste, die persistenten Speicher verwenden, wie MySQL, müssen einen Festplattenwert angeben. Dienste, die Speicher anstelle von persistentem Speicher verwenden, wie z. B. Valley, benötigen keinen Festplattenwert.

```yaml
mysql:
    type: mysql:10.4
    disk: 5120
```

Der aktuelle standardmäßige Speicherbedarf pro Projekt beträgt 5 GB oder 5.120 MB. Sie können diesen Betrag zwischen Ihrer Anwendung und den einzelnen zugehörigen Diensten aufteilen.

## Service-Beziehungen

In Adobe Commerce in Cloud-Infrastrukturprojekten bestimmen die in der Datei `.magento.app.yaml` konfigurierten Service-Beziehungen [1&rbrace;, welche Services für Ihre Anwendung verfügbar sind.](../application/properties.md#relationships)

Sie können die Konfigurationsdaten für alle Service-Beziehungen aus der Umgebungsvariablen [`$MAGENTO_CLOUD_RELATIONSHIPS`](../environment/variables-cloud.md) abrufen. Die Konfigurationsdaten umfassen den Dienstnamen, den Typ und die Version sowie alle erforderlichen Verbindungsdetails wie Port-Nummer und Anmeldeinformationen.

### Überprüfen von Beziehungen aus Ihrer lokalen Entwicklungsumgebung

1. Zeigen Sie in Ihrer lokalen Entwicklungsumgebung die Beziehungen für die aktive Umgebung an.

   ```bash
   magento-cloud relationships
   ```

1. Bestätigen Sie `service` und `type` in der Antwort. Die Antwort enthält Verbindungsinformationen wie IP-Adresse und Port-Nummer.

   >Abgekürzte Beispielantwort

   ```yaml
   valkey:
       -
   ...
           type: 'valkey:8.0'
           port: 6379
   opensearch:
       -
   ...
           type: 'opensearch:3'
           port: 9200
   database:
       -
   ...
           type: 'mysql:11.8'
           port: 3306
   ```

### Überprüfen von Beziehungen in Remote-Umgebungen

1. Verwenden Sie SSH, um sich bei der Remote-Umgebung anzumelden.

1. Auflisten der Beziehungskonfigurationsdaten für alle in der Umgebung konfigurierten Services.

   ```bash
   echo $MAGENTO_CLOUD_RELATIONSHIPS | base64 -d | json_pp
   ```

   Oder verwenden Sie den folgenden `ece-tools`-Befehl, um Beziehungen anzuzeigen:

   ```bash
   php ./vendor/bin/ece-tools env:config:show services
   ```

1. Bestätigen Sie `service` und `type` in der Antwort. Die Antwort enthält Verbindungsinformationen wie IP-Adresse, Portnummer sowie die erforderlichen Benutzernamen- und Kennwortberechtigungen.

## Service-Versionen

Versionen, die in der Cloud-Infrastruktur bereitgestellt und getestet wurden, bestimmen die Service-Version und Kompatibilitätsunterstützung für Adobe Commerce in der Cloud-Infrastruktur, die sich manchmal von den Versionen unterscheiden, die von lokalen Adobe Commerce-Bereitstellungen unterstützt werden. Eine Liste der Abhängigkeiten von Drittanbieterprogrammen, die Adobe mit bestimmten Adobe Commerce- und Magento Open Source-Versionen getestet hat, finden Sie unter [Systemanforderungen](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/system-requirements) im _Installationshandbuch_.

### Software-EOL-Prüfungen

Während des Bereitstellungsprozesses überprüft das `ece-tools`-Paket installierte Service-Versionen für jeden Service mit den Ablaufdaten (End of Life, EOL).

- Wenn eine Service-Version innerhalb von drei Monaten nach dem Ende der Nutzungsdauer veröffentlicht wird, wird im Bereitstellungsprotokoll eine Benachrichtigung angezeigt.
- Wenn das Ende der Nutzungsdauer in der Vergangenheit liegt, wird eine Warnmeldung angezeigt.

Um die Speichersicherheit aufrechtzuerhalten, aktualisieren Sie installierte Softwareversionen, bevor sie das Ende der Nutzungsdauer erreichen. Die EOL-Daten können in der Datei `eol.yaml` von [ece-tools&#39;](https://github.com/magento/ece-tools/blob/develop/config/eol.yaml) eingesehen werden.

### Zu OpenSearch migrieren

{{elasticsearch-support}}

Informationen zu Adobe Commerce Version 2.4.4 und höher finden Sie unter [Einrichten des OpenSearch-Services](opensearch.md).

## Service-Version ändern

Sie können die installierte Version des Services aktualisieren, um die Kompatibilität mit der Adobe Commerce-Version zu gewährleisten, die in Ihrer Cloud-Umgebung bereitgestellt wird.

Ein Downgrade der Service-Version für einen installierten Service ist nicht direkt möglich. Sie können jedoch einen Service mit der erforderlichen Version erstellen. Siehe [Downgrade-Service-Version](#downgrade-version).

### Upgrade der installierten Dienstversion

Sie können die installierte Dienstversion aktualisieren, indem Sie die Dienstkonfiguration in der Datei `services.yaml` aktualisieren.

>[!IMPORTANT]
>
>In Adobe Commerce in der Cloud-Infrastruktur ist ein direktes Upgrade von MariaDB von Version 10.4 auf 11.4 nicht möglich. Upgrade von 10.4 auf 10.11 zuerst, dann von 10.11 auf 11.4. Verwenden Sie `type: mysql:10.11` für das erste Upgrade und `type: mysql:11.4` für das zweite. Warten Sie, bis jede Bereitstellung abgeschlossen ist, und [überprüfen Sie die Service-Version](#service-relationships), bevor Sie mit der nächsten Aktualisierung fortfahren.

1. Ändern Sie den Wert [`type`](#type) für den Dienst in der Datei `.magento/services.yaml`:

   > Ursprüngliche Service-Definition

   ```yaml
   mysql:
       type: mysql:11.8
       disk: 2048
   ```

   > Aktualisierte Service-Definition

   ```yaml
   mysql:
       type: mysql:12.3
       disk: 5120
   ```

1. Code-Änderungen hinzufügen, übertragen und per Push übertragen.

   ```bash
   git add .magento/services.yaml
   ```

   ```bash
   git commit -m "Upgrade MySQL from MariaDB 11.8 to 12.3."
   ```

   ```bash
   git push origin <branch-name>
   ```

### Version herunterstufen

Ein Downgrade eines installierten Services ist nicht direkt möglich. Sie haben zwei Möglichkeiten:

1. Benennen Sie einen vorhandenen Service mit der neuen Version um. Dadurch werden der vorhandene Service und die Daten entfernt und ein neuer hinzugefügt.

1. Erstellen Sie einen Service und speichern Sie die Daten aus dem vorhandenen Service.

Wenn Sie die Dienstversion ändern, müssen Sie die Dienstkonfiguration in der Datei `services.yaml` aktualisieren und die Beziehungen in der Datei `.magento.app.yaml` aktualisieren.

#### Herunterstufen einer Dienstversion durch Umbenennen eines vorhandenen Dienstes

1. Benennen Sie den vorhandenen Service in der Datei `.magento/services.yaml` um und ändern Sie die Version.

   >[!WARNING]
   >
   >Beim Umbenennen eines vorhandenen Dienstes wird dieser ersetzt und alle Daten werden gelöscht. Wenn Sie die Daten beibehalten müssen, erstellen Sie einen Service, anstatt den vorhandenen Service umzubenennen.

   Um beispielsweise die MariaDB-Version für den _mysql_-Dienst von Version 10.4 auf 10.3 herunterzustufen, ändern Sie die vorhandene _service-id_- und _type_-Konfiguration.

   > Ursprüngliche Definition für `services.yaml`

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   ```

   > Neue Definition für `services.yaml`

   ```yaml
   mysql2:
        type: mysql:10.3
        disk: 5120
   ```

1. Aktualisieren Sie die Beziehungen in der Datei `.magento.app.yaml`.

   > Ursprüngliche `.magento.app.yaml`-Konfiguration

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > Konfiguration `.magento.app.yaml` aktualisiert

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. Code-Änderungen hinzufügen, übertragen und per Push übertragen.

#### Herunterstufen eines Services durch Erstellen eines Services

1. Fügen Sie der Datei `services.yaml` für Ihr Projekt eine Service-Definition mit der heruntergestuften Versionsspezifikation hinzu. Siehe _mysql2_ im folgenden Beispiel:

   > services.yaml

   ```yaml
   mysql:
       type: mysql:10.4
       disk: 5120
   mysql2:
       type: mysql:10.3
       disk: 5120
   ```

1. Um den neuen Service zu verwenden, ändern Sie die Beziehungskonfiguration in der Datei `.magento.app.yaml`.

   > Ursprüngliche `.magento.app.yaml`-Konfiguration

   ```yaml
   relationships:
       database: "mysql:mysql"
   ```

   > Neue `.magento.app.yaml`-Konfiguration

   ```yaml
   relationships:
       database: "mysql2:mysql"
   ```

1. Code-Änderungen hinzufügen, übertragen und per Push übertragen.

<!-- Last updated from includes: 2026-09-01 10:27:54 -->
