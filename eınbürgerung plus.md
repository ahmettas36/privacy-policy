# EINBÜRGERUNG PLUS – PROFESSIONELLER PROMPT ZUR ERSTELLUNG EINER DATENSCHUTZERKLÄRUNG

Erstelle anhand der folgenden vollständigen technischen Analyse eine professionelle, umfassende, rechtlich vorsichtige und für die Veröffentlichung im Google Play Store geeignete **Datenschutzerklärung** für meine mobile Anwendung.

## 1. GRUNDLEGENDE ANWEISUNGEN

Ich bin der Entwickler einer Android-App namens **Einbürgerung Plus**.

Die Anwendung ist eine unabhängige Bildungs- und Lernanwendung, die Nutzer bei der Vorbereitung auf den deutschen Einbürgerungstest (**Einbürgerungstest**) unterstützt.

Die Datenschutzerklärung darf keine allgemeine oder oberflächliche Standardvorlage sein.

Sie muss insbesondere folgende Bereiche berücksichtigen:

* Anforderungen des Google Play Stores
* Übereinstimmung mit den Angaben im Google Play Data Safety Bereich
* Google AdMob
* Google Play Billing
* DSGVO / GDPR
* Datenschutz- und Einwilligungsanforderungen für den EWR
* Vereinigtes Königreich und Schweiz, soweit anwendbar
* Türkisches Datenschutzrecht (KVKK), soweit anwendbar
* Lokale Speicherung auf dem Gerät
* Drittanbieter-Dienste
* Datenlöschung
* Speicherdauer
* Internationale Datenübermittlungen
* Werbung
* Datenschutz von Kindern
* Hinweis darauf, dass es sich nicht um eine offizielle staatliche Anwendung handelt
* Inhalte und Urheberrechte
* Rechte der Nutzer
* Kontaktinformationen

Verwende keine unbelegten rechtlichen oder technischen Behauptungen.

Vermeide insbesondere übermäßig absolute Aussagen wie:

* „Es werden niemals Daten verarbeitet.“
* „Google erhebt keinerlei Daten.“
* „Die Anwendung ist vollständig anonym.“
* „Die Anwendung ist vollkommen sicher.“
* „Die Inhalte sind gemeinfrei.“
* „Ein Datenverlust ist unmöglich.“

Unterscheide klar zwischen Daten, die vom Entwickler selbst verarbeitet werden, und Daten, die von Drittanbietern wie Google im Rahmen ihrer eigenen Dienste verarbeitet werden.

---

# 2. INFORMATIONEN ZUR ANWENDUNG

Name der Anwendung:

**Einbürgerung Plus**

Package Name:

**com.einbuergerungplus.app**

Zweck der Anwendung:

**Vorbereitung auf den deutschen Einbürgerungstest durch Übungsfragen, Tests, Prüfungssimulationen und persönliche Lernfortschrittsfunktionen.**

Plattform:

Android

Technologien:

* Kotlin
* Jetpack Compose
* Room Database / SQLite
* DataStore oder SharedPreferences

Minimale Android SDK-Version:

24

Die Anwendung kann kostenlos heruntergeladen und genutzt werden und bietet optionale Premium-Käufe.

Premium-Produkte:

* Wöchentliches Premium-Abonnement
* Monatliches Premium-Abonnement
* Lebenslanges Premium / einmaliger Kauf

Zahlungssystem:

**Google Play Billing**

Werbeplattform:

**Google AdMob**

Werbeformate:

* Banner
* Interstitial
* Rewarded Ads / Belohnte Werbung

Es gibt kein Benutzerkontosystem.

Es gibt keine Registrierung oder Anmeldung.

Es gibt keinen vom Entwickler betriebenen Backend-Server.

Es gibt keine vom Entwickler betriebene eigene API.

Firebase wird nicht verwendet.

Firebase Analytics wird nicht verwendet.

Firebase Crashlytics wird nicht verwendet.

Google Analytics wird nicht verwendet.

Mixpanel oder ein anderes separates Drittanbieter-Analytics-System wird nicht verwendet.

---

# 3. DATENARCHITEKTUR DER ANWENDUNG

Die Anwendung arbeitet überwiegend clientseitig.

Fragen und Lerninhalte werden lokal auf dem Gerät des Nutzers gespeichert.

Auch der Lernfortschritt des Nutzers wird lokal gespeichert.

Die lokale Room-Datenbank / SQLite-Datenbank kann beispielsweise folgende Informationen enthalten:

* Beantwortete Fragen
* Richtige und falsche Antworten
* Verlauf falsch beantworteter Fragen
* Favorisierte Fragen
* Tägliche Lernziele
* Täglicher Lernfortschritt / Streak
* Abgeschlossene Tests
* Statistiken
* Ausgewählte Sprache
* Ausgewähltes deutsches Bundesland
* Lokaler Status der Premium-Berechtigung

Diese Informationen werden nicht an einen vom Entwickler betriebenen Server übertragen.

Da kein Benutzerkontosystem vorhanden ist, werden diese lokalen Daten vom Entwickler nicht mit einem zentralen Benutzerprofil verknüpft.

---

# 4. PERSONENBEZOGENE DATEN, DIE NICHT DIREKT VON DER ANWENDUNG ERHOBEN WERDEN

Die Anwendung selbst erhebt oder speichert über ein vom Entwickler betriebenes Backend keine der folgenden Datenkategorien:

* Vorname
* Nachname
* Vollständiger Name
* E-Mail-Adresse
* Telefonnummer
* Benutzername
* Passwort
* Profilfoto
* GPS-Standort
* Kameraaufnahmen
* Mikrofonaufnahmen
* Fotos
* Videos
* SMS
* Kontakte
* Bluetooth-Gerätedaten
* Persönliche Texte, die vom Nutzer erstellt wurden
* Benutzerkonten

Erkläre jedoch ausdrücklich, dass Drittanbieter-SDKs und Dienstanbieter bestimmte technische, Werbe-, Geräte-, Netzwerk- oder transaktionsbezogene Informationen gemäß ihren eigenen Datenschutzrichtlinien und den geltenden gesetzlichen Bestimmungen verarbeiten können.

---

# 5. GOOGLE ADMOB

Die Anwendung verwendet das Google Mobile Ads SDK / Google AdMob.

AdMob wird für folgende Werbeformate verwendet:

* Banner-Werbung
* Interstitial-Werbung
* Belohnte Werbung / Rewarded Ads

Erkläre, dass das Google Mobile Ads SDK unter anderem Informationen wie folgende verarbeiten kann:

* IP-Adresse
* Advertising ID / Werbe-ID
* Geräte- und technische Informationen
* Netzwerkdaten
* Interaktionen mit Werbung
* Informationen zur Werbeleistung
* Technische Informationen zur Betrugsprävention, Missbrauchsvermeidung, Sicherheit und Bereitstellung des Dienstes

Erfinde keine konkreten Speicherfristen, Serverstandorte oder internen Verarbeitungsprozesse von Google, die der Entwickler nicht kennt oder kontrolliert.

Schreibe nicht, dass Google eine bestimmte Datenkategorie für einen bestimmten Zeitraum speichert, sofern dies nicht offiziell dokumentiert und aktuell bestätigt ist.

Verweise stattdessen auf die Datenschutzbestimmungen und die offiziellen Dokumentationen von Google.

Google Datenschutzrichtlinie:

https://policies.google.com/privacy

---

# 6. DSGVO / EWR / VEREINIGTES KÖNIGREICH / SCHWEIZ – EINWILLIGUNG

Berücksichtige die geltenden Datenschutz- und Einwilligungsanforderungen für Nutzer im:

* Europäischen Wirtschaftsraum (EWR)
* Vereinigten Königreich
* Schweiz

Falls Google UMP / eine von Google zertifizierte Consent Management Platform tatsächlich implementiert ist, beschreibe deren Funktion korrekt.

Wenn die technische Integration nicht bestätigt wurde, darf nicht behauptet werden, dass sie bereits implementiert ist.

Eine nicht verifizierte technische Funktion darf niemals als vorhanden dargestellt werden.

Erkläre gegebenenfalls, dass Nutzern vor bestimmten personalisierten Werbe- oder Datenverarbeitungsvorgängen entsprechende Datenschutz- und Werbeeinwilligungsoptionen angezeigt werden können.

Falls in der Anwendung eine Funktion für „Privacy Options“ / „Datenschutzeinstellungen“ implementiert ist, erkläre, dass Nutzer ihre entsprechenden Datenschutz- oder Werbeeinstellungen später überprüfen oder ändern können.

Behaupte nicht, dass Google UMP integriert ist, wenn dies nicht tatsächlich implementiert und überprüft wurde.

---

# 7. GOOGLE PLAY BILLING

Die Anwendung verwendet Google Play Billing.

Premium-Produkte:

* Wöchentliches Premium
* Monatliches Premium
* Lebenslanges Premium

Erkläre, dass:

* Zahlungen über die Zahlungsinfrastruktur von Google Play abgewickelt werden.
* Der Entwickler über die Anwendung keinen vollständigen Zugriff auf die Kredit- oder Debitkartendaten des Nutzers erhält.
* Google Play Billing zur Verwaltung und Überprüfung von Käufen und Premium-Berechtigungen verwendet wird.
* Technische Kaufinformationen zur Überprüfung des Kaufs und zur Verwaltung der Premium-Berechtigung an die Anwendung übermittelt werden können.
* Purchase Tokens im Rahmen des Google Play Billing-Systems verarbeitet werden können.

Schreibe NICHT:

„Die Zahlungsinformationen sind vollständig sicher.“

Verwende keine absoluten Sicherheitsgarantien.

Stattdessen erkläre, dass die Zahlungsabwicklung über die Infrastruktur von Google Play erfolgt und den entsprechenden Richtlinien von Google unterliegt.

Google Datenschutzrichtlinie:

https://policies.google.com/privacy

---

# 8. LOKALE SPEICHERUNG AUF DEM GERÄT

Der Lernfortschritt und die Einstellungen des Nutzers werden lokal auf dem Gerät gespeichert.

Erkläre, dass diese lokalen Daten:

* nicht an einen vom Entwickler betriebenen Server hochgeladen werden,
* keinem vom Entwickler betriebenen Benutzerkonto zugeordnet werden,
* beispielsweise Lernfortschritt, Favoriten, falsch beantwortete Fragen, Statistiken und Einstellungen enthalten können,
* durch Deinstallation der Anwendung oder durch Löschen der App-Daten über das Android-Betriebssystem gelöscht werden können.

Keine absoluten Aussagen über Betriebssystem-Backups oder herstellerspezifische Sicherungsmechanismen treffen, da diese außerhalb der Kontrolle des Entwicklers liegen können.

---

# 9. DATENSPEICHERDAUER

Lokale Anwendungsdaten können auf dem Gerät gespeichert bleiben, bis:

* der Nutzer die Daten löscht,
* der Nutzer den App-Speicher löscht,
* die Anwendung deinstalliert wird,
* oder eine andere entsprechende Aktion auf dem Gerät die lokalen Daten entfernt.

Der Entwickler betreibt keine zentrale Datenbank, in der der persönliche Quiz- oder Lernfortschritt der Nutzer gespeichert wird.

Für Daten, die von AdMob oder Google Play Billing verarbeitet werden, dürfen keine eigenen oder erfundenen Speicherfristen angegeben werden.

Erkläre, dass Drittanbieter solche Daten gemäß ihren eigenen Datenschutzrichtlinien, gesetzlichen Verpflichtungen und geltenden Aufbewahrungsvorschriften verarbeiten oder speichern können.

---

# 10. DATENTEILUNG

Unterscheide deutlich zwischen:

### Vom Entwickler verarbeitete Daten

Der Entwickler betreibt keinen Backend-Server für Benutzerkonten oder Quizfortschritte.

Lokale Quizfortschritte, Favoriten, falsch beantwortete Fragen, Statistiken und Anwendungseinstellungen werden nicht an einen vom Entwickler betriebenen Server übertragen.

### Google AdMob

Google AdMob kann technische, Werbe-, Geräte- und Netzwerkdaten verarbeiten, soweit dies für die Bereitstellung von Werbung, die Messung von Werbeleistung, Sicherheit sowie Betrugs- und Missbrauchsprävention erforderlich ist.

### Google Play Billing

Google Play-Dienste werden für die Abwicklung und Verwaltung von In-App-Käufen und Premium-Berechtigungen verwendet.

Es darf nicht der Eindruck entstehen, dass der Entwickler personenbezogene Daten von Nutzern verkauft.

Es darf nicht behauptet werden, dass der Entwickler den lokalen Quizfortschritt an Werbetreibende übermittelt.

---

# 11. INTERNATIONALE DATENÜBERMITTLUNGEN

Erkläre, dass Google globale Dienste und technische Infrastrukturen betreibt.

Daher können bestimmte von Google verarbeitete Informationen, soweit dies zur Bereitstellung der jeweiligen Dienste erforderlich ist, außerhalb des Landes des Nutzers verarbeitet oder übertragen werden.

Behaupte keinen bestimmten Google-Serverstandort oder ein bestimmtes Rechenzentrum, sofern dies nicht offiziell verifiziert wurde.

Erkläre, dass entsprechende internationale Datenübermittlungen den Datenschutzrichtlinien der jeweiligen Anbieter, den geltenden rechtlichen Mechanismen und den anwendbaren Datenschutzanforderungen unterliegen.

---

# 12. TÜRKISCHES DATENSCHUTZRECHT – KVKK

Berücksichtige für Nutzer in der Türkei die relevanten Grundsätze und Rechte nach dem türkischen Datenschutzrecht, insbesondere dem KVKK, soweit dieser anwendbar ist.

Erkläre, dass der Entwickler keinen zentralen Backend-Dienst mit Benutzerkonten oder persönlichen Quizprofilen betreibt.

Unterscheide dies jedoch klar von den eigenständigen Verarbeitungsvorgängen von Drittanbietern wie Google AdMob und Google Play.

Beschreibe, soweit gesetzlich anwendbar, Nutzerrechte wie:

* Auskunft über die Verarbeitung
* Berichtigung
* Löschung, soweit gesetzlich möglich
* Widerspruch, soweit gesetzlich möglich
* Einschränkung der Verarbeitung, soweit anwendbar
* Weitere gesetzlich vorgesehene Rechte

Treffe keine endgültigen juristischen Feststellungen, die nicht entsprechend rechtlich geprüft wurden.

---

# 13. DSGVO

Behandle die relevanten Grundsätze und Rechte der DSGVO, soweit anwendbar, insbesondere:

* Verarbeitung personenbezogener Daten
* Rechtsgrundlage
* Einwilligung
* Widerruf einer Einwilligung
* Recht auf Auskunft
* Recht auf Berichtigung
* Recht auf Löschung
* Recht auf Einschränkung der Verarbeitung
* Widerspruchsrecht
* Recht auf Datenübertragbarkeit, soweit anwendbar
* Internationale Datenübermittlungen
* Drittanbieter
* Werbung und Einwilligungsverwaltung

Erkläre deutlich, dass der Entwickler keinen zentralen Backend-Server betreibt, auf dem persönliche Quizprofile oder Lernfortschritte gespeichert werden.

Unterscheide klar zwischen den Datenpraktiken des Entwicklers und den eigenständigen Datenverarbeitungsvorgängen von Google-Diensten.

---

# 14. DATENSCHUTZ VON KINDERN

Erkläre, dass die Anwendung nicht speziell für Kinder entwickelt oder an Kinder gerichtet ist.

Der Hauptzweck der Anwendung besteht in der Vorbereitung auf den deutschen Einbürgerungstest.

Die Anwendung erstellt keine speziellen Kinderprofile und fordert über ein vom Entwickler betriebenes Benutzerkonto keine sensiblen personenbezogenen Daten von Kindern an.

Lege kein bestimmtes Mindestalter fest, sofern dieses nicht tatsächlich erforderlich und verifiziert ist.

Behaupte nicht, dass die Anwendung ausschließlich für Erwachsene bestimmt ist, wenn dies nicht tatsächlich der Produktkonfiguration und Vermarktung entspricht.

---

# 15. DATENSICHERHEIT

Beschreibe angemessene technische und organisatorische Maßnahmen, soweit diese tatsächlich eingesetzt werden, darunter beispielsweise:

* Kein vom Entwickler betriebener Backend-Server
* Lokale Speicherung des Quizfortschritts
* Sichere Netzwerkkommunikation für entsprechende Drittanbieterdienste
* Keine unverschlüsselte HTTP-Kommunikation, sofern dies tatsächlich zutrifft
* Einsatz von R8 / ProGuard, sofern tatsächlich aktiviert
* Keine unnötigen sensiblen Android-Berechtigungen

Schreibe NICHT:

* „Die Anwendung ist zu 100 % sicher.“
* „Daten können niemals kompromittiert werden.“
* „Datenschutzverletzungen sind unmöglich.“

Erkläre stattdessen, dass angemessene Schutzmaßnahmen für Informationen innerhalb des Einflussbereichs des Entwicklers eingesetzt werden.

---

# 16. ANDROID-BERECHTIGUNGEN

Beschreibe nur die Berechtigungen, die tatsächlich von der Anwendung verwendet werden, beispielsweise:

* INTERNET
* ACCESS_NETWORK_STATE
* Google Play Billing / Abrechnung
* Mechanismen im Zusammenhang mit der Advertising ID über Google Play-Dienste

Erkläre, dass die Anwendung keine sensiblen Berechtigungen wie folgende anfordert oder verwendet:

* Kamera
* Mikrofon
* GPS-Standort
* Kontakte
* SMS
* Bluetooth
* Allgemeiner Datei- oder Medienzugriff

Eine Berechtigung darf nur erwähnt werden, wenn sie tatsächlich im AndroidManifest vorhanden ist oder tatsächlich von der Anwendung verwendet wird.

---

# 17. ANALYTICS / ANALYSE

Erkläre, dass der Entwickler keine separaten Analyseplattformen wie folgende verwendet:

* Google Analytics
* Firebase Analytics
* Mixpanel
* vergleichbare Drittanbieter-Analytics-Dienste

Erkläre außerdem, dass Firebase Crashlytics und Sentry nicht verwendet werden, sofern dies weiterhin technisch korrekt ist.

Behaupte jedoch nicht, dass AdMob keinerlei Messung oder Berichterstattung durchführt.

Unterscheide klar zwischen Werbemessung und Werbeberichterstattung durch AdMob und einer separaten Analyseplattform für das Nutzerverhalten innerhalb der Anwendung.

---

# 18. HINWEIS ZUR FEHLENDEN OFFIZIELLEN STAATLICHEN VERBINDUNG

Dieser Punkt ist besonders wichtig.

Stelle deutlich klar, dass **Einbürgerung Plus eine unabhängige Bildungsanwendung ist und nicht von folgenden Stellen entwickelt, betrieben, gesponsert, unterstützt, genehmigt oder offiziell bestätigt wird:**

* BAMF
* Bundesregierung Deutschland
* Deutsche Bundes- oder Landesbehörden
* Andere deutsche staatliche Einrichtungen

Verwende einen deutlich sichtbaren Hinweis wie:

**„Einbürgerung Plus ist eine unabhängige Bildungsanwendung und keine offizielle Anwendung des BAMF oder einer deutschen staatlichen Behörde.“**

Erkläre außerdem:

* Die Anwendung dient ausschließlich Bildungs- und Vorbereitungszwecken.
* Die Anwendung garantiert kein Bestehen der Prüfung.
* Die Anwendung stellt keine Rechts-, Einwanderungs- oder Behördenberatung dar.
* Offizielle Prüfungsanforderungen und aktuelle Informationen sollten bei den zuständigen offiziellen Stellen überprüft werden.

---

# 19. INHALTE UND URHEBERRECHT

Behaupte NICHT, dass alle Fragen des Einbürgerungstests automatisch gemeinfrei sind.

Stattdessen erkläre:

* Die Anwendung ist ein unabhängiges Bildungsprodukt.
* Quellen und Nutzungsrechte der verwendeten Inhalte werden vom Entwickler entsprechend bewertet.
* Die Anwendung behauptet keine offizielle Beziehung zum BAMF oder zu deutschen staatlichen Behörden.
* Die Verwendung von Namen, Marken, Logos oder offiziellen Materialien bedeutet keine Unterstützung, Partnerschaft oder Genehmigung, sofern dies nicht ausdrücklich angegeben wird.

Keine unbelegten urheberrechtlichen Behauptungen aufstellen.

---

# 20. KONTAKTINFORMATIONEN

Entwickler:

**Muhammed Ceylan**

Support- und Datenschutz-E-Mail:

**[noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)**

Verwende diese E-Mail-Adresse als Kontaktmöglichkeit für:

* Datenschutzfragen
* Fragen zur Datenverarbeitung
* Datenschutzanfragen
* Fragen zur Datenschutzerklärung
* Allgemeinen Support

Erfinde keine Firma, Geschäftsadresse, Telefonnummer, Website oder andere Kontaktdaten, die nicht angegeben wurden.

---

# 21. ÄNDERUNGEN DER DATENSCHUTZERKLÄRUNG

Erkläre, dass die Datenschutzerklärung aktualisiert werden kann, wenn:

* neue Funktionen hinzugefügt werden,
* neue Drittanbieter-SDKs integriert werden,
* sich Datenverarbeitungsprozesse ändern,
* sich gesetzliche oder regulatorische Anforderungen ändern,
* sich Werbe- oder Zahlungsdienste ändern.

Das Feld „Letzte Aktualisierung“ muss bei wesentlichen Änderungen entsprechend aktualisiert werden.

---

# 22. ERFORDERLICHE STRUKTUR

Erstelle die endgültige Datenschutzerklärung mit einer klaren Struktur wie:

1. Datenschutzerklärung
2. Letzte Aktualisierung
3. Entwickler / Verantwortlicher
4. Über die Anwendung
5. Erhobene und verarbeitete Informationen
6. Nicht direkt von uns erhobene Informationen
7. Lokale Speicherung auf dem Gerät
8. Google AdMob
9. Google Play Billing
10. Drittanbieterdienste
11. Werbung und Werbeeinstellungen
12. DSGVO / EWR / Vereinigtes Königreich / Schweiz
13. Türkisches Datenschutzrecht / KVKK
14. Datenspeicherung und Aufbewahrung
15. Datenlöschung
16. Datenweitergabe
17. Internationale Datenübermittlungen
18. Android-Berechtigungen
19. Datensicherheit
20. Datenschutz von Kindern
21. Hinweis zur fehlenden offiziellen staatlichen Verbindung
22. Inhalte und Urheberrecht
23. Änderungen dieser Datenschutzerklärung
24. Kontakt
25. Datenschutzrichtlinien von Drittanbietern

---

# 23. ANFORDERUNGEN AN DEN SCHREIBSTIL

Die endgültige Datenschutzerklärung muss:

* in professionellem Deutsch verfasst sein,
* für normale Nutzer verständlich sein,
* umfassend sein,
* für die Veröffentlichung auf einer öffentlichen Datenschutzerklärungs-Webseite geeignet sein,
* für die Verlinkung im Google Play Store geeignet sein,
* rechtlich vorsichtig formuliert sein,
* unnötige Wiederholungen vermeiden,
* die Datenverarbeitung durch den Entwickler klar von der Datenverarbeitung durch Drittanbieter unterscheiden,
* Google AdMob korrekt beschreiben,
* Google Play Billing korrekt beschreiben,
* die lokale Room-/SQLite-Speicherung korrekt beschreiben,
* klarstellen, dass kein vom Entwickler betriebener Backend-Server existiert,
* klarstellen, dass kein Benutzerkontosystem existiert,
* keine unbelegten rechtlichen Schlussfolgerungen enthalten,
* keine absoluten Sicherheitsgarantien enthalten,
* keine unbelegten Angaben über die exakten Speicherfristen von Google enthalten,
* keine unbelegten Angaben über konkrete Google-Serverstandorte enthalten,
* nicht behaupten, dass Inhalte gemeinfrei sind, sofern dies nicht rechtlich geprüft wurde,
* keine unnötigen technischen Entwicklungsdetails wie Kotlin-Version, Compose-Version, Compile SDK oder Target SDK enthalten,
* die Kontakt-E-Mail-Adresse enthalten,
* deutlich darauf hinweisen, dass die Anwendung keine offizielle BAMF- oder deutsche Regierungsanwendung ist.

---

# 24. WICHTIGE TECHNISCHE PRÜFREGEL

Überprüfe vor Erstellung der endgültigen Datenschutzerklärung alle oben genannten technischen Angaben auf mögliche Widersprüche oder Unsicherheiten.

Achte insbesondere auf:

* Google UMP / CMP-Integration
* DSGVO-Consent
* Advertising ID
* Purchase Token
* Google Play Billing
* Offline-Funktion des Premium-Modells
* Datenlöschung
* personalisierte Werbung
* Einstellungen für kindgerichtete Werbung
* Android-Berechtigungen

Behaupte niemals, dass eine nicht verifizierte Funktion bereits implementiert ist.

Wenn eine Funktion nicht bestätigt werden kann, darf sie in der endgültigen Datenschutzerklärung nicht als vorhanden dargestellt werden.

Falls während der Erstellung eine technische Prüfung erforderlich ist, kann vorübergehend ein Hinweis wie:

**[Vom Entwickler zu überprüfen]**

verwendet werden.

Die endgültige, für Nutzer bestimmte Datenschutzerklärung darf jedoch nur Informationen enthalten, die tatsächlich dem Verhalten der Anwendung entsprechen.

---

# 25. ENDGÜLTIGE AUSGABE

Erstelle auf Grundlage aller oben genannten Informationen eine:

**vollständige, professionelle, veröffentlichungsfertige Datenschutzerklärung für Einbürgerung Plus.**

Die endgültige Datenschutzerklärung muss für die Veröffentlichung auf einer öffentlichen Privacy-Policy-Webseite und zur Verlinkung im Google Play Console geeignet sein.

Am Ende müssen folgende Angaben stehen:

**Entwickler:** Muhammed Ceylan
**Anwendung:** Einbürgerung Plus
**E-Mail:** [noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)

Der Hinweis zur fehlenden offiziellen staatlichen Verbindung muss besonders deutlich formuliert werden:

**„Einbürgerung Plus ist eine unabhängige Bildungsanwendung und wird weder vom BAMF noch von einer deutschen staatlichen Behörde entwickelt, betrieben, gesponsert, unterstützt, genehmigt oder offiziell bestätigt.“**

Gib keine internen technischen Audit-Notizen in der endgültigen Datenschutzerklärung aus.

Gib keine Erklärung darüber ab, wie die Datenschutzerklärung erstellt wurde.

**Gib ausschließlich die fertige deutsche Datenschutzerklärung aus.**




# EINBÜRGERUNG PLUS – PROFESSIONAL PRIVACY POLICY GENERATION PROMPT

Using the complete technical application analysis below, create a professional, comprehensive, legally cautious, and Google Play-ready **Privacy Policy** for my mobile application.

## 1. CORE INSTRUCTIONS

I am the developer of an Android mobile application called **Einbürgerung Plus**.

The application is an independent educational application designed to help users prepare for the German Citizenship Test (**Einbürgerungstest**) through practice questions, quizzes, mock exams, progress tracking, and related learning features.

Do not provide me with a generic or superficial privacy policy.

The Privacy Policy must appropriately address:

* Google Play Store requirements,
* consistency with the Google Play Data Safety disclosure,
* Google AdMob,
* Google Play Billing,
* GDPR,
* EEA privacy and consent requirements,
* United Kingdom and Switzerland requirements where applicable,
* Turkish KVKK principles where applicable,
* local device storage,
* third-party service providers,
* data deletion,
* data retention,
* international data transfers,
* advertising,
* children and age-related considerations,
* disclaimer that the application is not an official government application,
* content and copyright considerations,
* user privacy rights,
* contact information.

Do not make unsupported legal or technical claims.

In particular, do NOT use exaggerated or absolute statements such as:

* "No data is ever processed."
* "Google does not collect any data."
* "The application is completely anonymous."
* "The application is completely secure."
* "The content is public domain."
* "No data can ever be leaked."

Do not confuse data processed by third-party service providers with data directly collected or stored by the developer.

---

# 2. APPLICATION INFORMATION

Application name:

**Einbürgerung Plus**

Package name:

**com.einbuergerungplus.app**

Purpose:

**Educational preparation for the German Citizenship Test (Einbürgerungstest), including practice questions, mock exams, and personal learning progress.**

Platform:

Android

Technology:

* Kotlin
* Jetpack Compose
* Room Database / SQLite
* DataStore or SharedPreferences

Minimum Android SDK:

24

The application is free to download and use, but includes optional Premium purchases.

Premium products:

* Weekly Premium subscription
* Monthly Premium subscription
* Lifetime Premium / one-time purchase

Payment system:

**Google Play Billing**

Advertising platform:

**Google AdMob**

Advertising formats:

* Banner
* Interstitial
* Rewarded

There is no user account system.

There is no login or registration system.

There is no developer-operated backend.

There is no developer-operated API.

Firebase is not used.

Firebase Analytics is not used.

Firebase Crashlytics is not used.

Google Analytics is not used.

Mixpanel or any other separate third-party analytics platform is not used.

---

# 3. APPLICATION DATA ARCHITECTURE

The application primarily operates client-side.

Question and educational content is stored locally on the user's device.

The user's learning progress is also stored locally.

The Room Database / SQLite database may contain information such as:

* Questions answered
* Correct and incorrect answers
* Incorrect-question history
* Favorite questions
* Daily learning goals
* Daily progress / streak information
* Completed tests
* Statistics
* Selected language
* Selected German federal state
* Local Premium status information

This information is not transmitted to a developer-operated server.

Because there is no user account system, these local records are not associated by the developer with a user profile or centralized account.

---

# 4. USER DATA NOT DIRECTLY COLLECTED BY THE APPLICATION

The application itself does not collect or maintain the following categories through a developer-operated backend:

* Full name
* First name
* Last name
* Email address
* Telephone number
* Username
* Password
* Profile photograph
* GPS location
* Camera images
* Microphone recordings
* Photos
* Videos
* SMS messages
* Contacts
* Bluetooth device data
* Personal text content created by users
* User accounts

However, clearly explain that third-party SDKs and service providers may process certain technical, advertising, device, network, or transaction-related information in accordance with their own privacy policies and applicable laws.

---

# 5. GOOGLE ADMOB

The application uses the Google Mobile Ads SDK / Google AdMob.

AdMob is used to display:

* Banner advertisements
* Interstitial advertisements
* Rewarded advertisements

Explain that Google Mobile Ads SDK may process information such as:

* IP address
* Advertising ID
* Device and technical information
* Network information
* Advertising interactions
* Advertising performance information
* Technical information used for fraud prevention, abuse prevention, security, and service operation

Do not invent exact retention periods, server locations, or internal Google processing practices that are not known or controlled by the developer.

Do not state that Google definitely stores a specific category of information for a specific period unless that information is officially documented and current.

Instead, explain that such processing is governed by Google's own privacy policies and applicable service documentation.

Google Privacy Policy:

https://policies.google.com/privacy

---

# 6. GDPR / EEA / UK / SWITZERLAND CONSENT

Take into account applicable privacy and advertising consent requirements for users in:

* European Economic Area (EEA)
* United Kingdom
* Switzerland

If Google UMP / a Google-certified CMP is actually implemented, describe the consent mechanism accurately.

If the integration has not been technically verified, do NOT falsely state that it is implemented.

Do not present an unverified technical feature as existing.

Where applicable, explain that users may be presented with privacy and advertising consent choices before certain personalized advertising or related processing occurs.

If a Privacy Options mechanism is implemented, explain that users may later review or change their applicable privacy or advertising preferences.

Do not state that UMP is implemented unless it has actually been implemented and verified in the application.

---

# 7. GOOGLE PLAY BILLING

The application uses Google Play Billing.

Products include:

* Weekly Premium
* Monthly Premium
* Lifetime Premium

Explain that:

* Payments are processed through Google Play's payment infrastructure.
* The developer does not receive the user's complete credit/debit card details through the application.
* Google Play Billing is used to manage and verify purchases and Premium entitlement.
* Technical purchase information may be provided to the application for purchase verification and entitlement management.
* Purchase tokens may be processed as part of the Google Play Billing system.

Do NOT say:

"Payment information is completely secure."

Do NOT make absolute security guarantees.

Instead, state that payment processing is handled through Google Play's infrastructure and is subject to Google's applicable policies.

Google Privacy Policy:

https://policies.google.com/privacy

---

# 8. LOCAL DEVICE STORAGE

The user's quiz progress and application preferences are stored locally on the device.

Explain that these local records:

* Are not uploaded to a developer-operated server.
* Are not associated with a developer-operated user account.
* May include quiz progress, favorites, incorrect answers, settings, and statistics.
* May be deleted when the application is uninstalled or application data is cleared through the Android operating system.

Do not make absolute claims regarding operating-system backups or manufacturer-specific backup behavior because these may be outside the developer's control.

---

# 9. DATA RETENTION

Local application data may remain on the user's device until:

* The user deletes the data,
* The user clears the application's storage,
* The application is uninstalled,
* or another applicable device-level action removes the local data.

The developer does not maintain a centralized database containing the user's quiz progress.

For AdMob and Google Play Billing information, do not invent retention periods.

State that third-party service providers may retain or process relevant information according to their own policies, legal obligations, and applicable retention requirements.

---

# 10. DATA SHARING

Clearly distinguish between:

### Data handled by the developer

The developer does not operate a backend server for user accounts or quiz progress.

Local quiz progress, favorites, incorrect answers, statistics, and application settings are not uploaded to a developer-operated server.

### Google AdMob

Google AdMob may process technical, advertising, device, and network information as necessary to provide advertising services, measure advertising performance, maintain security, and prevent fraud or abuse.

### Google Play Billing

Google Play services are used to process and manage application purchases and Premium entitlements.

Do not imply that the developer sells user data.

Do not state that the developer shares local quiz progress with advertisers.

---

# 11. INTERNATIONAL DATA TRANSFERS

Explain that Google operates global services and infrastructure.

As a result, certain information processed by Google services may be processed or transferred outside the user's country of residence where necessary to provide the relevant services.

Do not claim a specific Google data center or country unless officially verified.

Explain that applicable international transfers are subject to the relevant provider's privacy policies, contractual safeguards, legal mechanisms, and applicable data protection requirements.

---

# 12. TURKISH KVKK

For users in Türkiye, address relevant principles and rights under applicable Turkish data protection legislation, including KVKK where applicable.

Explain that the developer does not operate a centralized backend containing user accounts or quiz profiles.

However, clearly distinguish this from the independent processing activities of third-party service providers such as Google AdMob and Google Play.

Where applicable, describe user rights such as:

* Requesting information about processing
* Requesting correction
* Requesting deletion where legally applicable
* Objecting to processing where legally applicable
* Requesting restriction where applicable
* Exercising other rights provided under applicable legislation

Do not make definitive legal conclusions without appropriate legal verification.

---

# 13. GDPR

Address relevant GDPR principles and rights, including where applicable:

* Personal data processing
* Legal basis
* Consent
* Withdrawal of consent
* Right of access
* Right to rectification
* Right to erasure
* Right to restriction of processing
* Right to object
* Data portability where applicable
* International data transfers
* Third-party service providers
* Advertising and consent

Clearly explain that the developer does not operate a centralized backend storing the user's quiz profile or progress.

Clearly distinguish the developer's data practices from the independent processing carried out by Google services.

---

# 14. CHILDREN

State that the application is not specifically designed for or directed toward children.

Its primary purpose is preparation for the German Citizenship Test.

The application does not intentionally create child profiles or request sensitive personal information from children through a developer-operated account system.

Do not invent a specific minimum age unless such an age is actually required and verified.

Ensure the final policy does not falsely claim that the application is exclusively for adults unless that is actually how the application is configured and marketed.

---

# 15. SECURITY

Describe reasonable technical and organizational security practices, including where applicable:

* No developer-operated backend
* Local storage of quiz progress
* Encrypted or secure network communication for applicable third-party services
* No cleartext HTTP traffic where applicable
* Use of R8 / ProGuard where applicable
* Avoidance of unnecessary sensitive Android permissions

Do NOT state:

* "The application is 100% secure."
* "Data can never be compromised."
* "Data breaches are impossible."

Instead, explain that reasonable measures are used to protect information within the developer's control.

---

# 16. ANDROID PERMISSIONS

Describe the permissions actually used by the application, including where applicable:

* INTERNET
* ACCESS_NETWORK_STATE
* Billing permission / Google Play Billing
* Advertising ID-related mechanisms used by Google Play services

State that the application does not request or use sensitive permissions such as:

* Camera
* Microphone
* GPS location
* Contacts
* SMS
* Bluetooth
* General file/media access

Only mention a permission if it is actually present in the AndroidManifest or otherwise genuinely used by the application.

---

# 17. ANALYTICS

State that the developer does not use separate analytics services such as:

* Google Analytics
* Firebase Analytics
* Mixpanel
* Similar third-party analytics platforms

Also state that Firebase Crashlytics and Sentry are not used if this remains technically accurate.

However, do not claim that AdMob performs no measurement.

Clearly distinguish advertising measurement and reporting performed by AdMob from a separate application analytics platform.

---

# 18. OFFICIAL GOVERNMENT DISCLAIMER

This is very important.

Clearly state that **Einbürgerung Plus is an independent educational application and is not developed, operated, sponsored, endorsed, or officially approved by:**

* BAMF
* The German Federal Government
* Any German federal or state government authority
* Any other official German government institution

Use a prominent disclaimer such as:

**"Einbürgerung Plus is an independent educational application and is not an official application of BAMF or any German government authority."**

Also state that:

* The application is intended for educational and preparation purposes.
* It does not guarantee a passing result.
* It does not constitute legal or immigration advice.
* Official examination requirements should be verified with the relevant official authorities.

---

# 19. CONTENT AND COPYRIGHT

Do NOT make the legal claim that all Einbürgerungstest questions are automatically "public domain."

Instead, explain that:

* The application is an independent educational product.
* Content sources and applicable rights are evaluated by the developer.
* The application does not imply any official relationship with BAMF or German government institutions.
* Government names, trademarks, logos, or official materials do not imply sponsorship, endorsement, or partnership unless explicitly stated.

Do not make unsupported copyright claims.

---

# 20. CONTACT INFORMATION

Developer:

**Muhammed Ceylan**

Support / Privacy Email:

**[noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)**

Use this email as the contact channel for:

* Privacy questions
* Data protection questions
* Privacy requests
* Policy questions
* General support

Do not invent a company name, physical address, website, phone number, or other contact details that were not provided.

---

# 21. POLICY CHANGES

Explain that the Privacy Policy may be updated when:

* Application features change
* New third-party SDKs are added
* Data processing practices change
* Legal or regulatory requirements change
* Advertising or payment services change

The "Last Updated" date must be updated whenever the policy is materially revised.

---

# 22. REQUIRED STRUCTURE

Create the final Privacy Policy using a clear structure such as:

1. Privacy Policy
2. Last Updated
3. Developer / Data Controller Information
4. About the Application
5. Information We Collect or Process
6. Information We Do Not Directly Collect
7. Local Device Storage
8. Google AdMob
9. Google Play Billing
10. Third-Party Services
11. Advertising and Advertising Preferences
12. GDPR / EEA / United Kingdom / Switzerland
13. Turkish KVKK
14. Data Retention
15. Data Deletion
16. Data Sharing
17. International Data Transfers
18. Android Permissions
19. Data Security
20. Children's Privacy
21. Official Government Disclaimer
22. Content and Copyright Disclaimer
23. Changes to This Privacy Policy
24. Contact Information
25. Third-Party Privacy Policies

---

# 23. WRITING REQUIREMENTS

The final Privacy Policy must:

* Be written in professional English.
* Be clear and understandable to ordinary users.
* Be comprehensive.
* Be suitable for publication on a Google Play Store privacy-policy webpage.
* Be legally cautious.
* Avoid unnecessary repetition.
* Clearly distinguish developer-controlled data from third-party processing.
* Accurately describe AdMob and Google Play Billing.
* Accurately describe local Room/SQLite storage.
* Clearly explain that there is no developer-operated backend.
* Clearly explain that there is no user account system.
* Avoid unsupported legal conclusions.
* Avoid absolute security guarantees.
* Avoid unsupported claims about Google's exact data retention periods.
* Avoid unsupported claims about Google's exact server locations.
* Avoid stating that content is public domain unless this has been legally verified.
* Avoid including unnecessary development details such as Kotlin version, Compose version, compile SDK, target SDK, or internal implementation details.
* Include the developer's contact email.
* Clearly state that the application is not an official BAMF or German government application.

---

# 24. IMPORTANT VERIFICATION RULE

Before generating the final Privacy Policy, identify any technical information above that may be uncertain or contradictory.

Pay particular attention to:

* Google UMP / CMP integration
* GDPR consent implementation
* Advertising ID behavior
* Purchase Token handling
* Google Play Billing
* Premium offline behavior
* Data deletion
* Personalized advertising
* Child-directed advertising configuration
* Android permissions

Do not falsely state that an unverified feature exists.

If a feature cannot be confirmed, do not present it as implemented.

If necessary, use a clearly marked placeholder such as:

**[Developer verification required]**

during the drafting stage.

However, the final user-facing Privacy Policy should contain only information that accurately reflects the actual application.

---

# 25. FINAL OUTPUT

Based on all of the information above, produce a **complete, professional, publication-ready Privacy Policy for Einbürgerung Plus**.

The final document must be suitable for placing on a public Privacy Policy webpage and linking from Google Play Console.

At the end, include:

**Developer:** Muhammed Ceylan
**Application:** Einbürgerung Plus
**Email:** [noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)

Make the official-government disclaimer particularly clear:

**"Einbürgerung Plus is an independent educational application and is not developed, operated, sponsored, endorsed, or officially approved by BAMF or any German government authority."**

Do not include internal technical audit notes in the final Privacy Policy.

Do not include explanations about how you generated the policy.

Return only the finished English Privacy Policy.




# EINBÜRGERUNG PLUS – YAYINA HAZIR GİZLİLİK POLİTİKASI OLUŞTURMA MASTER PROMPT

Aşağıdaki teknik bilgileri kullanarak **Einbürgerung Plus** Android uygulaması için profesyonel, kapsamlı, Google Play Store'a uygun ve kullanıcıya doğrudan sunulabilecek bir **Gizlilik Politikası (Privacy Policy / Datenschutzerklärung)** oluştur.

Bu metin yalnızca genel bir şablon olmayacak. Aşağıdaki uygulamanın gerçek teknik mimarisine göre hazırlanacaktır.

ÖNEMLİ:

Teknik olarak mevcut olmayan hiçbir özelliği varmış gibi gösterme.

Özellikle UMP/CMP entegrasyonunun şu anda mevcut olmadığını dikkate al.

Hukuken veya teknik olarak doğrulanamayan kesin ifadeler kullanma.

"Tamamen güvenli", "hiçbir veri işlenmez", "Google hiçbir veri toplamaz", "veriler kesinlikle hiçbir şekilde aktarılmaz", "resmi sorular kamu malıdır" gibi aşırı kesin ifadeler kullanma.

---

# 1. UYGULAMA BİLGİLERİ

**Uygulama Adı:** Einbürgerung Plus

**Package Name:** com.einbuergerungplus.app

**Platform:** Android

**Programlama Dili:** Kotlin

**UI Framework:** Jetpack Compose

**Database:** Room Database / SQLite

**Backend:** YOK

**Özel API:** YOK

**Firebase:** YOK

**Google Analytics:** YOK

**Firebase Analytics:** YOK

**Firebase Crashlytics:** YOK

**Mixpanel:** YOK

**Sentry:** YOK

**Kullanıcı hesabı:** YOK

**Login/Register:** YOK

**Amaç:**

Almanya Vatandaşlık Testi (Einbürgerungstest) sınavına hazırlık, soru çözümü, deneme sınavları, yanlış soruların takibi, favoriler, günlük hedefler, istatistikler ve eyalet bazlı çalışma özellikleri sunmak.

Uygulama bağımsız bir eğitim uygulamasıdır.

---

# 2. PREMIUM VE PARA KAZANMA MODELİ

Uygulama ücretsiz olarak kullanılabilir.

Uygulama içerisinde Premium satın alma seçenekleri vardır.

Premium ürünleri:

* Haftalık abonelik
* Aylık abonelik
* Ömür Boyu Premium / tek seferlik satın alma

Ödeme altyapısı:

**Google Play Billing**

Ödeme işlemleri uygulama geliştiricisi tarafından doğrudan gerçekleştirilmez.

Gizlilik politikasında şu ayrımı açıkça yap:

* Kullanıcının banka/kredi kartı bilgileri geliştirici tarafından toplanmaz.
* Ödeme işlemleri Google Play ödeme altyapısı üzerinden gerçekleştirilir.
* Uygulama satın alma durumunu ve Premium erişimini yönetmek/doğrulamak için Google Play Billing mekanizmasını kullanabilir.
* Purchase Token gibi teknik satın alma bilgileri uygulamanın Premium durumunu doğrulamak amacıyla kullanılabilir.
* Geliştirici, kullanıcının tam ödeme kartı bilgilerine erişmez.

Ancak "Google tarafından tamamen güvenlidir" veya benzeri mutlak güvenlik garantileri verme.

Google'ın kendi gizlilik politikasına bağlantı ver:

https://policies.google.com/privacy

---

# 3. REKLAM SİSTEMİ

Uygulamada:

**Google AdMob / Google Mobile Ads SDK**

kullanılmaktadır.

Reklam türleri:

* Banner
* Interstitial
* Rewarded

Reklam sistemi, ücretsiz kullanıcılar için kullanılmaktadır.

Premium satın alan kullanıcılar için reklamların uygulamadaki gerçek davranışına uygun şekilde açıklama yap.

AdMob'un kendi hizmetleri kapsamında aşağıdaki türden teknik veya reklamla ilişkili bilgileri işleyebileceğini belirt:

* IP adresi
* Advertising ID / Reklam Kimliği
* Cihaz bilgileri
* Teknik bilgiler
* Ağ bilgileri
* Reklam gösterimleri
* Reklam etkileşimleri
* Reklam performans bilgileri
* Kötüye kullanım / sahtekarlık önleme için gerekli bilgiler

Bu verilerin tamamının geliştirici tarafından toplandığını söyleme.

Açıkça şu ayrımı yap:

**Geliştirici tarafından işletilen bir sunucuya kullanıcı verisi gönderilmemektedir; ancak Google AdMob gibi üçüncü taraf hizmet sağlayıcıları kendi hizmetlerini sunmak için belirli teknik ve reklam verilerini işleyebilir.**

Google Privacy Policy:

https://policies.google.com/privacy

---

# 4. KRİTİK: UMP / CMP DURUMU

ÇOK ÖNEMLİ:

Uygulamanın mevcut kodunda **Google UMP (User Messaging Platform) SDK entegrasyonu bulunmamaktadır.**

Bu nedenle nihai gizlilik politikasında:

* "Google UMP kullanılmaktadır."
* "Kullanıcıya GDPR consent formu gösterilmektedir."
* "Kullanıcı reklam tercihlerini uygulama içindeki UMP ekranından değiştirebilir."
* "EEA kullanıcılarından UMP üzerinden onay alınmaktadır."

gibi ifadeler KESİNLİKLE yazma.

Bunların hiçbiri şu anda uygulamada mevcutmuş gibi gösterilmeyecek.

Bunun yerine reklam gizliliği bölümünü hukuken temkinli şekilde oluştur.

Kullanıcının cihaz ve Google hesabı / Android sistem ayarları üzerinden reklam kişiselleştirme tercihlerini yönetebileceğine dair genel bilgi verilebilir.

Ancak uygulamanın içinde mevcut olmayan bir "Gizlilik Tercihleri" veya "UMP ayarları" menüsü varmış gibi yazma.

Ayrıca politika içerisinde:

**"Reklam ve consent tercihleri, kullanılan cihaz ve Google hizmetlerinin ilgili ayarları üzerinden yönetilebilir."**

gibi temkinli bir açıklama kullanılabilir.

UMP entegrasyonunun mevcut olmadığı bilgisini nihai kullanıcıya yönelik gizlilik politikasında "teknik eksiklik" şeklinde anlatma.

Bu konu geliştirici için yayın öncesi teknik kontrol olarak değerlendirilmelidir.

---

# 5. ADVERTISING ID / AD_ID

AndroidManifest.xml içerisinde:

**com.google.android.gms.permission.AD_ID**

izni geliştirici tarafından açık şekilde yazılmamıştır.

Ancak Google Mobile Ads SDK'sının manifest merge mekanizması üzerinden ilgili izin veya reklam kimliği kullanımının uygulamaya eklenebilmesi mümkündür.

Bu nedenle gizlilik politikasında:

"Uygulama kullanıcıdan Advertising ID izni istemektedir."

şeklinde yanlış ifade kullanma.

Bunun yerine:

**"Google Mobile Ads SDK, reklam hizmetlerinin sunulması, ölçülmesi ve kötüye kullanımın önlenmesi gibi amaçlarla cihazın reklam kimliği ve benzeri teknik bilgileri, geçerli platform ve hizmet ayarlarına bağlı olarak işleyebilir."**

şeklinde açıklama yap.

Advertising ID'nin kullanıcıdan kamera, konum veya mikrofon gibi bir runtime permission şeklinde istenmediğini açıkla.

---

# 6. KULLANICI HESABI

Uygulamada kullanıcı hesabı bulunmamaktadır.

Şunlar yoktur:

* Kayıt
* Giriş
* Şifre
* Kullanıcı adı
* Profil
* Firebase Authentication
* Hesap ID'si
* Geliştiriciye ait kullanıcı hesabı veritabanı

Bu nedenle hesap silme özelliği bulunmadığını açıkla.

Ancak kullanıcı hesabının olmamasının, üçüncü taraf hizmetlerin kendi veri işlemlerini ortadan kaldırmadığını belirt.

---

# 7. YEREL ROOM DATABASE

Uygulamanın yerel veritabanı:

**Room Database / SQLite**

Aşağıdaki bilgiler cihaz üzerinde tutulabilir:

* Çözülen sorular
* Doğru/yanlış sonuçları
* Yanlış yapılan sorular
* Favoriler
* Test geçmişi
* Günlük hedef
* Streak / günlük seri
* İstatistikler
* Seçilen dil
* Seçilen Almanya eyaleti
* Yerel Premium durumu
* Uygulama ayarları

Bu veriler:

* geliştiricinin sunucusuna gönderilmez,
* merkezi kullanıcı profiline bağlanmaz,
* geliştirici tarafından uzaktan görüntülenmez.

"Anonimleştirilmiştir" ifadesini kullanma.

Bunun yerine:

**"Kullanıcı hesabıyla ilişkilendirilmeden cihazın yerel depolama alanında tutulur."**

ifadesini kullan.

---

# 8. VERİ SİLME – ÇOK ÖNEMLİ

Uygulamada kullanıcı hesabı bulunmamaktadır.

Geliştirici tarafından işletilen backend veya merkezi kullanıcı veritabanı bulunmamaktadır.

Bu nedenle geliştiricinin sunucusundan silinecek kullanıcı hesabı veya quiz geçmişi bulunmaz.

Kullanıcının cihazında bulunan yerel uygulama verilerini silebilmesi için aşağıdaki seçenekleri açıkça belirt:

**Android Ayarları → Uygulamalar → Einbürgerung Plus → Depolama → Verileri Temizle**

veya

**Einbürgerung Plus uygulamasını cihazdan kaldırmak (uninstall).**

Bu işlem Room Database, DataStore/SharedPreferences gibi uygulamanın yerel verilerini silebilir.

Ancak işletim sistemi, cihaz yedekleri veya üçüncü taraf hizmetler üzerindeki veriler için geliştiricinin kontrolü dışındaki durumlar hakkında mutlak garanti verme.

Ayrıca AdMob veya Google Play tarafından işlenen verilerin, uygulamayı kaldırmakla otomatik olarak silindiğini söyleme.

Bu üçüncü taraf veriler ilgili sağlayıcıların kendi politika ve saklama kurallarına tabidir.

---

# 9. VERİ SAKLAMA

Yerel quiz verileri:

**Kullanıcı tarafından silinene, uygulama verileri temizlenene veya uygulama kaldırılana kadar cihazda tutulabilir.**

Geliştiricinin backend'i olmadığı için quiz geçmişi geliştirici sunucularında tutulmaz.

Google AdMob ve Google Play Billing tarafından işlenebilecek verilerin saklama süreleri hakkında tahmin yürütme.

Bu verilerin ilgili Google hizmetlerinin kendi saklama ve gizlilik politikalarına tabi olduğunu belirt.

---

# 10. TOPLANMAYAN VERİLER

Uygulamanın kendi backend'i üzerinden aşağıdaki kişisel veriler toplanmaz:

* Ad
* Soyad
* E-posta
* Telefon
* Kullanıcı adı
* Şifre
* Profil fotoğrafı
* Kamera görüntüsü
* Mikrofon/ses
* GPS konumu
* Fotoğraf
* Video
* Dosya
* SMS
* Kişiler
* Bluetooth verileri
* Kullanıcı tarafından oluşturulan kişisel metinler

Ancak AdMob ve Google Play Billing gibi üçüncü taraf hizmetlerin kendi hizmetleri kapsamında teknik, reklam veya satın alma verileri işleyebileceğini ayrıca açıkla.

---

# 11. ANDROID İZİNLERİ

Uygulamada gerçek projeye göre aşağıdaki izinleri açıkla:

* INTERNET
* ACCESS_NETWORK_STATE
* Google Play Billing ile ilgili billing mekanizması
* Google Mobile Ads SDK'nın ihtiyaç duyduğu reklam kimliği mekanizmaları

Kullanıcıdan runtime olarak şu izinler istenmemektedir:

* Kamera
* Mikrofon
* GPS / hassas konum
* Kişiler
* SMS
* Bluetooth
* Fotoğraf / video
* Dosya erişimi

İzinler hakkında yalnızca gerçek AndroidManifest ve SDK davranışına uygun açıklamalar yap.

---

# 12. ANALYTICS VE CRASH REPORTING

Açıkça belirt:

Geliştirici tarafından aşağıdaki hizmetler kullanılmamaktadır:

* Google Analytics
* Firebase Analytics
* Firebase Crashlytics
* Mixpanel
* Sentry
* Özel kullanıcı takip sistemi

Ancak AdMob'un reklam performansı ve reklam hizmetleri kapsamında kendi ölçüm mekanizmalarının bulunabileceğini ayrıca belirt.

"Kullanıcı hiçbir şekilde takip edilmez" gibi mutlak bir ifade kullanma.

---

# 13. KONUM

Uygulama doğrudan:

* GPS
* ACCESS_FINE_LOCATION
* ACCESS_COARSE_LOCATION

kullanmaz.

Ancak üçüncü taraf reklam hizmetleri IP adresi veya diğer teknik bilgiler üzerinden yaklaşık konum tahmini yapabilir.

Bu ihtimali doğru ve temkinli şekilde açıkla.

---

# 14. KAMERA / MİKROFON / DOSYA / GALERİ

Uygulama:

* Kamera kullanmaz.
* Mikrofon kullanmaz.
* Ses kaydetmez.
* Galeriye erişmez.
* Kullanıcı dosyalarını okumaz.
* Fotoğraf/video yüklemez.

Bunları açıkça belirt.

---

# 15. CLIPBOARD

Uygulama clipboard/pano verilerini özel olarak toplamaz veya uzak sunucuya göndermez.

---

# 16. BİLDİRİMLER

Push notification veya Firebase Cloud Messaging kullanılmıyorsa bunu açıkça belirt.

Gerçek uygulamada local notification da yoksa:

**"Uygulama bildirim göndermek amacıyla kişisel kullanıcı profili oluşturmaz."**

gibi uygun bir ifade kullan.

---

# 17. KULLANICI TARAFINDAN OLUŞTURULAN İÇERİK

Uygulamada UGC bulunmamaktadır.

Kullanıcı:

* soru cevaplar,
* test çözer,
* favori belirler,
* hedef belirler.

Bu bilgiler cihazdaki yerel veritabanında tutulur.

Kullanıcının cevapları geliştirici sunucusuna gönderilmez.

---

# 18. ÇEVRİMDIŞI ÇALIŞMA

Uygulamanın yerel olarak bulunan soru ve test içerikleri internet olmadan çalışabilir.

İnternet bağlantısı aşağıdaki üçüncü taraf hizmetler için gerekebilir:

* AdMob reklamları
* Google Play Billing
* satın alma durumunun kontrolü
* gerekli Google Play hizmetleri

Offline kullanım hakkında gerçek uygulama davranışının dışında garanti verme.

---

# 19. GDPR / AVRUPA

Uygulama Almanya ve Avrupa'da kullanılabileceği için GDPR bölümünü mutlaka oluştur.

Ancak UMP entegrasyonu olmadığı için:

**"UMP consent formu uygulanmaktadır"**

demeyeceksin.

Bunun yerine:

* kullanıcı gizliliği,
* reklam kişiselleştirme seçenekleri,
* Google hizmetlerinin veri işlemesi,
* consent gerektiren durumlar,
* kullanıcı hakları,
* veri silme,
* veri erişimi,
* itiraz,
* kısıtlama,
* düzeltme,
* geçerli olduğu ölçüde veri taşınabilirliği

konularını açıklayacaksın.

Kullanıcıların reklam kişiselleştirme tercihlerini cihaz ve Google hizmetleri üzerinden yönetebileceğini genel ve temkinli biçimde belirt.

---

# 20. KVKK

Türkiye'deki kullanıcılar için KVKK kapsamında kullanıcı haklarını açıkla.

Özellikle:

* bilgi talep etme,
* kişisel verilerin işlenip işlenmediğini öğrenme,
* düzeltme,
* silme/yok etme,
* işlemeye itiraz,
* ilgili mevzuattaki diğer haklar

konularını anlaşılır biçimde belirt.

Geliştiricinin kendi sunucusunda kullanıcı hesabı veya quiz geçmişi tutulmadığını açıkla.

Ancak üçüncü taraf Google hizmetlerinin kendi veri işleme faaliyetlerinin ayrıca bulunduğunu belirt.

---

# 21. ÜÇÜNCÜ TARAF HİZMETLER

Aşağıdaki hizmetleri açıkça listele:

### Google AdMob

Amaç:

* Reklam sunumu
* Reklam ölçümü
* Reklam performansı
* Kötüye kullanım / sahtekarlık önleme

Privacy Policy:

https://policies.google.com/privacy

### Google Play Billing

Amaç:

* Uygulama içi satın alma
* Premium ürün yönetimi
* Satın alma durumunun doğrulanması

Privacy Policy:

https://policies.google.com/privacy

Firebase kullanılmadığını ayrıca belirt.

---

# 22. ULUSLARARASI VERİ AKTARIMI

Google'ın küresel altyapısı nedeniyle üçüncü taraf hizmetler kapsamında bazı teknik veya satın alma/reklam verilerinin kullanıcının bulunduğu ülke dışındaki ülkelerde işlenebileceğini belirt.

ABD veya belirli bir veri merkezi için doğrulanmamış kesin ifadeler kullanma.

---

# 23. ÇOCUKLAR

Uygulama çocukları hedefleyen bir uygulama değildir.

Ana hedef:

**Almanya Vatandaşlık Testi'ne hazırlanan kullanıcılar / yetişkin adaylar / göçmenler / vatandaşlık sınavına hazırlanan kişiler.**

Uygulama çocuklara yönelik özel profil veya çocuklardan doğrudan kişisel veri toplama özelliğine sahip değildir.

Ancak uygulamanın çocuklar tarafından kullanılmasının tamamen imkânsız olduğunu iddia etme.

---

# 24. RESMİ KURUM REDDİ

BU BÖLÜM MUTLAKA BULUNMALI.

Şuna benzer açık bir açıklama oluştur:

**"Einbürgerung Plus bağımsız bir eğitim uygulamasıdır. Uygulama Almanya Federal Hükümeti, Bundesamt für Migration und Flüchtlinge (BAMF) veya başka herhangi bir Alman resmi kurumu tarafından geliştirilmemiş, işletilmemiş, onaylanmamış veya desteklenmemiştir."**

Uygulamanın yalnızca eğitim ve hazırlık amacı taşıdığını belirt.

Vatandaşlık başvurusu veya resmi sınav sonucu konusunda garanti verilmediğini belirt.

---

# 25. TELİF / İÇERİK

ÇOK ÖNEMLİ:

"Resmi Einbürgerungstest soruları kamu malıdır."

gibi kesin hukuki iddialarda bulunma.

Bunun yerine şu ayrımı oluştur:

* Resmi sınavla ilgili içerikler eğitim ve hazırlık amacıyla sunulmaktadır.
* Uygulama bağımsızdır.
* Uygulamadaki Türkçe/İngilizce çeviriler, açıklamalar, düzenlemeler ve özgün derlemeler geliştirici tarafından oluşturulmuş olabilir ve bunlara ilişkin haklar ilgili hukuka tabidir.
* Resmi kaynakların kullanılması herhangi bir resmi ortaklık veya onay anlamına gelmez.
* BAMF veya diğer resmi kurumların marka ve isimlerinin kullanımı resmi bağlantı anlamına gelmez.

Özellikle:

**"Uygulama içeriğindeki açıklamalar, çeviriler ve özgün derlemeler geliştirici tarafından hazırlanmıştır."**

şeklinde uygun bir ifade kullan.

---

# 26. GÜVENLİK

Aşağıdaki güvenlik yaklaşımını açıkla:

* Kullanıcı hesabı bulunmaması
* Geliştirici backend'i bulunmaması
* Quiz verilerinin cihazda tutulması
* Cleartext HTTP kullanılmaması
* Gereksiz hassas Android izinlerinin kullanılmaması

Ancak:

"Veriler %100 güvendedir."

"Veriler hiçbir zaman ele geçirilemez."

gibi garanti verme.

---

# 27. GİZLİLİK POLİTİKASI DEĞİŞİKLİKLERİ

Uygulamaya:

* yeni SDK,
* yeni reklam sistemi,
* analytics,
* backend,
* kullanıcı hesabı,
* yeni veri işleme faaliyeti

eklenirse gizlilik politikasının güncelleneceğini belirt.

Son Güncelleme Tarihi açıkça gösterilsin.

---

# 28. İLETİŞİM BİLGİLERİ

**Geliştirici: Muhammed Ceylan**

**Destek E-postası: [noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)**

Bu e-posta gizlilik ve veri koruma soruları için iletişim adresi olarak gösterilsin.

---

# 29. GİZLİLİK POLİTİKASININ BAŞLIK YAPISI

Nihai metni şu sırayla oluştur:

1. Gizlilik Politikası
2. Son Güncelleme Tarihi
3. Geliştirici ve İletişim
4. Uygulama Hakkında
5. Hangi Veriler Toplanır veya İşlenir?
6. Toplanmayan Veriler
7. Cihazda Yerel Olarak Saklanan Veriler
8. Google AdMob ve Reklamlar
9. Google Play Billing ve Premium
10. Üçüncü Taraf Hizmetler
11. İnternet ve Ağ Kullanımı
12. Veri Saklama
13. Veri Silme
14. Veri Paylaşımı
15. Uluslararası Veri Aktarımı
16. Android İzinleri
17. Veri Güvenliği
18. GDPR ve Avrupa Kullanıcıları
19. KVKK ve Türkiye'deki Kullanıcılar
20. Çocukların Gizliliği
21. Kullanıcı Hakları
22. Resmi Kurum Olmadığına İlişkin Açıklama
23. İçerik, Çeviri ve Telif Açıklaması
24. Politika Değişiklikleri
25. İletişim
26. Üçüncü Taraf Gizlilik Politikaları

---

# 30. ALMANCA VE İNGİLİZCE SÜRÜMLER

ÇIKTIYI 3 AYRI TAM VERSİYON HALİNDE HAZIRLA:

## VERSİYON 1 – TÜRKÇE

Başlık:

**Einbürgerung Plus – Gizlilik Politikası**

## VERSİYON 2 – İNGİLİZCE

Başlık:

**Einbürgerung Plus – Privacy Policy**

İngilizce metin Türkçe metnin birebir hukuki anlamını koruyan doğal ve profesyonel İngilizce olmalı.

## VERSİYON 3 – ALMANCA

Başlık:

**Einbürgerung Plus – Datenschutzerklärung**

Almanca metin Almanya'daki kullanıcıların rahatça anlayabileceği profesyonel ve doğal Almanca olmalı.

Almanca versiyonda GDPR terminolojisini doğru kullan.

Örneğin:

* Datenschutz
* personenbezogene Daten
* Verarbeitung
* Verantwortlicher
* Betroffenenrechte
* Löschung
* Einwilligung
* Drittanbieter
* Datenübermittlung
* Auftragsverarbeitung

gibi uygun hukuki terminolojiyi bağlama göre kullan.

Türkçe, İngilizce ve Almanca metinler arasında anlam farklılığı oluşturma.

---

# 31. ÇIKTI KURALLARI

Nihai metinde:

* Emoji kullanma.
* Gereksiz teknik kod bilgisi verme.
* Package name, SDK version veya Kotlin sürümü gibi gereksiz geliştirici bilgilerini kullanma.
* Kullanıcıyı korkutan ifadeler kullanma.
* Hukuki kesinlik iddiasında bulunma.
* UMP mevcut değilken mevcutmuş gibi gösterme.
* Firebase varmış gibi gösterme.
* Analytics varmış gibi gösterme.
* Kullanıcı hesabı varmış gibi gösterme.
* Backend varmış gibi gösterme.
* Google'ın veri saklama sürelerini tahmin etme.
* "Kamu malı" şeklinde kesin telif iddiası yapma.
* Kart bilgilerinin geliştiriciye geldiğini söyleme.
* Kullanıcı verilerinin geliştirici sunucusunda tutulduğunu söyleme.

Özellikle şu gerçeği koru:

**Uygulamanın kendi backend'i yoktur ve quiz ilerlemesi cihazda yerel olarak tutulur.**

Ancak:

**AdMob ve Google Play Billing gibi üçüncü taraf hizmetlerin kendi veri işleme faaliyetleri vardır.**

Bu ayrımı metnin tamamında tutarlı şekilde koru.

---

# 32. SON KONTROL

Metni oluşturmadan önce aşağıdaki kontrolü kendi içinde yap:

[ ] UMP mevcut değil → UMP varmış gibi yazılmadı.

[ ] AdMob açıklandı.

[ ] Google Play Billing açıklandı.

[ ] Purchase Token doğru şekilde açıklandı.

[ ] Kart bilgilerinin geliştiriciye gelmediği açıklandı.

[ ] Room/SQLite yerel verileri açıklandı.

[ ] Kullanıcı hesabının olmadığı açıklandı.

[ ] Backend olmadığı açıklandı.

[ ] Firebase olmadığı açıklandı.

[ ] Analytics olmadığı açıklandı.

[ ] Crashlytics olmadığı açıklandı.

[ ] Kamera olmadığı açıklandı.

[ ] Mikrofon olmadığı açıklandı.

[ ] GPS olmadığı açıklandı.

[ ] Galeri/dosya erişimi olmadığı açıklandı.

[ ] Veri silme yöntemi açıklandı.

[ ] Android Ayarları → Uygulamalar → Einbürgerung Plus → Depolama → Verileri Temizle yöntemi açıklandı.

[ ] Uygulamayı kaldırarak yerel verilerin silinebileceği açıklandı.

[ ] Üçüncü taraf Google verilerinin uygulama silinince otomatik olarak silindiği iddia edilmedi.

[ ] GDPR dikkate alındı.

[ ] KVKK dikkate alındı.

[ ] EEA/UK/İsviçre reklam consent konusu yanlış aktarılmadı.

[ ] Çocuklar bölümü eklendi.

[ ] BAMF/resmi kurum olmadığı açıklandı.

[ ] "Kamu malı" şeklinde kesin telif iddiası yapılmadı.

[ ] Türkçe/İngilizce/Almanca çevirilerin ve özgün açıklamaların hakları konusunda temkinli ifade kullanıldı.

[ ] Destek e-postası eklendi.

[ ] Türkçe, İngilizce ve Almanca sürümler birbirleriyle anlam açısından tutarlı.

---

# SON TALİMAT

Şimdi yukarıdaki tüm gerçek teknik bilgileri kullanarak **Einbürgerung Plus için profesyonel, eksiksiz ve yayınlanmaya hazır Gizlilik Politikası oluştur.**

Önce Türkçe sürümü, ardından İngilizce sürümü, ardından Almanca sürümü oluştur.

Her üç sürümde de aynı hukuki ve teknik gerçekleri koru.

UMP entegrasyonu mevcut olmadığı için bunu varmış gibi gösterme.

Metni, Google Play Store'daki gizlilik politikası URL'sinde yayınlanabilecek profesyonel bir belge kalitesinde hazırla.

Geliştirici:

**Muhammed Ceylan**

E-posta:

**[noovalaunch@gmail.com](mailto:noovalaunch@gmail.com)**

Son Güncelleme Tarihi:

**18 Ağustos 2026**
