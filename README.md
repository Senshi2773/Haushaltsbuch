# Haushaltsbuch

Dieses Repository enthält die erste Version des Haushaltsbuch-Prototyps für Gruppenfinanzen.

## Inhalt

- **index.html**, **style.css**, **app.js**: Statische Webanwendung als Proof-of-Concept (wird in der nächsten Iteration durch eine Next.js-Anwendung ersetzt).
- **CSV-Dateien**: Referenzen für Datenbank-Schema, Technologie-Stack, Architektur und Projektfahrplan.
- **Python-Skripte**: Werkzeuge zur Analyse und zum Export von Schema-Informationen.

## Architektur (Kurzüberblick)

Dieses Projekt wird in Zukunft auf folgender Architektur basieren:

- **Frontend**: Next.js (App Router, TypeScript), Ant Design UI.
- **Backend/API**: Next.js API-Routen mit Supabase-PostgreSQL.
- **Datenbank**: Supabase mit Row Level Security.
- **Authentication**: NextAuth.js + Supabase Auth.
- **Hosting**: Vercel (alternativ Oracle Cloud Free Tier).
- **Datei- und Datenimport**: CSV/Excel, Lexoffice, PayPal, Open Banking APIs.

## Nächste Schritte

- Aufbau eines neuen Next.js-Projekts mit Tailwind und Ant Design.
- Implementierung des DB-Schemas in Supabase und Konfiguration der Zugriffsrichtlinien.
- Einrichten von Authentifizierung und Benutzermanagement.
- Migration des statischen Prototyps in React-Komponenten.
- Continuous Deployment via GitHub → Vercel.
