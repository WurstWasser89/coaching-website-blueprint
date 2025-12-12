# Legal Templates (German)

Complete legal text templates for German coaching websites. GDPR-compliant and legally reviewed patterns.

**WICHTIG:** Diese Vorlagen dienen als Ausgangspunkt. Für rechtliche Sicherheit sollte ein Anwalt die finalen Texte prüfen.

---

## Übersicht

| Dokument | Rechtliche Grundlage | Pflicht |
|----------|---------------------|---------|
| Impressum | TMG §5, DDG §5 | Ja |
| Datenschutzerklärung | DSGVO Art. 13/14 | Ja |
| Cookie-Banner | TTDSG §25, DSGVO | Ja |
| AGB | Optional | Empfohlen |
| Widerrufsbelehrung | BGB §355 | Bei Fernabsatz |

---

## 1. Impressum

### Datenbankstruktur (site_content)

```json
{
  "impressum": {
    "title": {
      "de": "Impressum",
      "en": "Legal Notice"
    },
    "subtitle": {
      "de": "Angaben gemäß § 5 DDG",
      "en": "Information according to § 5 DDG"
    },
    "responsible": {
      "title": {
        "de": "Angaben gemäß § 5 DDG",
        "en": "Information according to § 5 DDG"
      },
      "name": "[VOLLSTÄNDIGER NAME]",
      "street": "[STRAßE HAUSNUMMER]",
      "city": "[PLZ ORT]"
    },
    "contact": {
      "title": {
        "de": "Kontakt",
        "en": "Contact"
      },
      "phone": "+49 [VORWAHL] [NUMMER]",
      "email": "kontakt@[domain].de"
    },
    "editorial": {
      "title": {
        "de": "Redaktionell verantwortlich",
        "en": "Editorially responsible"
      },
      "name": "[VOLLSTÄNDIGER NAME]",
      "street": "[STRAßE HAUSNUMMER]",
      "city": "[PLZ ORT]"
    },
    "euDispute": {
      "title": {
        "de": "EU-Streitschlichtung",
        "en": "EU Dispute Resolution"
      },
      "text": {
        "de": "Die Europäische Kommission stellt eine Plattform zur Online-Streitbeilegung (OS) bereit:",
        "en": "The European Commission provides a platform for online dispute resolution (OS):"
      },
      "link": "https://ec.europa.eu/consumers/odr/",
      "note": {
        "de": "Unsere E-Mail-Adresse finden Sie oben im Impressum.",
        "en": "You can find our email address in the legal notice above."
      }
    },
    "consumerDispute": {
      "title": {
        "de": "Verbraucherstreitbeilegung/Universalschlichtungsstelle",
        "en": "Consumer Dispute Resolution"
      },
      "text": {
        "de": "Wir sind nicht bereit oder verpflichtet, an Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle teilzunehmen. Die für uns zuständige Verbraucherschlichtungsstelle ist:",
        "en": "We are not willing or obliged to participate in dispute resolution proceedings before a consumer arbitration board. The consumer arbitration board responsible for us is:"
      },
      "link": "https://www.verbraucherschlichtungsstelle.de"
    },
    "dsa": {
      "title": {
        "de": "Zentrale Kontaktstelle nach dem Digital Services Act - DSA (Verordnung (EU) 2022/265)",
        "en": "Central Contact Point under the Digital Services Act"
      },
      "text": {
        "de": "Unsere zentrale Kontaktstelle für Nutzer und Behörden nach Art. 11, 12 DSA erreichen Sie wie folgt:",
        "en": "You can reach our central contact point for users and authorities according to Art. 11, 12 DSA as follows:"
      },
      "email": "kontakt@[domain].de",
      "phone": "+49 [VORWAHL] [NUMMER]",
      "languages": {
        "de": "Die für die Kommunikation zur Verfügung stehenden Sprachen sind: Deutsch, Englisch.",
        "en": "Languages available for communication: German, English."
      }
    }
  }
}
```

### Vollständiges Impressum Template

```
IMPRESSUM

Angaben gemäß § 5 DDG

[Vollständiger Vor- und Nachname]
[Straße Hausnummer]
[PLZ Ort]

Kontakt
Telefon: +49 [Vorwahl] [Nummer]
E-Mail: kontakt@[domain].de

Umsatzsteuer-ID
Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:
DE [NUMMER]
(Nur wenn vorhanden - Kleinunternehmer weglassen)

Redaktionell verantwortlich
[Vollständiger Vor- und Nachname]
[Straße Hausnummer]
[PLZ Ort]

EU-Streitschlichtung
Die Europäische Kommission stellt eine Plattform zur Online-Streitbeilegung (OS) bereit:
https://ec.europa.eu/consumers/odr/

Unsere E-Mail-Adresse finden Sie oben im Impressum.

Verbraucherstreitbeilegung/Universalschlichtungsstelle
Wir sind nicht bereit oder verpflichtet, an Streitbeilegungsverfahren vor einer
Verbraucherschlichtungsstelle teilzunehmen.

Zentrale Kontaktstelle nach dem Digital Services Act - DSA (Verordnung (EU) 2022/265)
Unsere zentrale Kontaktstelle für Nutzer und Behörden nach Art. 11, 12 DSA erreichen Sie wie folgt:
E-Mail: kontakt@[domain].de
Telefon: +49 [Vorwahl] [Nummer]

Die für die Kommunikation zur Verfügung stehenden Sprachen sind: Deutsch, Englisch.
```

---

## 2. Datenschutzerklärung

### Datenbankstruktur (site_content)

```json
{
  "datenschutz": {
    "title": {
      "de": "Datenschutzerklärung",
      "en": "Privacy Policy"
    },
    "subtitle": {
      "de": "Informationen zum Umgang mit Ihren personenbezogenen Daten",
      "en": "Information about the handling of your personal data"
    },
    "section1": {
      "title": {
        "de": "1. Datenschutz auf einen Blick",
        "en": "1. Privacy at a Glance"
      },
      "allgemein": {
        "title": {
          "de": "Allgemeine Hinweise",
          "en": "General Information"
        },
        "text": {
          "de": "Die folgenden Hinweise geben einen einfachen Überblick darüber, was mit Ihren personenbezogenen Daten passiert, wenn Sie diese Website besuchen. Personenbezogene Daten sind alle Daten, mit denen Sie persönlich identifiziert werden können. Ausführliche Informationen zum Thema Datenschutz entnehmen Sie unserer unter diesem Text aufgeführten Datenschutzerklärung.",
          "en": "The following information provides a simple overview of what happens to your personal data when you visit this website."
        }
      },
      "datenerfassung": {
        "title": {
          "de": "Datenerfassung auf dieser Website",
          "en": "Data Collection on this Website"
        },
        "text": {
          "de": "Die Datenverarbeitung auf dieser Website erfolgt durch den Websitebetreiber. Dessen Kontaktdaten können Sie dem Abschnitt „Hinweis zur Verantwortlichen Stelle" in dieser Datenschutzerklärung entnehmen.",
          "en": "Data processing on this website is carried out by the website operator."
        }
      },
      "wieErfassen": {
        "title": {
          "de": "Wie erfassen wir Ihre Daten?",
          "en": "How do we collect your data?"
        },
        "text": {
          "de": "Ihre Daten werden zum einen dadurch erhoben, dass Sie uns diese mitteilen. Hierbei kann es sich z.B. um Daten handeln, die Sie in ein Kontaktformular eingeben. Andere Daten werden automatisch oder nach Ihrer Einwilligung beim Besuch der Website durch unsere IT-Systeme erfasst. Das sind vor allem technische Daten (z.B. Internetbrowser, Betriebssystem oder Uhrzeit des Seitenaufrufs).",
          "en": "Your data is collected when you provide it to us or automatically when you visit the website."
        }
      },
      "wofuer": {
        "title": {
          "de": "Wofür nutzen wir Ihre Daten?",
          "en": "What do we use your data for?"
        },
        "text": {
          "de": "Ein Teil der Daten wird erhoben, um eine fehlerfreie Bereitstellung der Website zu gewährleisten. Andere Daten können zur Analyse Ihres Nutzerverhaltens verwendet werden.",
          "en": "Some of the data is collected to ensure error-free provision of the website."
        }
      },
      "rechte": {
        "title": {
          "de": "Welche Rechte haben Sie bezüglich Ihrer Daten?",
          "en": "What rights do you have regarding your data?"
        },
        "text": {
          "de": "Sie haben jederzeit das Recht, unentgeltlich Auskunft über Herkunft, Empfänger und Zweck Ihrer gespeicherten personenbezogenen Daten zu erhalten. Sie haben außerdem ein Recht, die Berichtigung oder Löschung dieser Daten zu verlangen. Wenn Sie eine Einwilligung zur Datenverarbeitung erteilt haben, können Sie diese Einwilligung jederzeit für die Zukunft widerrufen. Außerdem haben Sie das Recht, unter bestimmten Umständen die Einschränkung der Verarbeitung Ihrer personenbezogenen Daten zu verlangen.",
          "en": "You have the right to receive information about your stored personal data free of charge at any time."
        }
      }
    },
    "section2": {
      "title": {
        "de": "2. Hosting",
        "en": "2. Hosting"
      },
      "extern": {
        "title": {
          "de": "Externes Hosting",
          "en": "External Hosting"
        },
        "text": {
          "de": "Diese Website wird bei einem externen Dienstleister gehostet (Hoster). Die personenbezogenen Daten, die auf dieser Website erfasst werden, werden auf den Servern des Hosters gespeichert. Hierbei kann es sich v.a. um IP-Adressen, Kontaktanfragen, Meta- und Kommunikationsdaten, Vertragsdaten, Kontaktdaten, Namen, Websitezugriffe und sonstige Daten, die über eine Website generiert werden, handeln.",
          "en": "This website is hosted by an external service provider (host)."
        }
      },
      "hoster": {
        "title": {
          "de": "Vercel / Netlify",
          "en": "Vercel / Netlify"
        },
        "text": {
          "de": "Wir nutzen Vercel/Netlify für das Hosting dieser Website. Anbieter ist die Vercel Inc., 340 S Lemon Ave #4133, Walnut, CA 91789, USA. Wenn Sie unsere Website besuchen, werden Ihre personenbezogenen Daten auf den Servern von Vercel verarbeitet. Hierbei können auch personenbezogene Daten an den Server von Vercel in den USA übermittelt werden. Die Datenübertragung in die USA wird auf die Standardvertragsklauseln der EU-Kommission gestützt. Details finden Sie hier: https://vercel.com/legal/dpa",
          "en": "We use Vercel/Netlify for hosting this website."
        }
      },
      "supabase": {
        "title": {
          "de": "Supabase",
          "en": "Supabase"
        },
        "text": {
          "de": "Wir nutzen Supabase als Backend-Service für Datenbanken und Authentifizierung. Anbieter ist Supabase Inc., 970 Toa Payoh North #07-04, Singapore 318992. Bei der Nutzung werden Daten auf Servern von Supabase verarbeitet. Die Datenverarbeitung erfolgt auf Grundlage unseres berechtigten Interesses an einer effizienten und sicheren Bereitstellung unserer Website. Details: https://supabase.com/privacy",
          "en": "We use Supabase as a backend service for databases and authentication."
        }
      },
      "avv": {
        "title": {
          "de": "Auftragsverarbeitung",
          "en": "Order Processing"
        },
        "text": {
          "de": "Wir haben einen Vertrag über Auftragsverarbeitung (AVV) zur Nutzung des oben genannten Dienstes geschlossen. Hierbei handelt es sich um einen datenschutzrechtlich vorgeschriebenen Vertrag, der gewährleistet, dass dieser die personenbezogenen Daten unserer Websitebesucher nur nach unseren Weisungen und unter Einhaltung der DSGVO verarbeitet.",
          "en": "We have concluded a data processing agreement (DPA) for the use of the above-mentioned service."
        }
      }
    },
    "section3": {
      "title": {
        "de": "3. Allgemeine Hinweise und Pflichtinformationen",
        "en": "3. General Information and Mandatory Disclosures"
      },
      "datenschutz": {
        "title": {
          "de": "Datenschutz",
          "en": "Data Protection"
        },
        "text": {
          "de": "Die Betreiber dieser Seiten nehmen den Schutz Ihrer persönlichen Daten sehr ernst. Wir behandeln Ihre personenbezogenen Daten vertraulich und entsprechend den gesetzlichen Datenschutzvorschriften sowie dieser Datenschutzerklärung. Wenn Sie diese Website benutzen, werden verschiedene personenbezogene Daten erhoben. Die vorliegende Datenschutzerklärung erläutert, welche Daten wir erheben und wofür wir sie nutzen.",
          "en": "The operators of these pages take the protection of your personal data very seriously."
        }
      },
      "verantwortlich": {
        "title": {
          "de": "Hinweis zur verantwortlichen Stelle",
          "en": "Responsible Party"
        },
        "text": {
          "de": "Die verantwortliche Stelle für die Datenverarbeitung auf dieser Website ist:\n\n[Vollständiger Name]\n[Straße Hausnummer]\n[PLZ Ort]\n\nTelefon: +49 [Vorwahl] [Nummer]\nE-Mail: kontakt@[domain].de\n\nVerantwortliche Stelle ist die natürliche oder juristische Person, die allein oder gemeinsam mit anderen über die Zwecke und Mittel der Verarbeitung von personenbezogenen Daten entscheidet.",
          "en": "The responsible party for data processing on this website is..."
        }
      },
      "speicherdauer": {
        "title": {
          "de": "Speicherdauer",
          "en": "Storage Duration"
        },
        "text": {
          "de": "Soweit innerhalb dieser Datenschutzerklärung keine speziellere Speicherdauer genannt wurde, verbleiben Ihre personenbezogenen Daten bei uns, bis der Zweck für die Datenverarbeitung entfällt. Wenn Sie ein berechtigtes Löschersuchen geltend machen oder eine Einwilligung zur Datenverarbeitung widerrufen, werden Ihre Daten gelöscht, sofern wir keine anderen rechtlich zulässigen Gründe für die Speicherung Ihrer personenbezogenen Daten haben.",
          "en": "Unless a more specific storage period has been mentioned within this privacy policy, your personal data will remain with us until the purpose for processing no longer applies."
        }
      },
      "widerruf": {
        "title": {
          "de": "Widerruf Ihrer Einwilligung zur Datenverarbeitung",
          "en": "Revocation of Consent"
        },
        "text": {
          "de": "Viele Datenverarbeitungsvorgänge sind nur mit Ihrer ausdrücklichen Einwilligung möglich. Sie können eine bereits erteilte Einwilligung jederzeit widerrufen. Die Rechtmäßigkeit der bis zum Widerruf erfolgten Datenverarbeitung bleibt vom Widerruf unberührt.",
          "en": "Many data processing operations are only possible with your express consent. You can revoke consent you have already given at any time."
        }
      },
      "beschwerde": {
        "title": {
          "de": "Beschwerderecht bei der zuständigen Aufsichtsbehörde",
          "en": "Right to Lodge a Complaint"
        },
        "text": {
          "de": "Im Falle von Verstößen gegen die DSGVO steht den Betroffenen ein Beschwerderecht bei einer Aufsichtsbehörde zu. Zuständige Aufsichtsbehörde in datenschutzrechtlichen Fragen ist der Landesdatenschutzbeauftragte des Bundeslandes, in dem der Verantwortliche seinen Sitz hat.",
          "en": "In the event of violations of the GDPR, data subjects have the right to lodge a complaint with a supervisory authority."
        }
      },
      "portabilitaet": {
        "title": {
          "de": "Recht auf Datenübertragbarkeit",
          "en": "Right to Data Portability"
        },
        "text": {
          "de": "Sie haben das Recht, Daten, die wir auf Grundlage Ihrer Einwilligung oder in Erfüllung eines Vertrags automatisiert verarbeiten, an sich oder an einen Dritten in einem gängigen, maschinenlesbaren Format aushändigen zu lassen.",
          "en": "You have the right to have data that we process automatically based on your consent or in fulfillment of a contract handed over to you or to a third party in a common, machine-readable format."
        }
      },
      "auskunft": {
        "title": {
          "de": "Auskunft, Berichtigung und Löschung",
          "en": "Information, Correction and Deletion"
        },
        "text": {
          "de": "Sie haben im Rahmen der geltenden gesetzlichen Bestimmungen jederzeit das Recht auf unentgeltliche Auskunft über Ihre gespeicherten personenbezogenen Daten, deren Herkunft und Empfänger und den Zweck der Datenverarbeitung und ggf. ein Recht auf Berichtigung oder Löschung dieser Daten.",
          "en": "Within the framework of applicable legal provisions, you have the right to free information about your stored personal data at any time."
        }
      },
      "ssl": {
        "title": {
          "de": "SSL- bzw. TLS-Verschlüsselung",
          "en": "SSL/TLS Encryption"
        },
        "text": {
          "de": "Diese Seite nutzt aus Sicherheitsgründen und zum Schutz der Übertragung vertraulicher Inhalte eine SSL- bzw. TLS-Verschlüsselung. Eine verschlüsselte Verbindung erkennen Sie daran, dass die Adresszeile des Browsers von „http://" auf „https://" wechselt und an dem Schloss-Symbol in Ihrer Browserzeile.",
          "en": "This site uses SSL or TLS encryption for security reasons and to protect the transmission of confidential content."
        }
      }
    },
    "section4": {
      "title": {
        "de": "4. Datenerfassung auf dieser Website",
        "en": "4. Data Collection on this Website"
      },
      "logs": {
        "title": {
          "de": "Server-Log-Dateien",
          "en": "Server Log Files"
        },
        "text": {
          "de": "Der Provider der Seiten erhebt und speichert automatisch Informationen in so genannten Server-Log-Dateien, die Ihr Browser automatisch an uns übermittelt. Dies sind: Browsertyp und Browserversion, verwendetes Betriebssystem, Referrer URL, Hostname des zugreifenden Rechners, Uhrzeit der Serveranfrage, IP-Adresse. Eine Zusammenführung dieser Daten mit anderen Datenquellen wird nicht vorgenommen. Grundlage ist Art. 6 Abs. 1 lit. f DSGVO.",
          "en": "The provider of the pages automatically collects and stores information in so-called server log files."
        }
      },
      "kontakt": {
        "title": {
          "de": "Kontaktformular",
          "en": "Contact Form"
        },
        "text": {
          "de": "Wenn Sie uns per Kontaktformular Anfragen zukommen lassen, werden Ihre Angaben aus dem Anfrageformular inklusive der von Ihnen dort angegebenen Kontaktdaten zwecks Bearbeitung der Anfrage und für den Fall von Anschlussfragen bei uns gespeichert. Diese Daten geben wir nicht ohne Ihre Einwilligung weiter. Grundlage ist Art. 6 Abs. 1 lit. b DSGVO.",
          "en": "If you send us inquiries via the contact form, your details from the inquiry form will be stored."
        }
      },
      "anfrage": {
        "title": {
          "de": "Anfrage per E-Mail oder Telefon",
          "en": "Inquiry by Email or Phone"
        },
        "text": {
          "de": "Wenn Sie uns per E-Mail oder Telefon kontaktieren, wird Ihre Anfrage inklusive aller daraus hervorgehenden personenbezogenen Daten bei uns gespeichert. Diese Daten geben wir nicht ohne Ihre Einwilligung weiter. Grundlage ist Art. 6 Abs. 1 lit. b DSGVO.",
          "en": "If you contact us by email or telephone, your inquiry including all personal data will be stored."
        }
      },
      "newsletter": {
        "title": {
          "de": "Newsletter",
          "en": "Newsletter"
        },
        "text": {
          "de": "Wenn Sie den auf der Website angebotenen Newsletter beziehen möchten, benötigen wir von Ihnen eine E-Mail-Adresse sowie Informationen, welche uns die Überprüfung gestatten, dass Sie der Inhaber der angegebenen E-Mail-Adresse sind (Double-Opt-In). Die Verarbeitung erfolgt auf Grundlage Ihrer Einwilligung (Art. 6 Abs. 1 lit. a DSGVO). Die erteilte Einwilligung können Sie jederzeit widerrufen. Die Rechtmäßigkeit der bereits erfolgten Datenverarbeitung bleibt vom Widerruf unberührt.",
          "en": "If you would like to receive the newsletter offered on the website, we require an email address from you."
        }
      },
      "buchungen": {
        "title": {
          "de": "Buchungen und Terminanfragen",
          "en": "Bookings and Appointment Requests"
        },
        "text": {
          "de": "Bei Buchungen und Terminanfragen erheben wir die folgenden Daten: Name, E-Mail-Adresse, Telefonnummer (optional), Nachricht. Diese Daten werden zur Bearbeitung Ihrer Anfrage und zur Durchführung vorvertraglicher Maßnahmen verarbeitet. Grundlage ist Art. 6 Abs. 1 lit. b DSGVO. Nach Abschluss des Vorgangs werden die Daten entsprechend der gesetzlichen Aufbewahrungsfristen gespeichert.",
          "en": "For bookings and appointment requests, we collect name, email, phone (optional), and message."
        }
      }
    },
    "section5": {
      "title": {
        "de": "5. Soziale Medien",
        "en": "5. Social Media"
      },
      "linkedin": {
        "title": {
          "de": "LinkedIn",
          "en": "LinkedIn"
        },
        "text": {
          "de": "Diese Website enthält Links zu unserem LinkedIn-Profil. Anbieter ist die LinkedIn Ireland Unlimited Company, Wilton Plaza, Wilton Place, Dublin 2, Irland. Wenn Sie auf einen LinkedIn-Link klicken, werden Sie auf unser LinkedIn-Profil weitergeleitet. Dabei kann LinkedIn Ihre IP-Adresse und weitere Informationen erfassen. Weitere Informationen finden Sie in der Datenschutzerklärung von LinkedIn: https://www.linkedin.com/legal/privacy-policy",
          "en": "This website contains links to our LinkedIn profile."
        }
      }
    },
    "section6": {
      "title": {
        "de": "6. Plugins und Tools",
        "en": "6. Plugins and Tools"
      },
      "youtube": {
        "title": {
          "de": "YouTube",
          "en": "YouTube"
        },
        "text": {
          "de": "Diese Website bindet Videos der Website YouTube ein. Betreiber ist die Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Irland. Wir nutzen YouTube im erweiterten Datenschutzmodus. Dieser Modus bewirkt, dass YouTube keine Informationen über die Besucher auf dieser Website speichert, bevor diese sich das Video ansehen. Grundlage ist Art. 6 Abs. 1 lit. f DSGVO. Weitere Informationen: https://policies.google.com/privacy",
          "en": "This website embeds videos from YouTube."
        }
      },
      "fonts": {
        "title": {
          "de": "Lokale Schriftarten",
          "en": "Local Fonts"
        },
        "text": {
          "de": "Diese Website verwendet lokal gehostete Schriftarten. Es findet keine Verbindung zu externen Servern (wie Google Fonts) statt. Die Schriftarten werden direkt von unserem Server geladen.",
          "en": "This website uses locally hosted fonts. There is no connection to external servers."
        }
      }
    },
    "section7": {
      "title": {
        "de": "7. eCommerce und Zahlungsanbieter",
        "en": "7. eCommerce and Payment Providers"
      },
      "daten": {
        "title": {
          "de": "Verarbeiten von Kunden- und Vertragsdaten",
          "en": "Processing of Customer and Contract Data"
        },
        "text": {
          "de": "Wir erheben, verarbeiten und nutzen personenbezogene Kunden- und Vertragsdaten zur Begründung, inhaltlichen Ausgestaltung und Änderung unserer Vertragsbeziehungen. Grundlage ist Art. 6 Abs. 1 lit. b DSGVO.",
          "en": "We collect, process and use personal customer and contract data for establishing, shaping and modifying our contractual relationships."
        }
      },
      "tools": {
        "title": {
          "de": "Zahlungsabwicklung",
          "en": "Payment Processing"
        },
        "text": {
          "de": "Die Zahlung erfolgt per Rechnung oder Überweisung. Eine Weitergabe Ihrer Daten an Dritte findet nur statt, soweit dies für die Vertragsabwicklung erforderlich ist oder Sie ausdrücklich eingewilligt haben.",
          "en": "Payment is made by invoice or bank transfer."
        }
      }
    },
    "section8": {
      "title": {
        "de": "8. KI-gestützte Funktionen",
        "en": "8. AI-powered Features"
      },
      "ki": {
        "title": {
          "de": "Chatbot",
          "en": "Chatbot"
        },
        "text": {
          "de": "Diese Website verwendet einen KI-gestützten Chatbot zur Beantwortung von Fragen. Der Chatbot wird über OpenRouter (Anthropic Claude) betrieben. Bei der Nutzung werden Ihre Eingaben an OpenRouter übermittelt und dort verarbeitet. Wir speichern keine Chatverläufe dauerhaft. Die Nutzung des Chatbots ist freiwillig. Grundlage ist Art. 6 Abs. 1 lit. f DSGVO.",
          "en": "This website uses an AI-powered chatbot to answer questions."
        }
      },
      "verarbeitung": {
        "title": {
          "de": "KI-Bildgenerierung (Admin)",
          "en": "AI Image Generation (Admin)"
        },
        "text": {
          "de": "Im Administrationsbereich können Bilder mittels KI generiert werden. Dafür werden Textbeschreibungen (Prompts) an Replicate/fal.ai übermittelt. Diese Funktion ist nur für autorisierte Administratoren zugänglich und verarbeitet keine personenbezogenen Besucherdaten.",
          "en": "In the admin area, images can be generated using AI."
        }
      },
      "hinweis": {
        "title": {
          "de": "Hinweis zu KI-generierten Inhalten",
          "en": "Notice on AI-generated Content"
        },
        "text": {
          "de": "Einige Bilder auf dieser Website wurden mit Hilfe von künstlicher Intelligenz erstellt. Diese Bilder stellen keine realen Personen oder Orte dar, sofern nicht anders angegeben.",
          "en": "Some images on this website were created using artificial intelligence."
        }
      }
    }
  }
}
```

---

## 3. Cookie-Banner

### Implementation (CookieBanner.tsx)

```typescript
// Cookie consent states
type ConsentState = 'pending' | 'accepted' | 'declined' | 'custom'

interface CookiePreferences {
  necessary: boolean      // Always true, cannot be disabled
  analytics: boolean      // Google Analytics, etc.
  marketing: boolean      // Facebook Pixel, etc.
  functional: boolean     // Preferences, language settings
}

// Default preferences
const defaultPreferences: CookiePreferences = {
  necessary: true,
  analytics: false,
  marketing: false,
  functional: true
}
```

### Cookie-Banner Texte

```json
{
  "cookieBanner": {
    "title": {
      "de": "Cookie-Einstellungen",
      "en": "Cookie Settings"
    },
    "description": {
      "de": "Wir verwenden Cookies, um Ihnen die bestmögliche Erfahrung auf unserer Website zu bieten. Sie können Ihre Einstellungen jederzeit anpassen.",
      "en": "We use cookies to provide you with the best possible experience on our website. You can adjust your settings at any time."
    },
    "acceptAll": {
      "de": "Alle akzeptieren",
      "en": "Accept All"
    },
    "declineAll": {
      "de": "Nur notwendige",
      "en": "Only Necessary"
    },
    "customize": {
      "de": "Anpassen",
      "en": "Customize"
    },
    "save": {
      "de": "Einstellungen speichern",
      "en": "Save Settings"
    },
    "categories": {
      "necessary": {
        "title": {
          "de": "Notwendig",
          "en": "Necessary"
        },
        "description": {
          "de": "Diese Cookies sind für die Grundfunktionen der Website erforderlich und können nicht deaktiviert werden.",
          "en": "These cookies are required for the basic functions of the website and cannot be disabled."
        }
      },
      "functional": {
        "title": {
          "de": "Funktional",
          "en": "Functional"
        },
        "description": {
          "de": "Diese Cookies ermöglichen erweiterte Funktionen wie Spracheinstellungen und Theme-Präferenzen.",
          "en": "These cookies enable enhanced features such as language settings and theme preferences."
        }
      },
      "analytics": {
        "title": {
          "de": "Analyse",
          "en": "Analytics"
        },
        "description": {
          "de": "Diese Cookies helfen uns zu verstehen, wie Besucher mit unserer Website interagieren.",
          "en": "These cookies help us understand how visitors interact with our website."
        }
      },
      "marketing": {
        "title": {
          "de": "Marketing",
          "en": "Marketing"
        },
        "description": {
          "de": "Diese Cookies werden verwendet, um Werbung relevanter für Sie zu gestalten.",
          "en": "These cookies are used to make advertising more relevant to you."
        }
      }
    },
    "privacyLink": {
      "de": "Mehr erfahren Sie in unserer Datenschutzerklärung.",
      "en": "Learn more in our Privacy Policy."
    }
  }
}
```

### Cookie-Banner Komponente Pattern

```typescript
export function CookieBanner() {
  const [showBanner, setShowBanner] = useState(false)
  const [showDetails, setShowDetails] = useState(false)
  const [preferences, setPreferences] = useState<CookiePreferences>(defaultPreferences)
  const { language } = useLanguage()

  useEffect(() => {
    // Check if consent was already given
    const consent = localStorage.getItem('cookie-consent')
    if (!consent) {
      setShowBanner(true)
    }
  }, [])

  const handleAcceptAll = () => {
    const allAccepted: CookiePreferences = {
      necessary: true,
      analytics: true,
      marketing: true,
      functional: true
    }
    saveConsent(allAccepted)
  }

  const handleDeclineAll = () => {
    const onlyNecessary: CookiePreferences = {
      necessary: true,
      analytics: false,
      marketing: false,
      functional: false
    }
    saveConsent(onlyNecessary)
  }

  const saveConsent = (prefs: CookiePreferences) => {
    localStorage.setItem('cookie-consent', JSON.stringify({
      preferences: prefs,
      timestamp: new Date().toISOString(),
      version: '1.0'
    }))
    setShowBanner(false)

    // Initialize services based on consent
    if (prefs.analytics) {
      // Initialize analytics
    }
    if (prefs.marketing) {
      // Initialize marketing pixels
    }
  }

  if (!showBanner) return null

  return (
    <div className="fixed bottom-0 left-0 right-0 z-50 p-4 bg-surface border-t border-border">
      {/* Banner content */}
    </div>
  )
}
```

---

## 4. Widerrufsbelehrung (für digitale Dienstleistungen)

```
WIDERRUFSBELEHRUNG

Widerrufsrecht

Sie haben das Recht, binnen vierzehn Tagen ohne Angabe von Gründen diesen Vertrag zu widerrufen.

Die Widerrufsfrist beträgt vierzehn Tage ab dem Tag des Vertragsabschlusses.

Um Ihr Widerrufsrecht auszuüben, müssen Sie uns

[Vollständiger Name]
[Straße Hausnummer]
[PLZ Ort]
E-Mail: kontakt@[domain].de
Telefon: +49 [Vorwahl] [Nummer]

mittels einer eindeutigen Erklärung (z.B. ein mit der Post versandter Brief oder E-Mail) über Ihren Entschluss, diesen Vertrag zu widerrufen, informieren.

Zur Wahrung der Widerrufsfrist reicht es aus, dass Sie die Mitteilung über die Ausübung des Widerrufsrechts vor Ablauf der Widerrufsfrist absenden.

Folgen des Widerrufs

Wenn Sie diesen Vertrag widerrufen, haben wir Ihnen alle Zahlungen, die wir von Ihnen erhalten haben, einschließlich der Lieferkosten (mit Ausnahme der zusätzlichen Kosten, die sich daraus ergeben, dass Sie eine andere Art der Lieferung als die von uns angebotene, günstigste Standardlieferung gewählt haben), unverzüglich und spätestens binnen vierzehn Tagen ab dem Tag zurückzuzahlen, an dem die Mitteilung über Ihren Widerruf dieses Vertrags bei uns eingegangen ist.

Für diese Rückzahlung verwenden wir dasselbe Zahlungsmittel, das Sie bei der ursprünglichen Transaktion eingesetzt haben, es sei denn, mit Ihnen wurde ausdrücklich etwas anderes vereinbart; in keinem Fall werden Ihnen wegen dieser Rückzahlung Entgelte berechnet.

Besonderer Hinweis:

Ihr Widerrufsrecht erlischt vorzeitig, wenn wir mit der Ausführung der Dienstleistung begonnen haben, nachdem Sie ausdrücklich zugestimmt haben, dass wir mit der Ausführung der Dienstleistung vor Ablauf der Widerrufsfrist beginnen, und Sie Ihre Kenntnis davon bestätigt haben, dass Sie durch Ihre Zustimmung mit Beginn der Ausführung der Dienstleistung Ihr Widerrufsrecht verlieren.
```

---

## 5. Drittanbieter-Dienste Dokumentation

### Verwendete Dienste

| Dienst | Zweck | Rechtsgrundlage | DPA erforderlich |
|--------|-------|-----------------|------------------|
| Vercel/Netlify | Hosting | Art. 6 Abs. 1 lit. f DSGVO | Ja |
| Supabase | Datenbank, Auth | Art. 6 Abs. 1 lit. f DSGVO | Ja |
| OpenRouter | KI-Chatbot | Art. 6 Abs. 1 lit. f DSGVO | Ja |
| Replicate/fal.ai | Bildgenerierung | Art. 6 Abs. 1 lit. f DSGVO | Ja |
| YouTube | Video-Einbettung | Art. 6 Abs. 1 lit. f DSGVO | Nein (Privacy Mode) |

### Datenschutz-Links der Anbieter

```
Vercel: https://vercel.com/legal/privacy-policy
Netlify: https://www.netlify.com/privacy/
Supabase: https://supabase.com/privacy
OpenRouter: https://openrouter.ai/privacy
Replicate: https://replicate.com/privacy
fal.ai: https://fal.ai/privacy
YouTube: https://policies.google.com/privacy
LinkedIn: https://www.linkedin.com/legal/privacy-policy
```

---

## 6. Checkliste für neue Projekte

### Vor dem Launch
- [ ] Impressum mit korrekten Daten angelegt
- [ ] Datenschutzerklärung vollständig
- [ ] Cookie-Banner implementiert
- [ ] Alle Drittanbieter in Datenschutzerklärung aufgeführt
- [ ] AVV mit allen Auftragsverarbeitern abgeschlossen
- [ ] SSL/TLS aktiviert
- [ ] Kontaktformular mit Datenschutz-Checkbox
- [ ] Newsletter mit Double-Opt-In
- [ ] Widerrufsbelehrung (falls Fernabsatz)

### Jährlich prüfen
- [ ] Datenschutzerklärung auf Aktualität
- [ ] Neue Drittanbieter hinzufügen
- [ ] Veraltete Dienste entfernen
- [ ] AVVs erneuern falls nötig
- [ ] Kontaktdaten aktuell

---

## 7. Rechtliche Hinweise zu KI-generierten Inhalten

### Empfohlener Disclaimer für AI-Bilder

```
Hinweis: Einige Bilder auf dieser Website wurden mit Hilfe von künstlicher
Intelligenz erstellt und stellen keine realen Personen oder spezifischen
Orte dar, sofern nicht anders angegeben.
```

### Footer-Integration

```typescript
<footer>
  {/* ... other footer content ... */}
  <p className="text-xs text-muted mt-4">
    * Einige Bilder wurden mit KI generiert und zeigen keine realen Personen.
  </p>
</footer>
```

---

## 8. DSGVO-Rechte Implementation

### Datenauskunft-Anfrage Handling

```typescript
// In AdminContacts.tsx or separate GDPR handler

interface GDPRRequest {
  type: 'access' | 'deletion' | 'rectification' | 'portability'
  email: string
  requestDate: string
  completedDate?: string
  status: 'pending' | 'processing' | 'completed'
}

// Export user data function
async function exportUserData(email: string) {
  const { data: contacts } = await supabase
    .from('contact_submissions')
    .select('*')
    .eq('email', email)

  const { data: bookings } = await supabase
    .from('bookings')
    .select('*')
    .eq('email', email)

  const { data: newsletter } = await supabase
    .from('newsletter_subscribers')
    .select('*')
    .eq('email', email)

  return {
    exportDate: new Date().toISOString(),
    contacts,
    bookings,
    newsletter
  }
}

// Delete user data function
async function deleteUserData(email: string) {
  await supabase
    .from('contact_submissions')
    .delete()
    .eq('email', email)

  await supabase
    .from('bookings')
    .delete()
    .eq('email', email)

  await supabase
    .from('newsletter_subscribers')
    .delete()
    .eq('email', email)
}
```

---

*LEGAL_TEMPLATES.md v1.0 - GDPR-compliant legal text templates for German coaching websites*
