# Spring Boot – Von den Grundlagen zur Projektpraxis: Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

»Spring Boot – Von den Grundlagen zur Projektpraxis« ist ein Praxisbuch zur Entwicklung von Enterprise-Anwendungen auf Basis von Spring Boot 3.4.x und Java 21. Es reicht von Kernmechanismen wie der Auto-Konfiguration bis hin zu produktionsreifer Multi-Tenant-Architektur und soll Leserinnen und Lesern nicht nur zeigen, wie man Spring Boot „benutzt“, sondern auch, wann und warum man es so einsetzt – und ihnen die Fähigkeit vermitteln, produktionsreife Anwendungen auszuliefern.

Das Buch umfasst 56 Kapitel, durch die sich zwei vollständige produktionsreife Projekte ziehen: ein Labor-Managementsystem für das Bauwesen (Spring Boot 3.4.1 + PostgreSQL 18) und eine SaaS-Plattform für einheitliches Multi-Tenant-Identitätsmanagement (Spring Boot 3.4.0 + PostgreSQL 18). Der Code der Fallkapitel ist vollständig an echte, lauffähige Projekte gebunden; der Weg führt von der Projektinitialisierung über Datenzugriff, Transaktionen und Tests bis zur OAuth-Token-Ausstellung und Multi-Tenant-Datentrennung und schließlich zum Kubernetes-Deployment. Nach der Lektüre können Sie ein vollständiges SaaS-Identitätsmanagementsystem eigenständig ausliefern. Wenn Sie Entwicklerin oder Entwickler mit mindestens einem Jahr Programmiererfahrung sind und Java sowie Spring MVC kennen, ist dieses Buch für Sie geeignet: Backend-Entwickler, die mit Spring Boot ihre Entwicklungseffizienz steigern wollen, Einzelentwickler oder Mitglieder kleiner Teams, die den gesamten Prozess von der Anforderung bis zum Deployment allein durchlaufen müssen, sowie Technikbegeisterte, die sich für die neuen Features von Spring Boot 3.x interessieren.

## Merkmale dieses Buchs

**Erstens: Anwendungsziele als Antrieb.** Jedes Kapitel beginnt mit der klaren Aussage, „was Sie nach diesem Kapitel ausliefern können“ – und diese Ziele sind alle echte, lieferbare Ergebnisse.

**Zweitens: zwei vollständige produktionsreife Projekte.** Zwei Enterprise-Fallstudien – das Labor-Managementsystem für das Bauwesen und das SaaS-Identitätsmanagementsystem – ziehen sich durch das gesamte Buch. Die Fallprojekte haben eingefrorene Tags: Klonen und loslegen.

**Drittens: praxisnahe Kombinationen von Erweiterungsmechanismen.** Vergleichstabellen und Entscheidungsrahmen helfen Ihnen, ein Gefühl dafür zu entwickeln, wann und warum Sie etwas so einsetzen – statt Best Practices auswendig zu lernen.

**Viertens: eine produktionsreife Ziellinie.** Von der Auto-Konfiguration bis zur Multi-Tenant-Architektur und zum Kubernetes-Deployment – nach der Lektüre sind Sie in der Lage, produktionsreife Spring-Boot-Anwendungen eigenständig auszuliefern.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| [lab-management-system-springboot](https://github.com/zcqiand/lab-management-system-springboot) @ v0.1.47-20260926 | Praxisprojekt eines Labor-Managementsystems für das Bauwesen auf Basis von Java 21 / Spring Boot 3.4.1 / PostgreSQL 18; deckt Geschäftsmodule wie Prüfproben, Prüfpositionskataloge und Berichtsabläufe ab |
| [saas-identity-platform-springboot](https://github.com/zcqiand/saas-identity-platform-springboot) @ v0.2.34-20260926 | Praxisprojekt einer SaaS-Plattform für einheitliches Multi-Tenant-Identitätsmanagement auf Basis von Java 21 / Spring Boot 3.4.0 / PostgreSQL 18; deckt Multi-Tenancy, JWT-Authentifizierung, OAuth-Tokens und Audit-Interception ab |

> Die begleitenden Fall-Repositories sind eigenständig lauffähige Projekte mit eingefrorenen Tags, vollständigen Tests und CI: Klonen und loslegen.

## Zu den Codelistings

Alle Codelistings des Buchs sind in diesem Verzeichnis gesammelt und entsprechen den „代码清单 N-M“ (Listing N-M)-Titelblöcken im Manuskript.

### Laufzeitumgebung

```bash
# Anforderungen: JDK 21 + Maven 3.9+ (die Fall-Repositories sind Spring-Boot-3.4.x-Projekte), zusätzlich eine PostgreSQL-18-Datenbank
java -version
mvn -version
docker run --name pg18-book -e POSTGRES_PASSWORD=pg123456 -p 5432:5432 -d postgres:18
# Fall-Repository klonen, auf den eingefrorenen Tag wechseln, dann bauen und starten (am Beispiel des Labor-Managementsystems)
git clone https://github.com/zcqiand/lab-management-system-springboot.git
cd lab-management-system-springboot && git checkout v0.1.47-20260926
# Datenbankverbindung in der resources-Konfigurationsdatei des Repositories an die tatsächliche Umgebung anpassen
mvn clean package
mvn spring-boot:run
# Ein einzelnes Listing ausführen: Java-Listings sind Auszüge aus echtem Code der Fall-Repositories; zurück in den passenden Paketpfad unter src/main/java legen, dann mit dem Projekt kompilieren und ausführen
mvn compile
# Die projektinternen Tests ausführen
mvn test
```

### Verzeichnisstruktur

```
src/
├── 代码清单1-* … 代码清单55-*   # Kapitel 1-55, insgesamt 535 Listing-Dateien (Benennung 「代码清单N-M_ 描述.扩展名」, d. h. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
