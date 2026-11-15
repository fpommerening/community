## Titel
Kubernetes Gateway API

## Untertitel
Alles, was Ingress immer sein wollte

## Typ
Talk

## Sprache
Deutsch

## Schlagworte
Kubernetes, Traefik, Gateway API

## Level
Fortgeschritten

Ingress bietet in Kubernetes seit Langem eine Möglichkeit, Anwendungen von außerhalb des Clusters erreichbar zu machen. Eine der am weitesten verbreiteten Implementierungen war der Ingress-Controller ingress-nginx. Doch im März 2026 wurde die Wartung des Community-Projekts eingestellt. Keine weiteren Fehlerbehebungen, keine Sicherheitsupdates. Einfach den Controller wechseln oder gleich einen Schritt weitergehen und auf ein neues Konzept setzen?

Eine mögliche Antwort ist die Kubernetes Gateway API. Sie wurde von der Kubernetes SIG-Network entwickelt, um die Grenzen des bisherigen Ingress-Konzepts zu überwinden. Statt einer vergleichsweise einfachen Ressource setzt sie auf eine klare Trennung von Verantwortlichkeiten und eine rollenbasierte Architektur. Damit schafft sie eine flexible und herstellerunabhängige Grundlage für den Netzwerkzugriff auf Anwendungen innerhalb von Kubernetes.

Die Gateway API wird aktiv weiterentwickelt und erhält kontinuierlich neue Funktionen. Neben klassischem HTTP-Routing gehören inzwischen auch Möglichkeiten für TCP- und UDP-Verbindungen sowie erweiterte TLS-Funktionen zum Funktionsumfang.

In diesem Vortrag schauen wir uns an, wie die Gateway API aufgebaut ist, welche Ideen hinter ihrer Architektur stecken und worin sie sich von den bisherigen Ingress-Definitionen unterscheidet. Im praktischen Teil demonstriere ich anhand von Traefik die Konfiguration von Gateways und Routen sowie die Umsetzung unterschiedlicher Routing-Szenarien. Dabei zeige ich, wie sich die Gateway API in der Praxis einsetzen lässt und welche Möglichkeiten sich gegenüber den bisherigen Ingress-Konfigurationen eröffnen.

Du betreibst Kubernetes-Cluster und möchtest wissen, wie du den Netzwerkzugriff auf deine Anwendungen zukunftssicher gestalten kannst? Dann wirf mit mir einen Blick auf die Gateway API. Nimm konkrete Konfigurationsbeispiele, neue Lösungsansätze und das nötige Wissen mit, um den Einsatz in deiner eigenen Kubernetes-Umgebung zu bewerten und die nächsten Schritte anzugehen.