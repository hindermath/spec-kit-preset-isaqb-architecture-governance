# iSAQB Architecture Governance – Anleitung

<!-- current-package: 0.2.6 -->

[English](user-guide.EN.md) · [Technische Referenz](../README.md)

**v0.2.6** · [Veröffentlichung](https://github.com/hindermath/spec-kit-preset-isaqb-architecture-governance/releases/tag/v0.2.6) · [Versionshinweise v0.2.6](release-0.2.6-validation.md) · [Früherer Nachweis v0.2.4](release-0.2.4-validation.md)

[Start](#start) · [Beispiel](#example) · [Begriffe](#terms) · [Rollen](#routing) · [Fehlerhilfe](#help) · [Quellen](#references)

<a id="start"></a>

## Erste Schritte

Mache ein Qualitätsziel anhand einer konkreten Situation prüfbar.

Ab dem ersten Ausbildungsjahr in allen vier IHK-IT-Berufen. Du brauchst keine Erfahrung mit Spec Kit. Ein Preset ergänzt dein Projekt um Vorlagen oder Regeln.

Für Fachinformatiker*innen (Anwendungsentwicklung, Systemintegration, Daten- und Prozessanalyse, Digitale Vernetzung), IT-System-Elektroniker*innen sowie Kaufleute für IT-System-Management und für Digitalisierungsmanagement.

Öffne den Hauptordner des mit Spec Kit eingerichteten Zielprojekts. Dort liegt `.specify`. Prüfe den Ordner mit `Get-Location` in PowerShell 7 oder `pwd` in Bash.

Prüfe zuerst die Installation mit den folgenden beiden Terminalbefehlen. Falls das Preset fehlt, lies die [Installationshinweise](../README.md#preset-start).

~~~text
specify preset info isaqb-architecture-governance
specify preset resolve runtime-view-template
~~~

`info` soll `isaqb-architecture-governance` in Version v0.2.6 zeigen. `resolve` zeigt, aus welcher Quelle die Vorlage stammt. Prüfe diese Quelle vor der Nutzung. Bei Abweichungen kläre zuerst das Projektprofil.

<a id="example"></a>

## Praxisbeispiel

„Schnell“ reicht als Ziel für eine Warteschlange nicht aus. Vereinbart zum Beispiel, dass bei zehn Aufträgen pro Minute jeder Auftrag innerhalb von zwei Sekunden bestätigt wird. Haltet Messung und Ziel getrennt fest.

Nenne einen Auftrag, der später bearbeitet wird, das Qualitätsziel und die vorhandenen Architekturunterlagen.

Beispiel für den Chat mit deinem KI-Assistenten. Ersetze Beispielpfade und nutze nur freigegebene Daten.

~~~text
Für asynchrone Aufträge nutze runtime-view-template, quality-scenarios-template und architecture-decision-template. Verwende bestehende docs/architecture-Dateien weiter und plane Aufgaben für Fehlerfälle.
~~~

**Ergebnis prüfen**

Die Beschreibung des Ablaufs erklärt die Reihenfolge. Das Beispiel nennt mögliche Fehler. Die Entscheidung nennt Alternativen. Wähle die Vorlage nach der Aufgabe aus.

Besprich offene Fragen. Hole vor Änderungen oder einer Lieferung die nötige Freigabe ein.

<a id="terms"></a>

## Begriffe und Nachweise

- **arc42:** Gliederungshilfe für Architekturdokumentation, keine vorgeschriebene Menge leerer Dateien.
- **CPSA-F:** Grundlagen der Softwarearchitektur aus dem iSAQB-Lehrplan; das Preset ist keine Prüfung oder Zertifizierung.
- **ADR:** Architecture Decision Record: Entscheidung, Alternativen und Folgen.

Eine Prüfsumme (Hash) hilft dir, Änderungen an einer Datei zu erkennen. Bewahre die ursprünglichen Belege auf. Wo diese Kürzel vorkommen, bedeutet `Applicable` „betrifft uns“, `N/A` „trifft aus diesem Grund nicht zu“ und `Open` „noch zu klären“. Halte bei offenen Fragen Zuständigkeit und nächsten Schritt fest.

<a id="routing"></a>

## Befehle und Rollen

Die Rolle beschreibt die Art der Aufgabe. Die Tabelle zeigt die Zuordnung in [model-routing.json](../model-routing.json).

| Befehl | Rolle |
|---|---|
| `speckit.specify` | `frontier-reasoning` |
| `speckit.plan` | `frontier-reasoning` |
| `speckit.tasks` | `frontier-reasoning` |

Die Installation wechselt kein Modell. Treffen mehrere Vorgaben zusammen, beachtet der autonome Ablauf die stärkste erforderliche Rolle. Die Priorität regelt die Reihenfolge der Vorlagen. Auch ein reiner Zugriffstest kann Kontingent verbrauchen und braucht eine eigene Freigabe.

<a id="help"></a>

## Fehlerhilfe

Fehlt eine Vorlage, prüfe ihren Namen in der Paketbeschreibung. Ergänze vorhandene Unterlagen, bevor du neue anlegst.

Fehlt ein Befehl, vergleiche die installierte Version mit der Paketbeschreibung. Frage bei Unklarheiten deine Betreuung. Lass die Prüfungen eingeschaltet.

Ziele sind verständliche Sprache auf CEFR B2 und die anwendbaren Kriterien der WCAG 2.2 AA. Prüfe die Tastaturbedienung und die Ausgabe mit einem Vorleseprogramm. Halte fest, was du noch nicht testen konntest.

<a id="references"></a>

## Quellen und Vorlagen

- [`architecture-vision-template`](../templates/architecture-vision-template.md)
- [`context-view-template`](../templates/context-view-template.md)
- [`building-block-view-template`](../templates/building-block-view-template.md)
- [`runtime-view-template`](../templates/runtime-view-template.md)
- [`deployment-view-template`](../templates/deployment-view-template.md)
- [`quality-scenarios-template`](../templates/quality-scenarios-template.md)
- [`architecture-decision-template`](../templates/architecture-decision-template.md)
- [`architecture-risks-template`](../templates/architecture-risks-template.md)

Wähle die Vorlage, die du für deine Aufgabe brauchst. Nutze vorhandene Belege, wenn sie passen. JSON-Feldnamen bleiben technische Bezeichner, keine zu übersetzenden Schlüssel.

- [Manifest und Voraussetzungen](../preset.yml)
- [Zuordnung der Befehle zu Rollen](../model-routing.json)
- [Dokumentationsumfang, Sichtung und Prüfgrenzen](documentation-closeout.md)
