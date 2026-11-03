## Titel
Kubernetes Autoscaling

## Untertitel

Intelligent skalieren statt knappe Ressourcen verschwenden

## Typ
Talk

## Sprache
Deutsch

## Schlagworte
Kubernetes, Controller, Operator

## Level
Fortgeschritten

## Beschreibung

Steigende Preise für RAM und CPU – nicht zuletzt durch den enormen Bedarf an KI-Rechenleistung – machen den effizienten Einsatz vorhandener Infrastruktur immer wichtiger. Viele Kubernetes-Workloads weisen eine schlechte Ressourcenauslastung auf und geraten dennoch zeitweise an ihre Grenzen. Das Ergebnis sind vermeidbare Kosten und unzufriedene Kunden.

Um diesem Zwiespalt zu begegnen, stellt dieser Vortrag die Autoscaling-Möglichkeiten von Kubernetes vor. Nach einem Überblick beschäftigen wir uns mit dem Horizontal Pod Autoscaler (HPA) und klassischen Systemmetriken.

Doch reicht es wirklich aus, Anwendungen ausschließlich anhand ihrer CPU- und Speicherauslastung zu skalieren? Was wäre, wenn wir bereits erkennen könnten, dass mehr Ressourcen benötigt werden, bevor die technische Auslastung überhaupt kritisch wird? Mithilfe von OpenTelemetry sammeln wir Custom-Metriken, darunter auch Business-Kennzahlen wie die Anzahl wartender Aufträge. Auf dieser Basis können wir das Skalierungsverhalten unserer Anwendungen gezielt steuern. Anhand eines laufenden Praxisbeispiels zeige ich, wie Kubernetes dadurch bereits auf steigenden Bedarf reagieren kann, bevor CPU oder RAM zum Engpass werden.

Zum Abschluss werfen wir einen Blick auf das neue Feature Vertical Autoscaling mit In-place Resource Resize. Es ermöglicht, CPU- und Memory-Ressourcen laufender Pods anzupassen, ohne diese neu erstellen zu müssen. Damit eröffnen sich auch für Stateful Workloads neue Möglichkeiten, Ressourcen anzupassen, ohne den Pod neu starten zu müssen.

Kommt zum Vortrag und entdeckt, wie ihr vorhandene Ressourcen intelligenter nutzen, unnötige Kosten vermeiden und gleichzeitig die Performance eurer Anwendungen verbessern könnt!