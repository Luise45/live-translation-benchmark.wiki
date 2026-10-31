# Shortlist \- angepasst




# 1. Die begründete Shortlist

Im Folgenden finden sich die ausgewählten Modelle für die Live Translation Pipeline. Dazu gibt es eine kurze technische Übersicht, sowie eine Begründung. Alle diese Modelle haben die zugrundeliegenden Auswahlkriterien mindestens erfüllt. Die Unterteilung der Modelle wurde aus der Perspektive des Testaufbaus vorgenommen. Dabei stellte sich heraus, das einige Kategorisierungen nicht sehr klar abzugrenzen sind. Diese Unklarheit wurde nicht abschließend bearbeitet, da sie den Testaufbau nicht grundlegend beeinflusst. 


**Tabelle: Die ausgewählten Modelle für den Bau der Test-Pipeline**

| **Modelltyp/-name** | **Begründung** |
| --- | --- |
| **Speech to Speech** |  |
| OpenAI GPT-Realtime-Translate | Spezialisierung auf Live-Translation, dokumentierte Telefonieintegration, EU-Verarbeitung |
| Google Gemini 3.5 Live Translate Preview | Integrierte S2S Verarbeitung, besonders breite Sprachunterstützung, automatische Quellidentifikation, gute technische Evaluierbarkeit |
| DeepL Voice API | Besonders gute Telefoniekompatinbilität, Terminologieanpassung, integrierte Kaskadenreferenz |
| Microsoft Azure Live Interpreter | EU-Bereitstellung, breite Sprachunterstützung für Live-Translation, gute Evaluierbarkeit, nachvollziehbares Preismodell |
| **Integrierte Provider-Cascade** |  |
| Soniox | Ein Anbieter kombiniert STT + Übersetzung + TTS, Echtzeitfähigkeit - laufende Übersetzung während Gespräch, mehrsprachige Gespräche, Vergleichbarkeit gegeben |
| **Klassische Cloud-Service-Cascade** |  |
| AWS Transcribe + Translate + Polly | Vollständige Kaskade innerhalb eines Providers, Stufen klar voneinander getrennt, eignet sich für Echtzeit S2S Vergleich, geringer Aufwand für Bereitstellung der Infrastruktur |
| Google Cloud Speech-to-Text → Cloud Translation → Cloud Text-to-Speech | Eigene Cloud-Dienste für alle drei Verarbeitungsschritte, Echtzeitverarbeitung: Zwischenergebnisse schon im Gespräch, neuronale maschinelle Übersetzung und übersetzungsspezialisiertes Sprachmodell, Ergebnisse aller Komponenten überprüfbar |
| **Multi-Provider Cascade** |  |
| Deepgram Nova-3 (TTS) + DeepL Translation API v3 (MT) + ElevenLabs Flash v2.5 | STT: große Korrektheit in Transkription, Sprecher\*innenerkennnung, umfangreicher Sprachhorizont, MT: solide Übersetzungsleistung, Anpassbarkeit von Glossaren, schnelle Integration, TTS: niedrige Latenz, spezialisiert auf Echtzeitanwendung |
| Soniox stt-rt-v5 (TTS + MT) + ElevenLabs Flash v2.5\[DeepL Translation API v3 (MT) als mögliche Ergänzung\] | STT+MT: vereint Transkription + Spracherkennung + Translation + End-of-Turn-Erkennung in einer WebSocket-Verbindung, breite Sprachunterstützung, Echtzeitübersetzung, TTS: niedrige Latenz, spezialisiert auf Echtzeitanwendung |

Im zweiten Abschnitt dieser Liste finden sich Modelle, die ebenfalls über interessante Vorzüge verfügen, und im weiteren Verlauf unseres Testings interessant werden könnten. Abschließend werden alle ausgeschlossenen Modelle mit einer knappen Begründung für unsere Entscheidung erwähnt. 


## a. Direct S2S : 

Direct S2S bezeichnet hier integrierte Audio-to-Audio-Übersetzungsmodelle, die gesprochene Sprache entgegennehmen und übersetztes Audio ausgeben, ohne dass eine eigene ASR-/MT-/TTS-Kaskade aufgebaut werden muss. Die vollständige interne Modellverarbeitung ist dabei nicht zwingend öffentlich offengelegt.

### i. OpenAI GPT-Realtime-Translate

**Info**

GPT-Realtime-Translate ist ein proprietäres, cloudbasiertes Speech-to-Speech-Modell für kontinuierliche Echtzeit-Sprachübersetzung. Über den dedizierten Endpunkt `/v1/realtime/translations` verarbeitet das Modell fortlaufend eingehendes Audio und gibt bereits während des Sprechens übersetztes Audio sowie Transkript-Deltas aus. Der Zugriff erfolgt über WebRTC oder WebSocket. Eine separat aufzubauende ASR-/MT-/TTS-Pipeline ist nicht erforderlich. Die vollständige interne Modellarchitektur wird jedoch nicht öffentlich offengelegt. OpenAI dokumentiert über 70 Eingangssprachen und 13 gesprochene Zielsprachen. Deutsch, Englisch sowie Französisch, Russisch, Spanisch und Vietnamesisch werden als gesprochene Zielsprachen unterstützt. Türkisch ist nur als Eingabesprache verfügbar. Für die Telefonie steht eine Twilio-Referenzimplementierung bereit, die zwischen 8-kHz-μ-law-Telefonieaudio und dem benötigten 24-kHz-PCM16-Format konvertiert.

**Begründung**

**Grund 1 – Spezialisierung auf Live-Translation**

Das Modell wurde gezielt für fortlaufende Sprachübersetzung entwickelt. Übersetztes Audio kann bereits während der laufenden Spracheingabe erzeugt werden, ohne vollständig abgeschlossene Sprecherturns abwarten zu müssen.

Damit eignet es sich grundsätzlich für die Anforderungen einer Live-Telefonieübersetzung.

**Grund 2 – Dokumentierte Telefonieintegration**

OpenAI stellt eine konkrete Twilio-Referenzarchitektur zur Verfügung. Diese beschreibt die Audioformat-Konvertierung, Verarbeitung über getrennte Übersetzungssessions und Rückgabe der übersetzten Sprachdaten.

Dadurch lässt sich ein Telefonie-Prototyp anhand einer bereits dokumentierten Integrationsstrategie umsetzen.

**Grund 3 – Erfüllung der Muss-Kriterien**

GPT unterstützt Deutsch und Englisch sowie vier der fünf geforderten Testsprachen vollständig als gesprochene Übersetzungsziele: Französisch, Russisch, Spanisch und Vietnamesisch.

Streaming, bidirektionale Verarbeitung über getrennte Richtungen und Telefonieintegration sind ebenfalls dokumentiert.

**Grund 4 – EU-Verarbeitung, Benchmarks und Kosten**

Für den Übersetzungsendpunkt ist EU-Datenresidenz dokumentiert. Die Nutzung setzt eine entsprechende Berechtigung und Konfiguration voraus, insbesondere hinsichtlich Modified Abuse Monitoring beziehungsweise Zero Data Retention.

Für berechtigte, ab dem 05.03.2026 veröffentlichte Modelle kann ein zusätzlicher Preisaufschlag von 10 % für Data Residency anfallen.

Die OpenAI-Publikationsrichtlinie unterstützt grundsätzlich die Veröffentlichung von Forschung über die API. Die konkreten Nutzungs- und Datenschutzbedingungen bleiben dabei maßgeblich.

Laut offizieller Modellseite beträgt der Preis **0,034 USD pro Audiominute**.

**Bekannte Einschränkungen**

- Türkisch sowie Bengalisch, Bulgarisch, Polnisch und Arabisch stehen nicht als Audiozielsprachen zur Verfügung.
- Keine Unterstützung benutzerdefinierter Glossare oder frei konfigurierbarer Übersetzungsanweisungen.
- Medienkonvertierung für klassische G.711-Telefonie erforderlich.
- Produktreifestatus nicht ausdrücklich als GA bestätigt.
- EU-Verarbeitung erfordert geeignete Zugangs- und Vertragsbedingungen.

GPT-Realtime-Translate erfüllt die funktionalen Muss-Kriterien und bietet durch die spezialisierte Streaming-Verarbeitung sowie die dokumentierte Telefonieintegration eine geeignete Grundlage für den Proof of Concept. 


### ii. Google Gemini 3.5 Live Translate Preview

**Info**

Gemini 3.5 Live Translate Preview ist ein integriertes Audio-to-Audio-Modell von Google DeepMind für kontinuierliche Echtzeit-Sprachübersetzung.Über die Gemini Live API werden eingehende Audiostücke fortlaufend verarbeitet und als übersetzte Audiostücke ausgegeben. Optional stehen Transkripte zur Verfügung.Das Modell unterstützt über 70 Sprachen, darunter Deutsch, Englisch, alle fünf Testsprachen sowie Bengalisch, Bulgarisch, Polnisch und Arabisch.Die gewünschte Zielsprache wird pro Session festgelegt. Die Schnittstelle verwendet bidirektionale WebSockets mit 16-kHz-PCM-Eingabe und 24-kHz-PCM-Ausgabe. Eine kundenseitige ASR-/MT-/TTS-Kaskade ist nicht erforderlich. Die vollständige interne Modellarchitektur ist jedoch nicht öffentlich offengelegt.Die Modellversion befindet sich im Public-Preview-Status.

**Begründung**

**Grund 1 – Integrierte Speech-to-Speech-Verarbeitung**

Gemini ist speziell für die direkte Verarbeitung und Generierung von Audio im Übersetzungskontext ausgelegt.

Damit stellt das Modell einen relevanten Vergleichskandidaten zu GPT-Realtime-Translate dar, ohne dass eine eigene klassische Übersetzungskaskade entwickelt werden muss.

**Grund 2 – Besonders breite Sprachunterstützung**

Gemini deckt alle geforderten Testsprachen ab. Zusätzlich sind sämtliche vier Präferenzsprachen in der offiziellen Live-Translate-Sprachliste aufgeführt, einschließlich Bengalisch (`bn`).Die Sprachabdeckung ist besonders für mehrsprachige Contact-Center-Anwendungen relevant.

**Grund 3 – Automatische Quellsprachidentifikation**

Gemini erkennt die gesprochene Eingangssprache automatisch. Die Zielsprache wird über `targetLanguageCode` pro Sitzung definiert.Für bidirektionale Telefongespräche kann die Integration mit getrennten Übersetzungsrichtungen umgesetzt werden.

**Grund 4 – Gute technische Evaluierbarkeit**

Google stellt API-Dokumentation, AI Studio, SDK-Beispiele sowie eine Beispielanwendung zur Verfügung.Dadurch ist ein strukturierter Vergleich zu GPT hinsichtlich Streaming-Verhalten, Integrationsaufwand und Übersetzungsqualität möglich.

**Bekannte Einschränkungen**

- Public Preview, kein bestätigter GA-Status.
- Für die konkrete Modellversion ist nur ein globaler Bereitstellungsstandort dokumentiert; EU-exklusive Verarbeitung ist nicht nachgewiesen.
- Keine native Unterstützung von G.711 mit 8 kHz.
- Keine dokumentierte Terminologiesteuerung durch Glossare oder freie Kontextprompts.
- Hersteller nennt mögliche Schwierigkeiten bei Akzenten, Sprecherwechseln und Hintergrundgeräuschen.
- Keine garantierten Ende-zu-Ende-Latenzwerte für reale Telefoniebedingungen.

Gemini erfüllt die funktionalen Muss-Kriterien und ergänzt GPT durch eine umfangreiche Sprachunterstützung.

Trotz Preview-Status und fehlender bestätigter EU-Datenresidenz bleibt das Modell für einen technischen Vergleich mit geeigneten, freigegebenen Testdaten relevant.


### iii. DeepL Voice API

**Info**

DeepL Voice API ist ein cloudbasierter Dienst für kontinuierliche Echtzeit-Sprachübersetzung. Die API stellt Transkription, maschinelle Übersetzung und optional synthetisierte Sprachausgabe über einen integrierten Dienst bereit.                                                                                                                           Die Verarbeitung ist **funktional kaskadiert (ASR → MT → TTS)**. Die einzelnen Schritte müssen nicht separat durch die Anwendung orchestriert werden. Die vollständige interne Modellarchitektur ist allerdings nicht öffentlich dokumentiert. DeepL stellt die Übersetzung bereit und verwendet für bestimmte Sprachen externe Dienstleister bei Transkription und Sprachsynthese.

**Begründung**

**Grund 1 – Besonders gute Telefoniekompatibilität**

DeepL Voice API unterstützt G.711 A-law und μ-law bei 8 kHz nativ für Audioeingabe und Audioausgabe.Dadurch ist bei kompatiblen Telefonie-Audioströmen keine zwingende Resampling-Stufe erforderlich. Eine Telefonie-/WebSocket-Bridge kann für die Anbindung weiterhin notwendig sein. Im Vergleich zu den dokumentierten Integrationswegen von GPT und Gemini reduziert dies den notwendigen Aufwand zur Audioformat-Konvertierung.

**Grund 2 – Erfüllung der Sprach-Muss-Kriterien**

Deutsch, Englisch sowie Türkisch, Russisch, Französisch und Spanisch sind sowohl in der offiziellen Entwicklerdokumentation als auch in der vertraglichen Leistungsbeschreibung als Sprachen für vollständige Speech-to-Speech-Übersetzungen aufgeführt.

**Vietnamesisch wird unterschiedlich dokumentiert:**

Die aktuelle DeepL-Entwicklerdokumentation führt Vietnamesisch für Transkription, Übersetzung und gesprochene Ausgabe auf. Die Sprachausgabe wird dabei durch einen externen Dienstleister bereitgestellt. In der vertraglichen Leistungsbeschreibung mit Stand August 2026 wird Vietnamesisch hingegen als Audioeingabesprache geführt, nicht jedoch als gesprochene Zielsprache. Damit sind **mindestens vier der fünf geforderten Testsprachen eindeutig belegt**. Laut Entwicklerdokumentation werden alle fünf unterstützt. Die tatsächliche vertragliche Verfügbarkeit der vietnamesischen Sprachausgabe muss für den konkreten API-Tarif bestätigt werden.

Zusätzlich werden Bulgarisch, Polnisch und Arabisch als gesprochene Zielsprachen unterstützt. Bengalisch ist als Audioeingabe und Textübersetzung verfügbar, jedoch nicht als gesprochene Zielausgabe.

**Grund 3 – Terminologieanpassung**

DeepL unterstützt bis zu zehn Glossare pro Voice-Session sowie Spoken Terms für die Berücksichtigung von Fachbegriffen, Produktnamen und Abkürzungen. Diese Funktionen sind im Contact-Center-Umfeld relevant, da bei Kundengesprächen häufig Produktbezeichnungen, Eigennamen und technische Fachausdrücke korrekt übertragen werden müssen.

**Grund 4 – Integrierte Kaskadenreferenz**

DeepL ermöglicht einen direkten Vergleich zwischen einer integrierten Provider-Lösung und der selbst zusammengestellten Multi-Provider-Cascade aus Deepgram, DeepL Translation API und ElevenLabs. Dadurch können insbesondere Integrationsaufwand, Latenz, Kosten und Übersetzungsqualität verschiedener Kaskadenarchitekturen untersucht werden.

**Bekannte Einschränkungen**

- EU-exklusive Verarbeitung sämtlicher Voice-Komponenten einschließlich externer Dienstleister muss vertraglich geklärt werden.
- Für extern transkribierte Sprachen, darunter Vietnamesisch, Bulgarisch und Arabisch, muss die Quellsprache explizit festgelegt werden.
- Pro Session ist maximal eine gesprochene Zielsprache möglich.
- Ein Voice-fähiger API-Tarif ist erforderlich.
- Konkrete S2ST-Nutzungskosten und parallele Sessionlimits müssen tarifbezogen bestätigt werden.
- Mehrteilige Glossarbegriffe können durch Segmentgrenzen im Streaming verfehlt werden.
- Die Audioausgabe für Vietnamesisch ist in der Entwicklerdokumentation enthalten, aber in der vertraglichen Leistungsbeschreibung vom August 2026 noch nicht aufgeführt.

**Besonders kritischer Punkt – Lizenz und Benchmarks**

Die DeepL-AGB enthalten in Abschnitt **8.1.1(e)** Einschränkungen für Benchmarks und Kapazitätstests der technischen Infrastruktur.

Abschnitt **8.1.1(f)** schränkt die Verwendung zur Entwicklung ähnlicher ML-basierter Dienste ein, unter anderem im Bereich Übersetzung.

**Ausgewählt – Kategorie b: Integrierte Provider-Cascade.**

DeepL Voice API ist aufgrund der nativen Telefoniecodec-Unterstützung, der mindestens vier eindeutig belegten Testsprachen, der Terminologieanpassung und der Produktreife ein besonders relevanter Vergleichskandidat. Der Dienst wird nicht als nachgewiesenes Direct-S2S-Modell klassifiziert. Vor der Evaluation sind insbesondere die Lizenz-/Benchmarkbedingungen und die vertragliche Verfügbarkeit der vietnamesischen Sprachausgabe zu klären.


### iv. Microsoft Azure Live Interpreter

**Info**

Microsoft Azure Live Interpreter ist ein integrierter Speech-to-Speech-Dienst für kontinuierliche Echtzeit-Sprachübersetzung. Die Lösung erkennt die gesprochene Eingangssprache automatisch, unterstützt Sprachwechsel innerhalb einer Sitzung und erzeugt laut Microsoft übersetzte Sprache unter Berücksichtigung von Sprechstil und Tonfall. Live Interpreter ist seit Ende 2025 allgemein verfügbar (GA). Der Zugriff erfolgt über das Azure Speech SDK und einen dokumentierten Universal-v2-Endpunkt. Die interne Modellarchitektur ist nicht ausreichend offengelegt, um Live Interpreter eindeutig als Direct S2S oder funktional kaskadiert einzuordnen.

Die klassische Azure Speech Translation Standard API ist hiervon zu unterscheiden. Sie kann als Vergleichsvariante unter „c. Klassische Cloud-Service-Cascade“ betrachtet werden.

**Begründung**

**Grund 1 – EU-Bereitstellung**

Microsoft dokumentiert für Live Interpreter die Region West Europe. Die klassische Speech Translation Standard API unterstützt zusätzliche europäische Regionen, darunter Germany West Central. Die regionale Bereitstellung ist für den geplanten Einsatz mit potenziell personenbezogenen Gesprächsdaten besonders relevant. Die konkreten Datenverarbeitungsbedingungen hängen von der verwendeten Ressource, Konfiguration und den vereinbarten Vertragsbedingungen ab.

**Grund 2 – Sprachunterstützung für Live-Translation**

Microsoft verweist für Live Interpreter auf die offiziellen Sprachlisten der Azure-Speech-Plattform. Deutsch, Englisch sowie Vietnamesisch, Russisch, Türkisch, Französisch und Spanisch sind für die Spracherkennung und als Zielsprachen der Speech Translation dokumentiert. Für diese Sprachen stellt Azure außerdem passende Text-to-Speech-Stimmen bereit. Die Microsoft-Dokumentation unterscheidet jedoch zwischen Textzielsprachen, Sprachsynthese und der konkreten Speech-to-Speech-Funktion. Daher ist die Unterstützung der benötigten Sprachkomponenten dokumentiert, während die vollständige bidirektionale Audioübersetzung innerhalb der tatsächlich verwendeten Live-Interpreter-Konfiguration im PoC überprüft werden muss.

**Grund 3 – Gute technische Evaluierbarkeit**

Microsoft stellt Speech SDK, Dokumentation und Beispielimplementierungen bereit. Zusätzlich ist innerhalb desselben Anbieterökosystems eine klassische Speech-Translation-Variante verfügbar. Dadurch lassen sich verschiedene Integrationsansätze miteinander vergleichen.

**Grund 4 – Nachvollziehbares Preismodell**

Die Azure-Preisdokumentation unterscheidet zwischen Eingabeaudio, Textausgabe und synthetisierter Audioausgabe.

**Bekannte Einschränkungen**

- Vollständige bidirektionale Audioübersetzung der gewünschten Sprachpaare muss für die konkrete Live-Interpreter-API praktisch bestätigt werden.
- Die interne Architektur ist nicht eindeutig dokumentiert.
- Native G.711-Unterstützung innerhalb von Live Interpreter ist nicht bestätigt.
- Terminologie- und Anpassungsfunktionen der Azure-Plattform sind nicht automatisch innerhalb von Live Interpreter verfügbar.
- Die Zulässigkeit einer Veröffentlichung eigener Benchmarks muss geprüft werden.
- Live Interpreter ist in West Europe, nicht aber in der geprüften Regionentabelle für Germany West Central aufgeführt.

**Offene Prüfpunkte**

- Audioausgabe für die ausgewählten Sprachpaare in beiden Richtungen
- Telefonie-Audioformate und notwendige Medienkonvertierung
- Terminologieanpassung
- Parallele Sessions und Concurrency-Limits
- Benchmark-Nutzungsbedingungen
- Tatsächliche Ende-zu-Ende-Latenz im Telefonie-PoC

**Ausgewählt – technische Audio- und Sprachpaarvalidierung ausstehend.**

Azure Live Interpreter ist aufgrund seiner dokumentierten Sprachfunktionen, Produktreife, EU-Bereitstellung und Entwicklerwerkzeuge ein relevanter Kandidat. Die endgültige Bestätigung der funktionalen Muss-Kriterien erfolgt anhand der vollständigen bidirektionalen Audioübersetzung im PoC.

Sollte eine zwingend benötigte Funktion in der konkret verwendeten API-Konfiguration nicht verfügbar sein, muss der vierte Kandidat erneut bewertet werden. Qwen LiveTranslate bleibt dafür ein möglicher Nachrücker.


## b. Integrierte Provider-Cascade: Soniox, alle Schritte kommen von einem Anbieter

**Info**

**Soniox **bietet eine Echtzeit-API, die gesprochene Sprache transkribiert und gleichzeitig in eine andere Sprache übersetzt. Für eine vollständige Sprach-zu-Sprach-Lösung lassen sich Soniox STT und Soniox TTS kombinieren. Der Anbieter dokumentiert Übersetzung in mehr als 60 Sprachen und über 3.600 Sprachpaare

**Begründung**

- **Ein Anbieter**: STT, Übersetzung und TTS können innerhalb der Soniox-Plattform kombiniert werden; man muss keine drei unterschiedlichen Anbieter integrieren.
- **Echtzeitfähigkeit**: Die Übersetzung wird fortlaufend ausgegeben, während die Person noch spricht.
- **Mehrsprachige Gespräche**: Soniox unterstützt sowohl einseitige Übersetzung in eine Zielsprache als auch bidirektionale Übersetzung für Gespräche.
- **Passend zur Benchmark-Frage**: Soniox ermöglicht es, eine integrierte Anbieter-Lösung mit klassischen Cloud-Kaskaden und Multi-Provider-Kaskaden zu vergleichen.


## **c. Klassische Cloud-Service-Cascade: Google, AWS, Cloud Anbieter stellt Dienste bereit **


### **i. AWS Transcribe + Translate + Polly**

**Audio → Amazon Transcribe → Amazon Translate → Amazon Polly → Audio**

**Info**

Amazon Transcribe ist für Speech-to-Text zuständig, Amazon Translate für die maschinelle Übersetzung und Amazon Polly für Text-to-Speech. AWS beschreibt Transcribe explizit als automatische Spracherkennung und Translate als neuronalen Übersetzungsdienst; Polly wandelt anschließend Text in synthetische Sprache um. AWS zeigt selbst genau diese Kombination als Speech-to-Speech-Translator.

**Begründung**

**Grund 1: Wirklich vollständige Kaskade innerhalb eines Providers**

Das ist methodisch wichtig, weil man dadurch eine **integrierte Provider-Kaskade** untersuchen kann, ohne für die einzelnen Verarbeitungsschritte unterschiedliche Anbieter kombinieren zu müssen. 

Zum Vergleich:

> **Deepgram + DeepL + ElevenLabs** wäre eine Multi-Provider-Kaskade.

Dort kommen STT, Übersetzung und TTS von drei verschiedenen Unternehmen. Bei AWS stammen alle drei Komponenten aus demselben Provider-Ökosystem.

**Grund 2: Die einzelnen Kaskadenstufen sind klar voneinander getrennt**

Bei AWS ist die Pipeline tatsächlich als einzelne Schritte betrachtet:

**Sprache**  
↓  
**Transcribe: Speech → Text**  
↓  
**Translate: Text → übersetzter Text**  
↓  
**Polly: Text → Speech**

Dadurch kann man später beispielsweise untersuchen:

- Wie gut funktioniert die Spracherkennung?
- Wie gut funktioniert die Übersetzung?
- Wie natürlich ist die Sprachausgabe?
- Wo entsteht zusätzliche Latenz?
- Welche Fehler entstehen durch die Übergabe zwischen den Komponenten?

AWS dokumentiert beispielsweise, dass Transcribe bei Streaming **laufend Transkriptionsresultate zurückgibt** und damit für Echtzeit-Anwendungen eingesetzt werden kann.

Das macht AWS für einen **Kaskaden-Benchmark** besonders interessant, weil die Architektur transparent bleibt.

**Grund 3: AWS eignet sich für einen Echtzeit-Speech-to-Speech-Vergleich**

Darüber hinaus unterstützt Amazon Transcribe Streaming-Transkription, sodass die Kaskade grundsätzlich auch für Echtzeit-Szenarien geeignet ist. Gleichzeitig bieten die einzelnen AWS-Dienste verschiedene Konfigurationsmöglichkeiten, beispielsweise benutzerdefinierte Vokabulare bei Transcribe und Steuerungsmöglichkeiten für die Sprachausgabe bei Polly. Dadurch bietet AWS eine vergleichsweise gut kontrollierbare und nachvollziehbare Kaskadenarchitektur.

**Grund 4: AWS bietet mehr Kontrolle über die einzelnen Komponenten als ein reines End-to-End-S2S-Modell:**

**Im Vergleich zu Gemini, GPT, Meta SeamlessM4T usw:**

Bei einem End-to-End-S2S-System bekommt man vereinfacht:

> Audio → Modell → Audio

Bei AWS kann man dagegen beobachten:

> Audio → **ASR** → Text → **MT** → Text → **TTS** → Audio

Das ist für eine wissenschaftliche Analyse interessant, weil die einzelnen Komponenten separat untersucht und ausgetauscht werden können.

Amazon Transcribe bietet beispielsweise Konfigurationsmöglichkeiten wie **Custom Vocabularies**, Speaker-Diarization und weitere Transkriptionsoptionen. 

Auch Polly lässt sich beispielsweise über **SSML** hinsichtlich Aussprache, Lautstärke, Tonhöhe und Sprechgeschwindigkeit steuern

**Grund 5: Geringer Aufwand für die Bereitstellung der Infrastruktur**

AWS bietet Transcribe, Translate und Polly als verwaltete Cloud-Dienste an. Über APIs und SDKs lassen sie sich in eine Anwendung integrieren, ohne die Modelle auf eigenen Servern installieren und betreiben zu müssen.

**Vorteil**: Weniger Aufwand für Installation und Wartung als bei einer selbst gehosteten Lösung wie NVIDIA Riva. Allerdings müssen die Dienste miteinander verbunden werden und verursachen Cloud-Kosten.

-\>AWS wurde daher nicht ausgewählt, weil es grundsätzlich das „beste“ Speech-to-Speech-System darstellt, sondern weil es einen besonders klaren und gut dokumentierten Vertreter einer integrierten Provider-Kaskade darstellt. Die Architektur eignet sich dadurch gut als Vergleichspunkt zu Multi-Provider-Kaskaden, Self-hosted-Systemen und direkten End-to-End-Speech-to-Speech-Modellen.


### **ii. Google Cloud**

**Google Cloud Speech-to-Text → Cloud Translation → Cloud Text-to-Speech**

**Info**

Google bietet Speech-to-Text für die Transkription, Cloud Translation für Textübersetzung und Cloud Text-to-Speech für die Synthese.

**Begründung **

Google bietet für alle drei Verarbeitungsschritte eigene Cloud-Dienste. Damit kann man eine integrierte Provider-Kaskade aufbauen, ohne für die Übersetzung oder Sprachausgabe einen zusätzlichen Anbieter zu benötigen. **Echtzeitverarbeitung : **Speech-to-Text unterstützt Streaming über eine bidirektionale gRPC-Verbindung und kann Zwischenergebnisse liefern, während eine Person noch spricht. **Unterschiedliche Übersetzungsoptionen : **Cloud Translation bietet klassische neuronale maschinelle Übersetzung (NMT) und ein übersetzungsspezialisiertes Sprachmodell. In der Advanced-Version stehen außerdem Funktionen wie Glossare und benutzerdefinierte Modelle zur Verfügung. **Separate Komponenten : **Weil Speech-to-Text, Translation und Text-to-Speech eigenständige Dienste sind, könnt ihr die Zwischenergebnisse speichern und beispielsweise Transkriptionsfehler und Übersetzungsfehler getrennt auswerten.


## d. Multi-Provider Cascade

### i. STT 

#### 1. konservativer Kandidat: Deepgram Nova 3

**Info**

Nova-3 ist Deepgrams Flaggschiff-STT-Modell für Batch- und Echtzeit-Transkription. Es unterstützt Streaming über WebSocket mit Interim Results und Endpointing, Deutsch und Englisch sowie Code-Switching im Multilingual-Modus; Deepgram nennt eine sub-300-ms-Streaming-Latenz. 

Es ist kommerziell lizenziert, als Cloud- oder Self-Hosting-Variante verfügbar; mit `mip_opt_out=true` wird die Anfrage vom Model Improvement Program ausgeschlossen und nach der Antwort nicht gespeichert.

Starke Erkennungsqualität und Testbarkeit: Keyterm Prompting, Smart Formatting und Entity Detection helfen bei Zahlen, Namen, Fachbegriffen und Formatierungen. 

Das Preismodell ist nutzungsbasiert pro Audio-Minute; in die tatsächliche Kalkulation müssen zusätzlich Keyterm Prompting, MT, TTS, Telefonie und eigener Orchestrator einfließen

Nova-3 ist damit der konservative, kontrollierbare STT-Anker: nicht unbedingt das absolut latenzärmste Modell, aber das robusteste für Qualität, Terminologie und reproduzierbare Tests.

**Begründung**

Nova 3 bietet einen umfangreichen Sprachenhorizont, und sehr zuverlässiges Erkennen und Transkribieren. Als solide Grundlage für den Beginn der Pipeline werden schon hier Folgefehler reduziert. Grundsätzlich erfüllt es die gewünschten Kriterien, auch wenn das Modell nicht das latenzärmste ist. Zur Entwicklung einer Teststruktur durch Robustheit für Qualität, Terminologie und Reproduzierbarkeit sehr gut geeignet. 

#### 2. Innovativer Kandidat: STT + Translation: Soniox stt-rt-v5 

**Info** 

Soniox stt-rt-v5 ist Sonioxs aktuelles Echtzeit-STT-Modell für Live-Audio und vereint Transkription, Spracherkennung, Translation und End-of-Turn-Erkennung in einer WebSocket-Verbindung. Es unterstützt über 60 Sprachen und mehr als 3.600 Übersetzungspaare; Translation beginnt bereits während des Sprechens und wird wortweise als Token-Stream zurückgegeben.

**Begründung** 

Soniox kann Transkript und Übersetzung mid-sentence streamen. Damit kann die Kaskaden-übliche Latenz gesenkt werden. 

DeepL kann hier als ergänzend oder als MT genutzt werden, sollte die Übersetzungsqualität nicht ausreichen. Soniox lässt sich auch als ausschließliche STT Komponente nutzen. 


### ii. MT: DeepL Translation API v3

**Info**

DeepL Translation API v3 ist  ein reiner Text-zu-Text-MT-Dienst. Zur Nutzung in Live-Übersetzung werden stabile Segmente an die REST-API weitergegeben, DeepL ist kein Streaming-MT-Dienst.

DeepL liefert besonders bei europäischen Sprachen und bei der Sprachkombination Deutsch–Englisch (DE–EN) sehr gute Ergebnisse. Französisch (FR), Spanisch (ES), Russisch (RU) und Türkisch (TR) werden vollständig für Textübersetzungen unterstützt. Die tatsächliche Übersetzungsqualität hängt jedoch von der jeweiligen Domäne, dem Gesprächsstil und der Verwendung eines Glossars ab. Vietnamesisch wird über das Next-Generation-Modell unterstützt. Aufgrund der jüngeren Sprachabdeckung sollte die Übersetzungsqualität gezielt mit Google Translate und Microsoft Azure Translator verglichen werden.

DeepL bietet Glossare zur einheitlichen Übersetzung von Fachbegriffen, Produktnamen und Eigennamen. Zusätzlich ermöglicht die Formality-Funktion die Steuerung des Formalitätsgrads, beispielsweise für deutsche Zieltexte mit der Wahl zwischen „Sie“ und „du“.

Es ist kommerziell, Cloud-basiert und nicht Open Source; die Pro-API löscht Texte laut DeepL unmittelbar nach der Übersetzung, während die Free-Variante andere Bedingungen und ein 500k-Zeichen-Monatslimit hat. 

**Begründung**

Bietet solide Übersetzungsleistungen, und dadurch Reduktion von Folgefehlern für die TTS. Verfügt über Anpassbarkeit über Glossare, sowie einfache Übersicht und schnelle Integration durch schlanken Aufbau. 


### iii. TTS: ElevenLabs Flash v2.5

**Info**

Flash v2.5 ist ElevenLabs’ schnelles TTS-Modell für Echtzeit-Anwendungen, unterstützt 32 Sprachen, und liefert ca. 75 ms Modell-Inferenz-Latenz; für Telefonie sind mu-law- und A-law-Ausgabe mit 8 kHz vorgesehen.

Es ist bewusst auf niedrige Latenz, Skalierung und Voice Agents optimiert. Flash v2.5 unterstützt bis zu 40.000 Zeichen pro Request.

Das Preismodell ist zeichenbasiert, etwa 0,04 USD pro 1.000 Zeichen für Flash/Turbo — deutlich günstiger als Multilingual v2 mit 0,08 USD pro 1.000 Zeichen. 

**Begründung**

Flash v2.5 liefert Streaming-Audio und unterstützt mit mu-law bzw. A-law auch telefonnah Audioformate.

Für die Ausgabe der gesprochenen Übersetzung wird ein schnelleres Modell gewählt, mit einer sehr niedrigen Latenz von rund 75 ms Modell-Inferenz. Gleichzeitig werden 32 Sprachen unterstützt und es passt so gut zu einer mehrsprachigen Echtzeit-Pipeline.

Accuracy ist hier anders wichtig, da bereits ein übersetztes Transkript vorliegt. Flashs fehlender Normalisierung von Zahle wird durch das Transkript entgegengewirkt. 


## e. Self-Hosted / On-Premise Lösung: Meta Seamless (Unified Model)

**Info**

Das Meta Seamless (Unified Model) vereint die Stärken der Meta-Familie in einem einzigen Modell: die hohe Übersetzungsqualität von SeamlessM4T v2, die geringe Latenz von SeamlessStreaming und die natürliche Stimmdynamik von SeamlessExpressive. Im Gegensatz zu kaskadierten Architekturen verarbeitet es Audio-Input direkt und generiert übersetztes Audio-Output, ohne dass separate ASR-, MT- oder TTS-Dienste orchestriert werden müssen. Das Modell nutzt Streaming-Architekturen (wie die Efficient Monotonic Multihead Attention, EMMA), um Übersetzungen bereits während des Sprechens zu generieren (Latenz ca. 2 Sekunden). Die Modellgewichte und der Code sind öffentlich über Hugging Face und GitHub verfügbar und können lokal auf eigener GPU-Hardware (z. B. NVIDIA T4 mit 16 GB VRAM) betrieben werden.

**Begründung**

**Grund 1 - Praktikable Umsetzung im Projektrahmen:**

Im Rahmen eines studentischen Projekts sind die zeitlichen Ressourcen für die reine Infrastruktur-Einrichtung begrenzt. Im Vergleich zu komplexen Enterprise-Architekturen wie NVIDIA NIM erfordert das Unified Model dank vorhandener Python-Skripte und Demo-Implementierungen einen deutlich geringeren initialen Integrationsaufwand. Dies ermöglicht es, den Fokus in Phase 3 auf die inhaltliche Evaluierung (Latenz und Übersetzungsqualität) zu legen, anstatt primär Infrastruktur-Orchestrierung zu betreiben.

**Grund 2 - Lizenzkonformität für die akademische Evaluierung:**

Die Lizenz CC-BY-NC 4.0 (Non-Commercial) ist für die universitäre Forschung und den Benchmark im Rahmen des Projekts ideal, da keine kommerziellen API-Kosten anfallen und die Veröffentlichung der Ergebnisse (Phase 4) unproblematisch ist.

**Grund 3 - Repräsentatives S2S-Modell für den Architekturvergleich:**

Unter den Self-Hosting-Optionen in der Longlist eignet sich das Unified Model am besten als Vertreter für eine durchgängige Speech-to-Speech-Architektur. Es kombiniert die Übersetzungsqualität von SeamlessM4T v2, die geringe Latenz von SeamlessStreaming und die Stimmdynamik von SeamlessExpressive in einem einzigen Modell. Deshalb haben wir uns für das Unified Model entschieden, anstatt die einzelnen Varianten separat zu betrachten. So lässt sich die im Projektsteckbrief geforderte Abwägung zwischen kaskadierter und durchgängiger Verarbeitung mit dem besten verfügbaren Open-Weight-Modell realistisch und aussagekräftig testen.

**Grund 4 - Lokale Datenverarbeitung und Datenschutz:**

Da das Modell auf eigener Hardware (z. B. einem Uni-Server oder einer EU-Cloud) betrieben wird, werden keine Audio- oder Textdaten an externe Drittanbieter übertragen. Dies gewährleistet eine vollständige Kontrolle über die verarbeiteten Daten. Gerade im Contact-Center-Umfeld ist dies ein zentrales Kriterium, um die Datenschutzanforderungen des Projekts ohne Kompromisse zu erfüllen.

**Bekannte Einschränkungen:**

- Keine native Laufzeit-Unterstützung für Glossare oder Vokabular-Boosting (Namen und Vertragsnummern können nicht per Prompt priorisiert werden).
- Das Modell benötigt zwingend 16-kHz-Wideband-Audio; klassisches Telefonie-Audio (8 kHz) muss vor der Verarbeitung softwareseitig resampled werden.
- Die CC-BY-NC-4.0-Lizenz schließt einen späteren kommerziellen Produktiveinsatz bei VIER ohne gesonderte Lizenzvereinbarung mit Meta aus (für die Phase-3-Evaluierung im Hochschulkontext jedoch irrelevant).


# 2. Welches Modell ist interessant, auch wenn es nicht in der Shortlist ist


## a. Microsoft Azure Speech Translation

- **Sprachübersetzung mit Audioausgabe**: Azure Speech kann gesprochene Sprache erkennen und Übersetzungsergebnisse bereitstellen; je nach Konfiguration ist auch synthetisierte Sprachausgabe möglich.
- **Echtzeitverarbeitung: **Die Speech-Translation-Funktionen sind für fortlaufende Sprachübersetzung ausgelegt und damit grundsätzlich für einen Echtzeit-Benchmark relevant.
- **Zwei mögliche Architekturen: **Man kann getrennte Dienste für Spracherkennung, Übersetzung und Sprachsynthese verbinden oder die integrierte Speech-Translation-Funktion verwenden.

  

**Warum ist Microsoft Azure in Shortlist nicht priorisiert ?**

- Für die begrenzte Shortlist wurde Azure dennoch nicht priorisiert. Mit AWS Transcribe + Translate + Polly und Google Cloud Speech-to-Text + Translation + Text-to-Speech sind bereits zwei vollständige Provider-Kaskaden vertreten. Ein dritter Anbieter würde den Implementierungs- und Testaufwand erhöhen, ohne bei Verwendung einer klassischen Kaskade einen grundsätzlich neuen Architekturtyp einzuführen. Außerdem wäre die integrierte Azure-Speech-Translation-API architektonisch nicht unmittelbar mit den separat aufgerufenen Kaskaden vergleichbar.


## b. Meta SeamlessStreaming

**Interessant:** Selbst betreibbares, simultanes S2S-Modell. Es ermöglicht Benchmarks von GPU-Verbrauch, Latenz und EU-kontrolliertem Self-Hosting.

**Nicht ausgewählt:** Die Modellgewichte stehen unter **CC BY-NC 4.0** und sind damit nicht allgemein kommerziell nutzbar. Zusätzlich wären eigene GPU-, Streaming- und Telefonieinfrastruktur nötig. Für den telefonienahen PoC wird GPT bevorzugt.


## c. Qwen LiveTranslate

**Interessant:** Integrierte Streaming-S2S-Übersetzung mit umfangreicher Sprachabdeckung und Hotwords für Fachbegriffe.

**Nicht ausgewählt:** Für die untersuchten Varianten ist keine EU-Bereitstellung nachgewiesen; Vertrags- und Benchmarkbedingungen sind noch offen. Qwen bleibt ein möglicher Nachrücker, falls andere Kandidaten bei der technischen Validierung ausscheiden.


## d. ElevenLab Eleven v3

**Eleven v3** ist ElevenLabs’ ausdrucksstärkstes TTS-Modell und unterstützt 74 Sprachen, darunter Deutsch, Englisch, Französisch, Spanisch, Russisch, Türkisch, Vietnamesisch, Arabisch, Hindi, Japanisch, Koreanisch und Chinesisch. Es eignet sich besonders für natürliche, emotionale und kontextsensitive Sprachausgabe sowie für mehrsprachige Dialoge mit mehreren Sprechern. Mit bis zu 5.000 Zeichen pro Request ist es gut für längere Übersetzungssegmente und hochwertige Audioausgabe geeignet. 

Interessant: wenn maximale Sprachabdeckung und natürliche Qualität wichtiger sind als minimale Latenz.


## **e. Deepgram Flux Multilingual**

**Flux** ist Deepgrams auf Voice Agents optimiertes Streaming-STT-Modell mit integrierter End-of-Turn-Erkennung, Interruption-/Barge-in-Behandlung und Code-Switching. Es unterstützt über das Multilingual-Modell zehn Sprachen, darunter Deutsch und Englisch, und ist für niedrige Latenz in Live-Gesprächen ausgelegt. Flux eignet sich besonders für Telefonie-Szenarien, in denen schnelle Reaktionen auf Sprecherwechsel und Unterbrechungen wichtiger sind als maximaler Funktionsumfang. 

Interessant:  um zu prüfen, ob der Geschwindigkeitsvorteil die möglichen Nachteile beim Smart Formatting und der Erkennungsrobustheit aufwiegt (Nova 3).


## f. Azure AI Translator

**Azure AI Translator** ist ein Cloud-MT-Dienst für Text-zu-Text-Übersetzung mit über 100 Sprachen und Dialekten. Er bietet Glossare, Custom Translator für domänenspezifische Terminologie und Stil sowie eine REST-Schnittstelle, die sich sauber zwischen STT und TTS integrieren lässt. Für Text Translation werden übermittelte Daten laut Microsoft nicht gespeichert; zusätzlich sind private Endpunkte und regionale Bereitstellung möglich. 

Interessant: wenn bereits eine Azure Struktur besteht, EU-/Enterprise-Anforderungen priorisiert werden, eigene Übersetzungsmodelle getestet werden sollen.


## g. Google Cloud Translation

**Google Cloud Translation** ist ein skalierbarer Cloud-MT-Dienst mit über 130 Sprachen, automatischer Spracherkennung und Unterstützung für Glossare sowie Custom Models. Die Advanced Edition (v3) bietet REST- und gRPC-Schnittstellen, Batch- und Dokumentübersetzung sowie adaptive bzw. LLM-basierte Übersetzungsvarianten. 

Interessant: wenn besonders breite Sprachabdeckung gewünscht ist und Terminologie über Glossare gesteuert werden soll.


## h. NVIDIA Speech NIM (Riva) Pipeline

NVIDIA bietet eine hochperformante, kaskadierte Self-Hosting-Lösung (ASR → NMT → TTS) mit exzellenter nativer Telefonie-Unterstützung (G.711 μ-law/A-law) und Funktionen wie Word Boosting und Custom Dictionaries.

**Interessant:** Die Lösung dient als technische Referenz für professionelle On-Premise-Systeme. Sie zeigt, welche maximale Leistung in Bezug auf Latenz und die korrekte Wiedergabe von Fachbegriffen mit lokaler Hardware überhaupt erreichbar ist.


# 3. Wer hat es nicht geschafft und warum



**Meta SeamlessM4T v2**

- **Nicht ausgewählt**, weil das untersuchte Basismodell auf abgeschlossene Audioabschnitte ausgerichtet ist und das Muss-Kriterium der simultanen Streaming-Übersetzung nicht erfüllt. Für diesen Ansatz ist Meta SeamlessStreaming die passendere Variante; hinzu kommen NonCommercial-Lizenz und eigener Infrastrukturaufwand.


**Gladia Solaria-1** 

- wurde nicht als Haupt-STT gewählt, weil sein größter Vorteil — fest integrierte Speech-to-Text-Translation — die STT- und MT-Schritte in einem Dienst vereint und damit die separate Fehleranalyse erschwert. Für die Multiprovider-Kaskade ist eine klar trennbare Architektur wichtiger; Solaria-1 bleibt daher ein interessanter Benchmark-Kandidat für Live-Captioning und Textübersetzung. 


**ElevenLabs Scribe v2 Realtime** 

- wurde nicht als Haupt-STT gewählt, weil Deepgram Nova-3 bzw. Soniox `stt-rt-v5` für Live-Telefonie derzeit die passenderen Schwerpunkte bieten: Nova-3 punktet mit Transkriptionsqualität, Smart Formatting und Entity Detection, Soniox mit integrierter Echtzeit-Translation und Turn Handling. Scribe bleibt ein starker Vergleichskandidat, insbesondere wegen 90+ Sprachen, Word-Timestamps und Keyterm Prompting.


**Deepgram Aura-2** 

- wurde nicht als Haupt-TTS gewählt, weil ElevenLabs Flash v2.5 eine niedrigere Latenz und eine breitere Sprachabdeckung bietet. Aura-2 bleibt dennoch eine starke Alternative, insbesondere wenn Deepgram als durchgängigen Anbieter genutzt werden, deutsche und englische Ausgabe mit IPA-Aussprachesteuerung getestet oder später Self-Hosting priorisiert werden soll.


**Deepgram (Self-Hosted Nova-3 + Aura-2)**

- Für ein rein lokales Self-Hosting-Szenario kam Deepgram nicht in die engere Wahl. Laut Dokumentation benötigt auch die selbst gehostete Version eine ständige Internetverbindung zum Lizenzserver des Anbieters, was eine vollständig isolierte lokale Umgebung unmöglich macht. Hinzu kommt, dass Deepgram im Self-Hosting keine eigene Übersetzungskomponente (MT) bereitstellt. Um eine vollständige Pipeline zu realisieren, müsste daher ein externes Übersetzungsmodell integriert werden, was den technischen Aufwand erhöht und die Kontrolle über die Daten wieder einschränkt.


**NVIDIA Speech NIM**

- wurde nicht als primäres Self-Hosting-Modell gewählt. Die Einrichtung erfordert das Zusammenspiel mehrerer Microservices (z. B. via Docker oder Kubernetes) und einen hohen Bedarf an Grafikspeicher (VRAM). Zudem schränken die Lizenzbedingungen die Veröffentlichung von Benchmark-Ergebnissen ein. Dieser technische und administrative Aufwand ist für den zeitlichen Rahmen eines studentischen Projekts zu hoch, da der Fokus auf der eigentlichen Evaluierung von Latenz und Übersetzungsqualität liegen soll.


**Speechmatics Realtime Translation + TTS**

- weil die Realtime-Übersetzung stark auf Englisch ausgerichtet ist und direkte Übersetzungen mehrerer Sprachen nach Deutsch nicht vollständig unterstützt werden
- eigene TTS-Lösung unterstützt derzeit nicht mehrsprachige deutsche Sprachausgabe, sodass für eine vollständige Speech-to-Speech-Pipeline zusätzliche externe Übersetzungs- bzw. TTS-Komponenten notwendig wären
