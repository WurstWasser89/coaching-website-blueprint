# Geschäftsprozess: Website-Projekte für Freelancer & Coaches

Ein vollständiger Leitfaden für die Kundenbetreuung von der ersten Anfrage bis zur Übergabe.

---

## Inhaltsverzeichnis

1. [Übersicht](#übersicht)
2. [Phase 1: Erstkontakt](#phase-1-erstkontakt)
3. [Phase 2: Informationssammlung](#phase-2-informationssammlung)
4. [Phase 3: Angebot & Vertrag](#phase-3-angebot--vertrag)
5. [Phase 4: Account-Setup durch Kunde](#phase-4-account-setup-durch-kunde)
6. [Phase 5: Entwicklung](#phase-5-entwicklung)
7. [Phase 6: Review & Feedback](#phase-6-review--feedback)
8. [Phase 7: Übergabe](#phase-7-übergabe)
9. [Phase 8: Nach der Übergabe](#phase-8-nach-der-übergabe)
10. [Preisgestaltung](#preisgestaltung)
11. [Kundenformular](#kundenformular)
12. [Checklisten](#checklisten)

---

## Übersicht

### Das Geschäftsmodell

Du entwickelst professionelle Websites für Freelancer, Coaches und Berater. Der Kunde besitzt am Ende **alles selbst**:
- Eigenes GitHub-Repository (Code)
- Eigenes Vercel-Konto (Hosting)
- Eigenes Supabase-Konto (Datenbank)
- Eigene Domain

**Warum dieser Ansatz?**
- Kunde hat volle Kontrolle
- Keine Abhängigkeit von dir
- Kunde kann jederzeit anderen Entwickler beauftragen
- Transparente, faire Lösung
- Keine laufenden Hosting-Kosten für dich

### Der typische Ablauf

```
Woche 1:        Erstkontakt → Informationssammlung → Angebot
Woche 2:        Vertrag → Anzahlung → Account-Setup
Woche 3-4:      Entwicklung
Woche 5:        Review & Anpassungen
Woche 6:        Übergabe → Restzahlung → Abschluss
```

---

## Phase 1: Erstkontakt

### Was passiert hier?
Der Kunde kontaktiert dich (E-Mail, Empfehlung, Social Media). Du führst ein erstes Gespräch.

### Erstes Gespräch (15-30 Minuten)

**Fragen, die du stellst:**
1. "Was machen Sie beruflich?" (Verstehe das Business)
2. "Haben Sie bereits eine Website?" (Ja → analysieren, Nein → von Grund auf)
3. "Was gefällt Ihnen an Ihrer aktuellen Website nicht?" (Pain Points)
4. "Was sind Ihre Ziele mit der neuen Website?" (Leads, Buchungen, Sichtbarkeit)
5. "Haben Sie Beispiel-Websites, die Ihnen gefallen?" (Stil-Referenzen)
6. "Wann soll die Website online sein?" (Timeline)
7. "Haben Sie ein Budget im Kopf?" (Erwartungsabgleich)

### Nach dem Gespräch

**Wenn es passt:**
- Sende das Kundenformular (siehe unten)
- Erkläre den weiteren Prozess
- Nenne eine grobe Preisrange

**Wenn es nicht passt:**
- Sei ehrlich
- Empfehle Alternativen (z.B. Squarespace für sehr kleine Budgets)

---

## Phase 2: Informationssammlung

### Kundenformular senden

Sende dem Kunden das vollständige Formular (siehe Abschnitt "Kundenformular").

### Bestehende Website analysieren

**Wenn der Kunde eine bestehende Website hat:**

1. **Website crawlen und als Markdown speichern:**
```bash
# Mit einem Tool wie website-to-markdown oder manuell
# Speichere alle Texte, Struktur, Menüpunkte
```

2. **Screenshots machen:**
   - Startseite (Desktop + Mobile)
   - Alle Unterseiten
   - Spezielle Elemente (Header, Footer, Formulare)

3. **Inhalte extrahieren:**
   - Alle Texte kopieren
   - Bilder herunterladen (falls wiederverwendbar)
   - SEO-Daten notieren (Title, Description)

4. **Analyse dokumentieren:**
   - Was funktioniert gut?
   - Was fehlt?
   - Was muss verbessert werden?

### Materialien vom Kunden einsammeln

**Pflicht:**
- [ ] Logo (hochauflösend, PNG/SVG)
- [ ] Professionelle Fotos (oder Fotoshooting planen)
- [ ] Kontaktdaten (E-Mail, Telefon, Adresse)
- [ ] Impressum-Daten (Name, Adresse, Steuernummer falls nötig)
- [ ] Datenschutz-Infos (welche Dienste werden genutzt?)

**Optional aber hilfreich:**
- [ ] Bestehende Texte/Beschreibungen
- [ ] Testimonials/Referenzen
- [ ] Social-Media-Links
- [ ] Zertifikate/Auszeichnungen

---

## Phase 3: Angebot & Vertrag

### Angebot erstellen

**Angebot enthält:**
1. Zusammenfassung des Projekts
2. Umfang der Leistungen (konkret!)
3. Was NICHT enthalten ist
4. Zeitplan
5. Preis (aufgeschlüsselt)
6. Zahlungsbedingungen
7. Gültigkeit des Angebots

**Beispiel-Aufschlüsselung:**
```
Projekt: Website für [Kundenname]

Leistungen:
- Responsive Website (Desktop, Tablet, Mobile)
- 6 Seiten: Start, Über mich, Angebote, Blog, Kontakt, Impressum/Datenschutz
- Admin-Bereich zur Inhaltspflege
- Kontaktformular mit E-Mail-Benachrichtigung
- Newsletter-Anmeldung
- SEO-Grundoptimierung
- DSGVO-konformer Cookie-Banner
- 2 Korrekturschleifen

Nicht enthalten:
- Texterstellung (wird vom Kunden geliefert)
- Fotoshooting
- Laufende Wartung nach Übergabe
- Suchmaschinenmarketing (SEA)

Zeitplan:
- Start: [Datum]
- Erste Version: [Datum + 2 Wochen]
- Fertigstellung: [Datum + 4 Wochen]

Investition: X.XXX €

Zahlungsbedingungen:
- 50% bei Auftragserteilung
- 50% bei Übergabe
```

### Vertrag

**Wichtige Punkte im Vertrag:**
1. Leistungsumfang (exakt wie im Angebot)
2. Zeitplan mit Meilensteinen
3. Zahlungsbedingungen
4. Mitwirkungspflichten des Kunden
5. Änderungswünsche (Change Requests)
6. Eigentum und Nutzungsrechte
7. Haftung
8. Kündigung
9. Geheimhaltung

**Eigentumsklausel (wichtig!):**
```
Nach vollständiger Bezahlung gehen alle Rechte an der Website
auf den Kunden über. Der Kunde erhält:
- Vollständigen Zugriff auf den Quellcode (GitHub)
- Eigenes Hosting-Konto (Vercel)
- Eigene Datenbank (Supabase)
- Alle Zugangsdaten und Passwörter
```

---

## Phase 4: Account-Setup durch Kunde

### Warum der Kunde die Accounts erstellt

- Kunde hat von Anfang an volle Kontrolle
- Keine Übergabe von Accounts nötig
- DSGVO-konform (Daten liegen beim Kunden)
- Transparenz über Kosten

### Anleitung für den Kunden

**E-Mail an Kunden senden:**

```
Betreff: Nächste Schritte - Account-Einrichtung

Hallo [Name],

bevor ich mit der Entwicklung starten kann, müssen wir drei Konten einrichten.
Keine Sorge, ich führe Sie durch jeden Schritt!

SCHRITT 1: GitHub-Konto erstellen
- Gehen Sie zu: https://github.com/signup
- Erstellen Sie ein kostenloses Konto
- Bestätigen Sie Ihre E-Mail-Adresse
- Teilen Sie mir Ihren GitHub-Benutzernamen mit

SCHRITT 2: Vercel-Konto erstellen
- Gehen Sie zu: https://vercel.com/signup
- Wählen Sie "Continue with GitHub" (mit dem gerade erstellten Konto)
- Wählen Sie den kostenlosen "Hobby"-Plan
- Fertig!

SCHRITT 3: Supabase-Konto erstellen
- Gehen Sie zu: https://supabase.com/dashboard/sign-up
- Wählen Sie "Continue with GitHub"
- Erstellen Sie ein neues Projekt:
  - Name: [Ihr Name]-website
  - Datenbank-Passwort: [sicheres Passwort wählen und notieren!]
  - Region: Frankfurt (eu-central-1)
- Warten Sie ca. 2 Minuten bis das Projekt erstellt ist
- Gehen Sie zu Settings → API und senden Sie mir:
  - Project URL
  - anon/public Key

Alle drei Dienste sind in der Basisversion kostenlos.

Bei Fragen bin ich jederzeit erreichbar!

Viele Grüße,
[Dein Name]
```

### Nach Account-Erstellung

**Du brauchst vom Kunden:**
1. GitHub-Benutzername
2. Supabase Project URL
3. Supabase Anon Key
4. (Optional) Einladung als Collaborator zum GitHub-Account

**Du richtest ein:**
1. Neues Repository im Kunden-GitHub
2. Vercel-Projekt verknüpft mit Repository
3. Supabase-Datenbank mit Migrationen
4. Environment Variables in Vercel

---

## Phase 5: Entwicklung

### Entwicklungsablauf

**Tag 1-2: Setup**
- Repository erstellen
- Projekt-Grundstruktur aufsetzen
- Datenbank-Schema anlegen
- Vercel-Deployment einrichten

**Tag 3-7: Kernentwicklung**
- Alle Komponenten bauen
- Admin-Bereich implementieren
- Formulare einrichten
- Inhalte einpflegen (Platzhalter)

**Tag 8-10: Feinschliff**
- Responsive Testing
- Performance-Optimierung
- SEO-Einstellungen
- Finale Tests

### Kommunikation während der Entwicklung

**Regelmäßige Updates:**
- Kurze Nachricht alle 2-3 Tage
- Screenshots von Fortschritten
- Link zur Preview-URL

**Beispiel-Update:**
```
Hallo [Name],

kurzes Update zum Stand:
✅ Grundstruktur steht
✅ Startseite ist fertig (siehe Screenshot)
✅ Admin-Login funktioniert
🔄 Arbeite gerade an der Angebote-Seite

Die aktuelle Version können Sie hier ansehen:
[Preview-URL]

Morgen bin ich mit den Hauptseiten durch, dann kommen die Formulare.

Viele Grüße!
```

---

## Phase 6: Review & Feedback

### Erste Review-Runde

**E-Mail an Kunden:**
```
Betreff: Ihre neue Website ist bereit zur Begutachtung!

Hallo [Name],

die erste Version Ihrer Website ist fertig! 🎉

Sie können sie hier ansehen:
[Preview-URL]

Admin-Bereich:
URL: [Preview-URL]/admin
Passwort: [Temporäres Passwort]

Bitte nehmen Sie sich Zeit und schauen Sie sich alles in Ruhe an:
- Funktioniert alles auf Ihrem Handy?
- Stimmen alle Texte?
- Gefallen Ihnen die Farben/das Design?
- Fehlt etwas?

Sammeln Sie Ihr Feedback und wir besprechen alles in einem kurzen Call.

Viele Grüße!
```

### Feedback-Gespräch

**Regeln für Feedback:**
1. Alles aufschreiben
2. Priorisieren (Must-have vs. Nice-to-have)
3. Realistisch bleiben (was ist im Scope?)
4. Zeitplan für Änderungen besprechen

### Änderungen umsetzen

**Im Scope:** Direkt umsetzen
**Außerhalb Scope:** Separates Angebot erstellen

---

## Phase 7: Übergabe

### Übergabe-Checkliste

**Vor der Übergabe sicherstellen:**
- [ ] Alle Inhalte sind final eingepflegt
- [ ] Alle Bilder sind optimiert
- [ ] Kontaktformular funktioniert
- [ ] E-Mail-Benachrichtigungen funktionieren
- [ ] Mobile Version sieht gut aus
- [ ] SEO-Einstellungen sind korrekt
- [ ] Impressum & Datenschutz sind vollständig
- [ ] Cookie-Banner funktioniert
- [ ] Admin-Bereich ist dokumentiert

### Übergabe-Dokument erstellen

**Übergabe-E-Mail:**
```
Betreff: Übergabe Ihrer neuen Website - Alle Zugangsdaten

Hallo [Name],

herzlichen Glückwunsch zu Ihrer neuen Website! 🎉

Hier sind alle wichtigen Informationen:

═══════════════════════════════════════
IHRE WEBSITE
═══════════════════════════════════════
Live-URL: https://www.[domain].de
Admin-Bereich: https://www.[domain].de/admin

═══════════════════════════════════════
ZUGANGSDATEN (BITTE ÄNDERN!)
═══════════════════════════════════════
Admin-Passwort: [temporäres Passwort]
→ Bitte ändern unter: Admin → Einstellungen

═══════════════════════════════════════
IHRE KONTEN
═══════════════════════════════════════
GitHub: https://github.com/[username]/[repo]
Vercel: https://vercel.com/[username]
Supabase: https://supabase.com/dashboard

═══════════════════════════════════════
WICHTIGE NÄCHSTE SCHRITTE
═══════════════════════════════════════
1. ⚠️ Admin-Passwort ändern
2. ⚠️ Mich als GitHub-Collaborator entfernen
   (Repository → Settings → Collaborators)
3. ⚠️ API-Keys in Supabase rotieren
   (Settings → API → Regenerate)
4. Domain verbinden (falls noch nicht geschehen)

═══════════════════════════════════════
ANLEITUNG FÜR DEN ADMIN-BEREICH
═══════════════════════════════════════
[Kurze Anleitung oder Link zu Video]

Bei Fragen bin ich weiterhin erreichbar.

Viel Erfolg mit Ihrer neuen Website!

Viele Grüße,
[Dein Name]
```

### Sicherheits-Übergabe

**Kunde muss selbst erledigen:**
1. Admin-Passwort ändern
2. Dich als GitHub-Collaborator entfernen
3. API-Keys rotieren (Supabase)
4. Falls AI-Features: Eigene API-Keys einsetzen
   - OpenRouter-Key erstellen
   - Replicate-Key erstellen
   - In Supabase Edge Function Secrets eintragen

**Warum der Kunde das selbst macht:**
- Du hast danach keinen Zugriff mehr
- Kunde lernt sein System kennen
- Klare Verantwortungsübergabe

---

## Phase 8: Nach der Übergabe

### Support-Zeitraum

**Empfehlung: 2 Wochen kostenloser Support nach Übergabe**
- Kleine Textänderungen
- Bug-Fixes
- Fragen zum Admin-Bereich

**Nach Support-Zeitraum:**
- Stundensatz für Änderungen
- Oder Wartungsvertrag anbieten

### Wartungsvertrag (Optional)

**Mögliches Angebot:**
```
Monatliche Website-Wartung: XX €/Monat

Enthalten:
- Monatliches Sicherheitsupdate
- Backup-Überprüfung
- Performance-Check
- Bis zu 2 Stunden Änderungen/Monat
- Prioritäts-Support bei Problemen
```

### Weiterempfehlungen

**Nach erfolgreichem Projekt:**
- Bitte um Testimonial
- Frage nach Weiterempfehlungen
- Bitte um Google-Bewertung (falls relevant)

---

## Preisgestaltung

### Faktoren für den Preis

1. **Umfang der Website**
   - Anzahl Seiten
   - Komplexität der Features
   - Admin-Bereich ja/nein

2. **Inhalte**
   - Texte vom Kunden oder von dir?
   - Bilder vorhanden oder zu erstellen?

3. **Zeitdruck**
   - Normale Timeline vs. Express

4. **Kundentyp**
   - Einzelperson vs. Unternehmen
   - Budget des Kunden

### Beispiel-Preise (Richtwerte)

| Paket | Umfang | Preis |
|-------|--------|-------|
| **Starter** | 3-4 Seiten, einfach, kein Admin | 1.500 - 2.500 € |
| **Professional** | 5-7 Seiten, Admin-Bereich, Formulare | 3.000 - 5.000 € |
| **Premium** | 8+ Seiten, Blog, AI-Features, E-Commerce-Light | 5.000 - 8.000 € |

### Zahlungsmodell

**Empfohlene Aufteilung:**
- 50% bei Auftragserteilung (vor Start)
- 50% bei Übergabe (nach Abnahme)

**Alternative für größere Projekte:**
- 30% bei Auftragserteilung
- 40% nach erster Review-Version
- 30% bei Übergabe

### Rechnung stellen

**Rechnung enthält:**
- Deine Daten (Name, Adresse, Steuernummer)
- Kundendaten
- Rechnungsnummer
- Leistungsbeschreibung
- Betrag (netto + MwSt falls anwendbar)
- Zahlungsziel (14 Tage)
- Bankverbindung

---

## Kundenformular

### Formular zum Kopieren

Sende dieses Formular an neue Kunden:

```
═══════════════════════════════════════════════════════════════
WEBSITE-PROJEKT: INFORMATIONEN
═══════════════════════════════════════════════════════════════

Bitte füllen Sie dieses Formular so vollständig wie möglich aus.
Je mehr Informationen ich habe, desto besser wird das Ergebnis!

───────────────────────────────────────────────────────────────
1. ÜBER SIE
───────────────────────────────────────────────────────────────

Vollständiger Name:
_______________________________________________________

Firmenname (falls vorhanden):
_______________________________________________________

Berufsbezeichnung (z.B. "Systemischer Coach", "Beraterin"):
_______________________________________________________

Kurze Beschreibung Ihrer Tätigkeit (2-3 Sätze):
_______________________________________________________
_______________________________________________________
_______________________________________________________

Wie lange sind Sie schon in diesem Bereich tätig?
_______________________________________________________

───────────────────────────────────────────────────────────────
2. KONTAKTDATEN (für die Website)
───────────────────────────────────────────────────────────────

E-Mail (öffentlich auf Website):
_______________________________________________________

Telefon (öffentlich auf Website):
_______________________________________________________

Adresse (für Impressum):
Straße: ________________________________________________
PLZ/Ort: ______________________________________________
Land: _________________________________________________

───────────────────────────────────────────────────────────────
3. SOCIAL MEDIA & LINKS
───────────────────────────────────────────────────────────────

LinkedIn: _______________________________________________
Instagram: ______________________________________________
Xing: __________________________________________________
Facebook: ______________________________________________
YouTube: _______________________________________________
Andere: ________________________________________________

Bestehende Website (falls vorhanden):
_______________________________________________________

───────────────────────────────────────────────────────────────
4. IHRE ANGEBOTE / DIENSTLEISTUNGEN
───────────────────────────────────────────────────────────────

Bitte listen Sie Ihre Angebote auf:

Angebot 1:
  Name: ________________________________________________
  Kurzbeschreibung: ____________________________________
  Zielgruppe: __________________________________________
  Preis (falls öffentlich): ____________________________
  Dauer: _______________________________________________

Angebot 2:
  Name: ________________________________________________
  Kurzbeschreibung: ____________________________________
  Zielgruppe: __________________________________________
  Preis (falls öffentlich): ____________________________
  Dauer: _______________________________________________

Angebot 3:
  Name: ________________________________________________
  Kurzbeschreibung: ____________________________________
  Zielgruppe: __________________________________________
  Preis (falls öffentlich): ____________________________
  Dauer: _______________________________________________

(Weitere Angebote bitte auf separatem Blatt)

───────────────────────────────────────────────────────────────
5. ZIELGRUPPE
───────────────────────────────────────────────────────────────

Wer sind Ihre idealen Kunden?
_______________________________________________________
_______________________________________________________

Was sind deren größte Herausforderungen/Probleme?
_______________________________________________________
_______________________________________________________

Was wünschen sich Ihre Kunden?
_______________________________________________________
_______________________________________________________

───────────────────────────────────────────────────────────────
6. DESIGN & STIL
───────────────────────────────────────────────────────────────

Haben Sie bereits ein Logo? [ ] Ja [ ] Nein
Falls ja, bitte als Datei mitsenden (PNG oder SVG, hochauflösend)

Haben Sie Markenfarben? [ ] Ja [ ] Nein
Falls ja, welche? (z.B. #2D9596 oder "Teal")
Hauptfarbe: ____________________________________________
Zweitfarbe: ____________________________________________
Akzentfarbe: ___________________________________________

Welche Stimmung soll die Website vermitteln?
[ ] Professionell & seriös
[ ] Warm & einladend
[ ] Modern & minimalistisch
[ ] Kreativ & verspielt
[ ] Luxuriös & exklusiv
[ ] Andere: ____________________________________________

Websites, die Ihnen gefallen (bitte Links):
1. ____________________________________________________
   Was gefällt Ihnen daran? ____________________________
2. ____________________________________________________
   Was gefällt Ihnen daran? ____________________________
3. ____________________________________________________
   Was gefällt Ihnen daran? ____________________________

───────────────────────────────────────────────────────────────
7. INHALTE & BILDER
───────────────────────────────────────────────────────────────

Haben Sie professionelle Fotos von sich?
[ ] Ja, vorhanden (bitte mitsenden)
[ ] Nein, müssen noch gemacht werden
[ ] Nein, bitte mit KI generieren

Haben Sie bereits Texte für die Website?
[ ] Ja, vollständig vorhanden
[ ] Teilweise vorhanden
[ ] Nein, müssen noch geschrieben werden
[ ] Bitte mit KI-Unterstützung erstellen

Haben Sie Referenzen/Testimonials von Kunden?
[ ] Ja (bitte mitsenden)
[ ] Nein

───────────────────────────────────────────────────────────────
8. FUNKTIONEN
───────────────────────────────────────────────────────────────

Welche Funktionen benötigen Sie?

[ ] Kontaktformular
[ ] Newsletter-Anmeldung
[ ] Blog/Artikel-Bereich
[ ] Terminbuchung (extern, z.B. Calendly)
[ ] Online-Buchung für Veranstaltungen
[ ] Chatbot/virtueller Assistent
[ ] Mehrsprachig (Deutsch + Englisch)
[ ] Andere: ____________________________________________

───────────────────────────────────────────────────────────────
9. DOMAIN
───────────────────────────────────────────────────────────────

Haben Sie bereits eine Domain?
[ ] Ja: ________________________________________________
[ ] Nein, muss noch registriert werden

Wunschdomain (falls noch nicht vorhanden):
_______________________________________________________

───────────────────────────────────────────────────────────────
10. ZEITPLAN & BUDGET
───────────────────────────────────────────────────────────────

Wann soll die Website spätestens online sein?
_______________________________________________________

Gibt es einen bestimmten Anlass (z.B. Launch, Event)?
_______________________________________________________

Budget-Rahmen:
[ ] Bis 2.000 €
[ ] 2.000 - 4.000 €
[ ] 4.000 - 6.000 €
[ ] Über 6.000 €
[ ] Kein festes Budget

───────────────────────────────────────────────────────────────
11. RECHTLICHES (für Impressum)
───────────────────────────────────────────────────────────────

Vollständiger Name (wie im Impressum):
_______________________________________________________

Umsatzsteuer-ID (falls vorhanden):
_______________________________________________________

Berufsbezeichnung & Kammer (falls relevant):
_______________________________________________________

Aufsichtsbehörde (falls relevant):
_______________________________________________________

───────────────────────────────────────────────────────────────
12. SONSTIGES
───────────────────────────────────────────────────────────────

Was ist Ihnen besonders wichtig?
_______________________________________________________
_______________________________________________________
_______________________________________________________

Gibt es etwas, das Sie unbedingt vermeiden möchten?
_______________________________________________________
_______________________________________________________

Weitere Anmerkungen:
_______________________________________________________
_______________________________________________________
_______________________________________________________

═══════════════════════════════════════════════════════════════

Bitte senden Sie das ausgefüllte Formular zusammen mit:
- Logo (falls vorhanden)
- Fotos (falls vorhanden)
- Testimonials (falls vorhanden)
- Bestehende Texte (falls vorhanden)

Vielen Dank!
```

---

## Checklisten

### Checkliste: Projekt-Start

```
[ ] Erstes Gespräch geführt
[ ] Kundenformular gesendet
[ ] Kundenformular erhalten und geprüft
[ ] Bestehende Website analysiert (falls vorhanden)
[ ] Angebot erstellt und gesendet
[ ] Angebot angenommen
[ ] Vertrag unterschrieben
[ ] Anzahlung erhalten
[ ] Account-Anleitung an Kunden gesendet
[ ] GitHub-Benutzername erhalten
[ ] Supabase-Zugangsdaten erhalten
[ ] Repository erstellt
[ ] Vercel-Projekt eingerichtet
[ ] Entwicklung gestartet
```

### Checkliste: Vor der Übergabe

```
[ ] Alle Seiten vollständig
[ ] Alle Texte eingepflegt
[ ] Alle Bilder optimiert
[ ] Mobile Version getestet
[ ] Formulare getestet
[ ] E-Mail-Benachrichtigungen funktionieren
[ ] Admin-Bereich funktioniert
[ ] SEO-Einstellungen korrekt
[ ] Impressum vollständig
[ ] Datenschutzerklärung vollständig
[ ] Cookie-Banner funktioniert
[ ] Performance-Check (Lighthouse > 90)
[ ] Keine Konsolen-Fehler
[ ] Domain verbunden (oder Anleitung bereit)
[ ] Übergabe-Dokument erstellt
```

### Checkliste: Nach der Übergabe

```
[ ] Restzahlung erhalten
[ ] Kunde hat Admin-Passwort geändert
[ ] Kunde hat dich als Collaborator entfernt
[ ] Kunde hat API-Keys rotiert
[ ] Support-Zeitraum kommuniziert
[ ] Testimonial angefragt
[ ] Projekt in Portfolio aufgenommen
[ ] Rechnung archiviert
```

---

## Tools & Ressourcen

### Nützliche Tools

| Tool | Zweck | Link |
|------|-------|------|
| **Excalidraw** | Wireframes/Skizzen | excalidraw.com |
| **Figma** | Design-Mockups | figma.com |
| **Calendly** | Terminbuchung | calendly.com |
| **Loom** | Video-Anleitungen | loom.com |
| **Notion** | Projekt-Dokumentation | notion.so |
| **Wave** | Rechnungen | waveapps.com |

### E-Mail-Vorlagen

Alle wichtigen E-Mails sind in diesem Dokument als Vorlagen enthalten:
- Erstkontakt-Follow-up
- Account-Setup-Anleitung
- Entwicklungs-Updates
- Review-Einladung
- Übergabe-E-Mail

---

## Tipps aus der Praxis

### Kommunikation

1. **Schnell antworten** - Innerhalb von 24 Stunden
2. **Klar kommunizieren** - Keine Fachbegriffe
3. **Erwartungen managen** - Lieber unter-versprechen
4. **Regelmäßige Updates** - Auch wenn nichts Neues ist
5. **Schriftlich festhalten** - Alles Wichtige per E-Mail bestätigen

### Häufige Probleme vermeiden

1. **"Scope Creep"** - Änderungen klar dokumentieren
2. **Fehlende Inhalte** - Deadlines für Kundeninhalte setzen
3. **Unklares Feedback** - Konkret nachfragen
4. **Zahlungsverzug** - Anzahlung vor Start

### Grenzen setzen

- Klare Arbeitszeiten kommunizieren
- Nicht am Wochenende antworten (außer Notfall)
- "Nein" sagen zu unrealistischen Anfragen
- Mehrarbeit fair berechnen

---

*Geschäftsprozess v1.0 - Vollständiger Leitfaden für Website-Projekte*
