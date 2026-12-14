---
title: Commerce auf Cloud-Infrastruktur
description: Erfahren Sie mehr über das Erstellen, Bereitstellen und Verwalten von Adobe Commerce in Cloud Infrastructure, einer sicheren Platform as a Service (PaaS), die in allen Regionen von AWS und Azure gehostet wird.
exl-id: a37d0403-df14-4bb9-8cc4-25436560ba0c
TQID: https://experienceleague.adobe.com/-sgz85xapPKNipyFVB4yMrLilEku3ff5IJg3OddymsA
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: e8818fe6-9c8b-4bc0-9ef8-377a10b7bc75
    internal-label: Architecture
subfeature_v2:
  - id: f8ddfd3b-6194-46e8-a176-0e918039be56
    internal-label: Cloud architecture
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
last-update: 2026-12-11
source-git-commit: 717693a1835c7ac4b4901bfdca6151dd9c5e8512
workflow-type: tm+mt
source-wordcount: '356'
ht-degree: 0%
---
# Commerce auf Cloud-Infrastruktur

Adobe Commerce in Cloud-Infrastrukturen bietet eine automatisierte Hosting-Plattform mit einem **Self-Service**-Ansatz für das Erstellen, Bereitstellen und Verwalten Ihrer [!DNL Commerce]-Anwendung in einer Cloud-nativen Umgebung. Adobe Commerce on Cloud Infrastructure verfügt über zusätzliche Funktionen, die es von den On-Premise-Plattformen Adobe Commerce und Magento Open Source unterscheidet:

- Eine vorab bereitgestellte Infrastruktur, die PHP, MySQL (MariaDB), Redis oder Valkey, Nachrichtenwarteschlangendienste ([!DNL RabbitMQ] oder [!DNL ActiveMQ]) und unterstützte Suchmaschinentechnologien umfasst.
- Git-basierter Workflow mit automatischer Erstellung und Bereitstellung für eine effiziente schnelle Entwicklung und kontinuierliche Bereitstellung jedes Mal, wenn Sie Code-Änderungen in eine Platform as a Service (PaaS)-Umgebung pushen.
- Hochgradig anpassbare Umgebungskonfigurationsdateien und Befehlszeilenschnittstellen-Tools (Command-Line Interface, CLI) verwalten und bereitstellen.
- Amazon Web Services (AWS)-Hosting, das eine skalierbare und sichere Umgebung für Online-Vertrieb und -Einzelhandel bietet.

![Cloud-Vorteile](../assets/CloudBenefits.svg)

>[!NOTE]
>
>Weitere Informationen zur Sicherheit finden Sie in der Checkliste für den [Sicherheits-Launch](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/launch/checklist#security-configuration).

Sehen Sie sich den [Technologie-Stack](architecture/tech-stack.md) im Detail an oder erfahren Sie mehr über bestimmte Funktionen und unterstützte Produkte in der [Cloud-Architektur für Commerce](architecture/cloud-architecture.md).

<div id="recs-overview-body-1"></div>
<div id="recs-overview-body-2"></div>
<div id="recs-overview-body-3"></div>
<div id="recs-overview-body-4"></div>
<div id="recs-overview-body-5"></div>
<div id="recs-overview-body-6"></div>

## Cloud-Regionen

In den folgenden Abschnitten finden Sie Details zu den verschiedenen Regionen von AWS und Azure, die für Adobe Commerce in der Cloud-Infrastruktur verfügbar sind.

## AWS-Regionen

![Abbildung mit AWS-Regionen](../assets/aws-regions.png){zoomable="yes"}

>[!NOTE]
>
> Adobe Commerce on Cloud Infrastructure ist in China und Russland nicht verfügbar. In diesen Ländern werden nur lokale Bereitstellungen unterstützt.

## Azure-Regionen

![Abbildung mit Azure-Regionen](../assets/azure-regions.png){zoomable="yes"}

>[!NOTE]
>
> In China und Russland werden nur lokale Bereitstellungen unterstützt. Alle Händler, für die Integrationsumgebungen erforderlich sind, müssen US-Regionen verwenden.

## Dokumentation zu Adobe Commerce

Das Handbuch zu Commerce in Cloud-Infrastrukturen setzt voraus, dass Sie über Grundkenntnisse und Kenntnisse der Adobe Commerce-Anwendung verfügen. Weitere Informationen finden Sie in den [!DNL Commerce] Entwickler- und Benutzerhandbüchern unten:

- [Adobe Commerce-Entwicklerdokumentation](https://developer.adobe.com/commerce/docs/) (Adobe Developer-Site) - Entwickeln, Anpassen, Integrieren, Erweitern und Verwenden erweiterter Funktionen

- [Dokumentation zu Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce) (Adobe Experience League) - [!DNL Commerce] Projekte planen, implementieren, betreiben, aktualisieren und verwalten

{{$include /help/_includes/templated/whats-new.md}}

<!-- Last updated from includes: 2026-09-18 20:31:39 -->
