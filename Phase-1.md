# Vorgehen zur Modellrecherche und \-auswahl

Entscheiden im Meeting am: 21.10.2026

Stand: 21.10.2026


**Detailrecherche zu den Modellen:** 

Ein Dokument als Source of Truth und Dokumentation unserer Recherche. Die 10 Auswahlkriterien sollten hier je Modell mit Informationen aus guten **Quellen** belegt sein. Am besten sind Auszüge aus der **Dokumentation** der Anbieter mit** Link und Abrufdatum.** Hier gerne auch sehr ins Detail gehen. 


**Longlist Matrix zu den Modellen:**

Kurze Informationen zu den Auswahlkriterien je Modell. Dient zur schnellen Übersicht, sodass man nicht immer die Detaildokumentation durchlesen muss. 


**Kategorien für Auswahlkriterien:**

**Muss-Kriterien:**

- Muss-Sprachen: Deutsch, Englisch + min. 4 Testsprachen ( Viet, russ, türk, franz, sp)
- Streaming möglich
- Bidirektionalität
- Telefonie-/Audio-Kompatibilität

**Präferenz:**

- \+ Sprachen: Bengalisch, Bulgarisch, Polnisch, Arabisch
- Produktreife: GA
- Verarbeitungsort / Datenregion: EU
- Benchmark Nutzbarkeit Lizenz
- Terminologie-/Kontextanpassung
- Preismodell

**Einordnung:**

- Technische Evaluierbarkeit


**Auswahl für Shortlist:**

Wir wählen mindestens 4 Speech to Speech Modelle, 3 kaskadierende, von den kaskadierenden mindestens 1 integrierte (siehe 2.) und mindestens 1 Multi-Provider (siehe 5.). 1 von den 7 sollte/könnte self-hosted sein.

Die Modelle werden mithilfe der Kriterien miteinander verglichen.


**Shortlist Matrix:**

Eine fertige Liste der Modelle erstellen.



# Kernkriterien für die Auswahl

Eignung für Live Translation= Ist die Lösung grundsätzlich für laufende Sprachübersetzung in einem Telefongespräch geeignet und nicht nur für Batch-Verarbeitung, reine Transkription oder reine Textübersetzung?

Architektur= Ist die Lösung eine kaskadierte Pipeline oder ein direktes Speech-to-Speech-Modell? Beide Architekturen sollen berücksichtigt und klar gekennzeichnet werden. Eine bestimmte Quote ist nicht nötig.

Realtime-/Streaming-Fähigkeit = Kann Audio bereits während des Gesprächs fortlaufend verarbeitet werden? Das ist Voraussetzung für einen realistischen Live-Use-Case.

Sprachunterstützung und Bidirektionalität= Deutsch und Englisch müssen auf jeden Fall berücksichtigt werden. Weitere Sprachen sind insbesondere Bulgarisch, Polnisch, Französisch, Italienisch und Spanisch. Zusätzlich können Sprachen aufgenommen werden, die Teammitglieder selbst sprechen, weil dadurch valide Tests leichter möglich sind.

Telefonie-/Audio-Kompatibilität= Kann die Lösung mit telefonietypischem Audio umgehen, z. B. niedrigerer Audioqualität, Telefon-Codecs oder entsprechenden Sampling-Raten?

Technische Evaluierbarkeit= Kann die Lösung im Projekt praktisch getestet werden, z. B. über API oder Self-hosting? Ein fehlender API-Key ist nicht automatisch Ausschlussgrund, solange ein Zugang beschafft werden kann.

Produktreife / Entwicklungsstatus= GA, Preview, Beta oder Research. Preview-/Beta-Modelle sind ausdrücklich erwünscht und sollen nicht ausgeschlossen, sondern klar gekennzeichnet werden.

Verarbeitungsort / Datenregion= EU-Verarbeitung wird bevorzugt, Deutschland wäre ideal. Modelle außerhalb der EU dürfen dennoch aufgenommen werden, wenn sie technisch interessant sind; die Abweichung muss sichtbar markiert werden.

Lizenz und kommerzielle Nutzbarkeit= Gibt es Einschränkungen für kommerzielle Nutzung, Self-hosting, Evaluation oder Veröffentlichung von Benchmark-Ergebnissen?

Terminologie-/Kontextanpassung= Kann das Modell mit Glossaren, Vocabulary Boosting, Kontext oder ähnlichen Mechanismen auf schwierige Begriffe, Namen, Vertragsnummern und Produktbezeichnungen vorbereitet werden?


# Detailrecherche
[Google Cloud Speech-to-Text + Translation + Text-to-Speech.pdf](https://github.com/user-attachments/files/34226361/TD-Google.Cloud.Speech-to-Text.%2B.Translation.%2B.Text-to-Speech-311026-212529.pdf)
