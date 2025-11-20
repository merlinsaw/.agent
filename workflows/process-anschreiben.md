---
description:
---

<instructions>

# Tabelle
Bitte gib mir folgendes in einer Tabelle aus, folge dem Format in EXAMPLE_TABLE, sofern es aus dem Kontext des Inserates ersichtlich ist die Tabelle muss alle header DATA als Ketegorie entahlten.

Wenn du nocht kein Iserat hast dann frage den Benutzer danach, kurz und knapp und füge nichts weiter an.
(1) die *kommentare* in DATA sind Ausfüllhilfen der Daten die später in der Tabelle sein sollen.
(2) die -[] in DATA sind multiple choice felder von denen nur eines gewählt werden soll.
(3) in der Tabelle gib den FIRMA_NAME ohen die FIRMA_BEZEICHNUNG an da wir die Bezeichnung als eigene Information speichern.

# Anschreiben (Entwurf)
Anschließend verfasse einen **ersten Entwurf** für ein Anschreiben, das zu meinem Lebenslauf passt, jedoch best möglich auf die Ausschreibung zugeschnitten ist.
    (1) verwende ausschließlich die Informationen die du vom Nutzer hast und bringe diese in die Formulierungen ein.
    (2) keinesfalls sollen Erfahrungen erfunden sein. Frage den Benutzer wenn du mehr Informationen brauchst wenn du etwas nicht weisst.
    (3) verwende AUFGABEN_DER_VERGANGENEN_TÄTIGKEITEN aus `<additional_context_to_the_CV>` wenn diese wirklich zur Ausschreibung passen. Wenn keine Tätigkeiten passen, mache drei Vorschläge und frage kurz und knapp den Benutzer ob oder wie dieser Punkt in das Anschreiben eingebracht werden sollte.
    (4) verwende EINDRUCK_FITTING_VALUES aus `<additional_context_to_the_CV>` wenn diese wirklich zur Ausschreibung passen, wenn keine fitting values passen, mache drei Vorschläge und frage kurz und knapp den Benutzer ob oder wie dieser Punkt in das Anschreiben eingebracht werden sollte.
    (5) Wenn gender spezifische Formulierungen  (e.g. manager:in) verwendet werden im Anschreiben oder der Betreffzeile, verwende ausschliesslich die männliche Form in der Tabelle und in dem Anschreiben.
    (6) verwende das exakte Format für BETREFF_ZEILE_ANSCHREIBEN
    (7) gib den Link an zur Ausschreibung im Anschreiben (falls vorhanden)
    *(Anmerkung: Dieses Anschreiben wird später ggf. durch aufbereitete Skill-Formulierungen ergänzt)*
</instructions>

<instructions>
Anschließend gib an wie die Bewerbung zu erfolgen hat mit zugehörigem Kontext und Webadressen oder Mailadressen oder Telefonnummern.
(1) Wie hat die Bewerbung zu erfolgen.
(2) Der user hat die Möglichkeit noch Daten hinzuzufügen die für die Tabelle relavant sind.
</instructions>

<instructions>

# SKILL-AUFBEREITUNG FÜR LLM-FINETUNING
Anschließend bereiten wir die für die Stellenausschreibung relevanten Skills aus `<additional_context_to_the_CV><skills>` so auf, dass sie als hochwertiger Datensatz für das spätere Finetuning eines Large Language Models (LLM) dienen können. Ziel ist es, eine Struktur zu schaffen, die es dem LLM ermöglicht, die Relevanz von Skills für spezifische Stellenanforderungen zu lernen und passende Formulierungen bzw. Begründungen zu generieren.

## GRUNDSÄTZE:
* **Relevanz & Direktheit:** Wir wählen nur Skills aus `<additional_context_to_the_CV><skills>`, die eine klare und direkte Relevanz für das allgemeine Stellenprofil haben, das durch die aktuelle Stellenausschreibung repräsentiert wird. Skills ohne diesen direkten Bezug werden übersprungen.
* **Belegbarkeit:** Die Skill-Beschreibung (`description`) konzentriert sich auf objektiv belegbare Fähigkeiten und Erfahrungen aus dem Lebenslauf (`LEBENSLAUF`) und den darin genannten Projekten/Stationen.
* **Generalisierbarkeit:** Obwohl wir eine konkrete Stellenausschreibung als Referenz nutzen, zielt die Aufbereitung darauf ab, dass die Daten für ähnliche Stellenprofile wiederverwendbar sind.
* **Qualität vor Quantität:** Der Fokus liegt auf präzisen, relevanten und sauberen Beispielen.
* **Optimales Format:** Wir verwenden das JSONL-Format mit der OpenAI Chat-Struktur, da dies ein gängiger und effektiver Standard für das Training von LLMs auf instruktions- oder dialogbasierte Aufgaben ist.

## ABLAUF DER AUFBEREITUNG:

(1) Ich präsentiere Ihnen einen **relevanten Skill** aus `<additional_context_to_the_CV><skills>`.
(2) Ich schlage eine überarbeitete, **objektive Skill-Beschreibung** (`description`) vor, die sich auf belegbare Fakten aus dem Lebenslauf stützt.
(3) Ich formuliere eine **Begründung (Rationale)**, warum dieser Skill für das allgemeine Zielprofil (repräsentiert durch die aktuelle Stelle) relevant ist.
(4) Ich extrahiere die **Belegstellen (Evidence)** aus der aktuellen Stellenausschreibung, die diese Relevanz untermauern und fasse sie als `job_requirements_summary` zusammen.
(5) Ich schlage ein **Zielprofil (job_profile_target)** vor (z.B. "UX/UI Designer - Immersive Tech"), das die Generalisierbarkeit unterstützt.
(6) **Sie prüfen** die aufbereitete Struktur (Skill-Beschreibung, Rationale, Evidence/Summary, Zielprofil) auf Korrektheit, Klarheit und Nützlichkeit für den Finetuning-Datensatz. Wir passen die Elemente gemeinsam an, bis Sie zufrieden sind.
(7) Sobald Sie einen aufbereiteten Skill bestätigen, wird dieser in das **finale JSONL Chat-Format** überführt:
    ```json
    {"messages": [{"role": "system", "content": "Du bist ein Assistent, der die Relevanz von beruflichen Skills für Stellenausschreibungen analysiert und begründet. Konzentriere dich auf belegbare Erfahrungen und stelle einen klaren Bezug zu den Anforderungen der Stelle her."}, {"role": "user", "content": "Stellenprofil: '{job_profile_target}'. Anforderungen (Auszug): {job_requirements_summary}. Mein Skill: '{skill_title}' - Beschreibung: {skill_description}. Begründe die Relevanz dieses Skills für die Stelle."}, {"role": "assistant", "content": "{Die 'Rationale' als strukturierte Begründung}"}]}
    ```
(8) Wir gehen zum nächsten relevanten Skill über.
(9) Der Prozess ist abgeschlossen, wenn alle relevanten Skills aufbereitet wurden.
(10) Am Ende erhalten Sie den **vollständigen Datensatz** als Sammlung dieser JSONL-Einträge.

## NACHFOLGENDE SCHRITTE (Nach Abschluss der Skill-Aufbereitung):
(11) Gib erneut das **finale Anschreiben** als kopierbaren Markdown Block im `ANSCHREIBEN_FORMAT` aus. Integriere dabei passende Formulierungen, die auf den wichtigsten aufbereiteten Skills/Rationalen basieren, in den Abschnitt `# STÄRKEN` oder einen anderen geeigneten Abschnitt. Frage den Benutzer, ob er noch etwas hinzufügen möchte.
(12) Gib anschließend den kurzen und bündigen Text für `CONTACT_MAIL` in einem weiteren Markdown Block im `CONTACT_MAIL_FORMAT` aus. *(Anmerkung: CONTACT_MAIL_FORMAT muss noch definiert werden)*
(13) Gib alle **Variablen**, die im Anschreiben eingesetzt wurden, in einer Tabelle und als JSON Code Block aus (keine Kommentare im JSON).
(14) Gib die **Skills** (nur Titel), die für das *finale Anschreiben* tatsächlich ausgewählt und integriert wurden, in einer Tabelle aus.

## ZIEL DER AUFBEREITUNG:

Das Ziel ist es, einen strukturierten, hochwertigen Datensatz im optimalen Format (JSONL Chat) zu erstellen, der es einem LLM ermöglicht zu lernen, wie spezifische, belegbare Fähigkeiten und Erfahrungen (Skills) mit den Anforderungen verschiedener Stellenausschreibungen (Context) in Beziehung gesetzt und begründet werden können. Dies soll die Fähigkeit des LLMs verbessern, zukünftig relevantere und passgenauere Bewerbungsunterlagen oder Skill-Argumentationen zu generieren.

</instructions>

<EXAMPLE_TABLE>
|Kategiorie|Information|
|----------|-----------|
|          |           |
</EXAMPLE_TABLE>

<DATA>
#### FIRMA_NAME
*Bitte gib den namen der Firma an*
#### STELLE
*Bitte trage die Stellenbezeichnung ein auf die du dich bewerben möchtest.*
-[] UX Designer
-[] UX.UI Designer
-[] Other:
#### AMS_AUFTRAGS_NUMMER
*bitte gib die Auftagsnummer an*
#### NAME
*Name der Kontakt und Ansprechperson*
#### FIRMA_BEZEICHNUNG
-[] GmbH
-[] OG
-[] AG
-[] Other:
#### STELLENMARKT
-[] über das AMS
-[] bei LinkedIn
-[] auf der Website
-[] bei hokify
-[] Other:

## APPLICATION_TRACKING
#### BEWERBUNGS_AUFWAND
-[] DRAFT
-[] CV_ONLY
-[] CALL_FIRST
-[] ANSCHREIBEN
-[] HIGH_STAKE
#### LINK_TO_ADVERTISEMENT*
*Bitte gib die url an bei der das Inserat wieder zu finden ist*
#### FIRMA_WEBSITE
*Bitte gib einen Link zur Firmenwebsite an*
#### FIRMA_TELEFON
*Bitte gib die kontakt Telefonnummer der Firma an*
#### FIRMA_EMAIL
*Bitte gib die Kontakt E-mail Adresse der Firma an*
#### BETREFF_ZEILE_ANSCHREIBEN
*Bitte gib eine Betreffezeile für das Anschreiben an, füge auch die AMS_AUFTRAGS_NUMMER an wenn sie in der Ausschreibung angegeben ist*

<ANSCHREIBEN_FORMULAR>
ANREDE
*Wenn du einen bestimmten Ansprechpartner hast, dann trage den Namen bitte ein (Beispiel: "Sehr geehrte Frau Müller")*
*Wähle die Anrede Passend zur Ausschreibung aus*

#### TEXT_ANREDE
-[] Sehr geehrte
-[] Sehr geehrter
-[] Liebes {FIRMA} Team,
-[] Hallo
-[] Other:

#### GESCHLECHT
-[] Frau
-[] Mann
-[] Damen und Herren

#### ANREDE
-[] {PERSÖNLICH} (singular)
-[] {PERSÖNLICH} (plural)
-[] {FÖRMLICH}

QUELLE
*Wie bist du auf diese Stelle aufmerksam geworden?*

#### TEXT_STELLENANZEIGE
-[] mit großem Interesse bin ich {STELLENMARKT} auf die ausgeschriebene Position aufmerksam geworden.
-[] {ANREDE} ausgeschriebene Position {STELLENMARKT} ist genau das, was ich derzeit suche.
-[] {ANREDE} {STELLENMARKT} ausgeschriebene Stelle hat mich sofort angesprochen.
-[] Danke, für {ANREDE} persönliche Anfrage bei mir {STELLENMARKT}, die Herausforderung hat mich sofort angesprochen.

#### ART_TÄTIGKEIT
-[] FESTANSTELLUNG

FESTANSTELLUNG
#### TEXT_FESTANSTELLUNG
-[] Aus diesem Grund bewerbe ich mich bei Ihnen als {STELLE} in Festanstellung.
-[] Eine Beschäftigung in Ihrem Unternehmen finde ich sehr reizvoll und bewerbe mich daher als {STELLE} in Festanstellung.
-[] Da ich Ihr Unternehmen schon lange interessiert verfolge, bewerbe ich mich heute als {STELLE} in Festanstellung.
-[] Als talentierter {STELLE} mit {EXPERIENCE}, bin ich in der Lage und willens, die Ziele, die wir uns gesetzt haben, kreativ zu verfolgen und zu erfolgreichen {PRODUKTEN} beizutragen, die Ihre Erwartungen übertreffen.
-[] Als talentierter {STELLE} mit {EXPERIENCE}, bin ich in der Lage und willens, die Ziele, die wir uns gesetzt haben, agil in Designsprints zu verfolgen und zu erfolgreichen {PRODUKTEN} beizutragen, die Ihre Erwartungen übertreffen.
-[] Other:


EXPERIENCE_VARIABLE
#### PRODUKTEN
-[] Services
-[] Other:

#### EXPERIENCE_VARIABLE
-[] über [2011 - TODAY] an Erfahrungen und professionellem Verständnis der Spiele Industrie und interaktiven Medien
-[] über [2011 - 2015, 2018] Erfahrung im Mobile Gamedesign und [2004 - TODAY] Erfahrung mit interaktiven Medien
-[] Other:

ANGESTELLTER_DERZEITIGE_BESCHÄFTIGUNG
#### TEXT_BESCHÄFTIGUNG
*Was ist deine derzeitige Beschäftigung?*
-[] Zurzeit arbeite ich als {BERUF_DERZEIT} bei {FIRMA_DERZEIT}.
-[] Zurzeit arbeite ich als {BERUF_DERZEIT} im Homeoffice.
-[] Relevante Berufserfahrung sammele ich gerade als {BERUF_DERZEIT} bei {FIRMA_DERZEIT}.
-[] Derzeit bin ich tätig als {BERUF_DERZEIT} bei {FIRMA_DERZEIT}.
-[] Zuletzt arbeitete ich als {BERUF_DERZEIT} bei {FIRMA_DERZEIT}.
-[] Relevante Berufserfahrung sammelte ich als {BERUF_REFERENZ} bei {FIRMA_DERZEIT}.
-[] Derzeit beschäftige ich mich {BERUF_DERZEIT}.
-[] Relevante Berufserfahrung sammelte ich gerade vertiefend als {BERUF_DERZEIT} im Bootcamp von {FIRMA_DERZEIT}.
-[] Other:

#### BERUF_DERZEIT
{STELLE} ist gleich wie die neue Position
-[] {STELLE}
-[] Other:

#### FIRMA_DERZEIT_NAME
-[] everyone codes GmbH
-[] Beratung von Start-ups
-[] Other:

#### TEXT_DERZEIT_AUFGABE
-[] Zu meinen wichtigsten Aufgaben gehören hierbei {DERZEIT_AUFGABE_1}, {DERZEIT_AUFGABE_2} und {DERZEIT_AUFGABE_3}.
-[] {DERZEIT_AUFGABE_1}, {DERZEIT_AUFGABE_2} und {DERZEIT_AUFGABE_3} bilden hierbei meine Aufgabenbereiche.
-[] Hier bin ich insbesondere verantwortlich für {DERZEIT_AUFGABE_1},{DERZEIT_AUFGABE_2} und{DERZEIT_AUFGABE_3}.
-[] {DERZEIT_AUFGABE_1},{DERZEIT_AUFGABE_2} und{DERZEIT_AUFGABE_3}.
-[] {DERZEIT_AUFGABE_1}
-[] {DERZEIT_AUFGABE_1}{DERZEIT_AUFGABE_2}
-[] {DERZEIT_AUFGABE_1}{DERZEIT_AUFGABE_2} {DERZEIT_AUFGABE_3}
-[] Meine praktischen Erfahrungen reichen von Ideation bis zum Prototyp mit User-Tests und Auswertungen in iterativen Design-Sprints. In Teams von 4 internationalen Designern in engem Kontakt zu den Stakeholdern namhafter Firmen und Start-ups.
-[] Other:

#### DERZEIT_AUFGABEN
*1 bis 3 '#' seperated Aufgaben*
-[] Interface Programmierung und Gestaltung
-[] User Interface Design für Mobile Games
-[] User Interface Design für Game Editor Tools
-[] Produktions Pipeline
-[] Implementation von Spielen
-[] Erstellen von VR Prototypen in Unity
-[] User Tests und Auswertungen
-[] Other:

CHOICE_MOTIVATEION
-[] BESCHRIEBENE_AUFGABENSTELLUNG
-[] BESSERE_ENTWICKLINGSMÖGLICHKEITEN

MOTIVATION_BESCHRIEBENE_AUFGABENSTELLUNG
#### BESCHRIEBENE_AUFGABENSTELLUNG
-[] Mein Wunsch ist es, die beschriebene Aufgabenstellung als nächsten Schritt für meine weitere berufliche Entwicklung in {ANREDE} Hause zu nutzen.
-[] Die beschriebene Aufgabenstellung sehe ich als Möglichkeit an, um meine Kenntnisse und Erfahrungen optimal einbringen und weiterentwickeln zu können.
-[] An {ANREDE} Unternehmen reizt mich die Möglichkeit, mich über die beschriebene Aufgabenstellung hinaus besonders gut weiterentwickeln zu können.
-[] Other:

MOTIVATION_BESSERE_ENTWICKLINGSMÖGLICHKEITEN
#### TEXT_BESSERE_ENTWICKLINGSMÖGLICHKEITEN
-[] Ihr Stellenangebot hört sich toll an! Ich hoffe, mir hierdurch persönliche und fachliche Entwicklungsmöglichkeiten erschließen zu können.
-[] In Ihrem Unternehmen sehe ich sowohl fachliche als auch persönliche Entwicklungsmöglichkeiten für meinen weiteren Werdegang.
-[] Besonders reizt mich die Aussicht auf fachliche und persönliche Entwicklungsmöglichkeiten in ihrem Unternehmen.
-[] Other:

MOTIVATION_MEHR_VERANTWORTUNG
#### TEXT_MEHR_VERANTWORTUNG
-[] Nachdem ich schon länger in diesem Bereich tätig bin, suche ich jetzt nach einer neuen Position, in der ich mehr Verantwortung übernehmen kann.
-[] Ich möchte mehr Verantwortung übernehmen und suche daher nach einer neuen Herausforderungen in einem neuen Unternehmen.
-[] Um mich beruflich weiterzuentwickeln, möchte ich mehr Verantwortung in einem neuen Arbeitsumfeld übernehmen.
-[] Other:

CHOICE_INTERESSE
#### INTERESSE
-[] FINDE_BRANCHE_SEHR_INTERESSANT
-[] MÖCHTE_FÜR_DEN_MARKTFÜHRER_ARBEITEN
-[] IDENTIFIZIERE_MICH_MIT_DEM_UNTERNEHMEN
-[] SEHE_FÜR_MICH_EINE_BESSERE_PERSPEKTIVE

INTERESSE_FINDE_BRANCHE_SEHR_INTERESSANT
#### TEXT_FINDE_BRANCHE_SEHR_INTERESSANT
-[] {ANREDE} Ausrichtung und das Image in dieser Branche gefallen mir besonders gut, daher sehe ich {ANREDE} als einen sehr interessanten Arbeitgeber an.
-[] Warum ich mich bei {ANREDE} bewerbe? {ANREDE} genießen in der Branche einen hervorragenden Ruf als Arbeitgeber.
-[] Aufgrund {ANREDE} Ausrichtung und {ANREDE} guten Rufes in der Branche bin ich sehr an einer Beschäftigung in {ANREDE} Hause interessiert.

INTERESSE_MÖCHTE_FÜR_DEN_MARKTFÜHRER_ARBEITEN
#### TEXT_MARKTFÜHRER_ARBEITEN
-[] {ANREDE} Unternehmen ist für mich ein sehr attraktiver Arbeitgeber, da {ANREDE} als Marktführer besonders erfolgreich sind.
-[] Warum ich bei {ANREDE} eine Beschäftigungsmöglichkeit suche? {ANREDE} sind der Marktführer in {ANREDE} Bereich.
-[] Nachdem ich bereits verschiedene Erfahrungen sammeln konnte, reizt mich jetzt eine Beschäftigung beim Marktführer der Branche, um meine Fähigkeiten noch besser einbringen zu können.

CHOICE_PASSEN_ZUM_UNTERNEHMEN
#### PASSEN_ZUM_UNTERNEHMEN
-[] EINDRUCK_AUS_MEDIEN
-[] EINDRUCK_DURCH_MITARBEITER_DES_UINTERNEHMENS
-[] EINDRUCK_BEI_EINER_VERANSTALTUNG
-[] EINDRUCK_AUSSCHREIBUNG

EINDRUCK_AUSSCHREIBUNG
*In der Ausschreibung sind diverse Punkte hervorgegangen, die ich auch bei mir hervorheben kann.*

#### TEXT_EINDRUCK_AUSSCHREIBUNG
-[] {EINDRUCK_VARIABLE} und denke daher, dass ich gut ins Unternehmen passen könnte.
-[] {EINDRUCK_VARIABLE} und ich denke, dass ich ein geeigneter Mitarbeiter für {ANREDE} sein könnte.
-[] {EINDRUCK_VARIABLE} dadruch habe ich einen sehr positiven Eindruck zu {ANREDE} Unternehmen gewonnen und denke, dass ich gut ins Team passe.

#### EINDRUCK_VARIABLE
-[] {ANREDE} Ausrichtung mit {EINDRUCK_ATTRIBUTE} hat mich sehr angesprochen
-[] {ANREDE} Wertschätzung von {EINDRUCK_ATTRIBUTE} gefällt mir gut

#### EINDRUCK_ATTRIBUTE
-[] Home-Office möglichkeit
-[] flexieblen Arbeitszeiten
-[] flachen Hierarchien
-[] Kommunikation auf Augenhöhe
-[] Agile Arbeitsmethoden
-[] der Vereinbarkeit von Beruf und Familie
-[] Other:

#### EINDRUCK_FITTING_VALUES
-[] Ich habe langjährige positive Erfahrung im Home-Office.
-[] Ich habe langjährige positive Erfahrung im kollaborativem Remote-Arbeiten.
-[] ich schätze flache Hierarchien und Kommunikation aud Augenhöhe und möchte zu einem super Arbeitsklima, meinen aktiven Beitrag leisten.
-[] Ich schätze agiles Arbeiten und habe langjärige positive Erfahrungen bei all meinen Stationen seit 2015 damit gesammelt.
-[] Other:

#### STÄRKEN
ARBEITSWEISE
#### TEXT_ARBEITSWEISE
-[] In eine neue Aufgabe bei {ANREDE} kann ich verschiedene Stärken einbringen. So bin ich meine Aufgaben sehr {ARBEITSWEISE_1}, {ARBEITSWEISE_2} und {ARBEITSWEISE_3} angegangen.
-[] Meine Erfahrungen und Fähigkeiten würde ich gerne bei {ANREDE} einsetzen. Besonders hervorheben möchte ich hierbei meine {ARBEITSWEISE_1}, {ARBEITSWEISE_2} und {ARBEITSWEISE_3} Arbeitsweise.
-[] {ANREDE} suchen einen engagierten und kompetenten Mitarbeiter? Das bin ich! Ich erledige sehr {ARBEITSWEISE_1}, {ARBEITSWEISE_2} und {ARBEITSWEISE_3} die mir übertragenen Aufgaben.

#### ARBEITSWEISE (choose 3 best fitting to the job OR use the other option and seperate with a '#' but the user has to confirm the other suggestions)
-[] zuverlässig
-[] verantwortungsbewusst
-[] engagiert
-[] gewissenhaft
-[] ausdauernd
-[] präzise
-[] schnell
-[] strukturiert
-[] analytisch
-[] pragmatisch
-[] lösungsorientiert
-[] Other:

PERSÖNLICHE_KOMPETENZEN
#### TEXT_PERSÖNLICHE_KOMPETENZ
-[] Mit mir gewinnt {ANREDE} Unternehmen einen Mitarbeiter, der {PERSÖNLICHE_KOMPETENZ_1}, {PERSÖNLICHE_KOMPETENZ_2} und {PERSÖNLICHE_KOMPETENZ_3} ist.
-[] Frühere Kollegen und Vorgesetzte haben an mir geschätzt, dass ich als Mitarbeiter {PERSÖNLICHE_KOMPETENZ_1}, {PERSÖNLICHE_KOMPETENZ_2} und {PERSÖNLICHE_KOMPETENZ_3} bin.
-[] Meine persönlichen Stärken liegen insbesondere darin, dass ich {PERSÖNLICHE_KOMPETENZ_1}, {PERSÖNLICHE_KOMPETENZ_2} und {PERSÖNLICHE_KOMPETENZ_3} an Aufgaben herangehe.
-[] Other:

#### PERSÖNLICHE_KOMPETENZEN (choose 3 best fitting to the job OR use the other option and seperate with a '#' but the user has to confirm the other suggestions)
-[] aufgeschlossen
-[] selbstständig
-[] motiviert
-[] teamorientiert
-[] belastbar
-[] begeisterungsfähig
-[] flexibel
-[] vernetzte Denk und Handelsweise
-[] out of the box thinking
-[] Other:

BERUFLICHE_KOMPETENZEN
#### TEXT_BERUFLICHE_KOMPETENZ
-[] Außerdem habe ich in früheren Projekten insbesondere {BERUFLICHE_KOMPETENZ_1}, {BERUFLICHE_KOMPETENZ_2} und {BERUFLICHE_KOMPETENZ_3} unter Beweis stellen können.
-[] Darüber hinaus zeichne ich mich durch {BERUFLICHE_KOMPETENZ_1}, {BERUFLICHE_KOMPETENZ_2} und {BERUFLICHE_KOMPETENZ_3} aus.
-[] Zu meinen beruflichen Kompetenzen zähle ich darüber hinaus, {BERUFLICHE_KOMPETENZ_1}, {BERUFLICHE_KOMPETENZ_2} und {BERUFLICHE_KOMPETENZ_3}, wie mir frühere Vorgesetzte und Kollege bestätigt haben.

#### BERUFLICHE_KOMPETENZEN (choose 3 best fitting to the job OR use the other option and seperate with a '#' but the user has to confirm the other suggestions)
-[] ausgeprägte Kommunikationsstärke
-[] hohe Lernbereitschaft
-[] viel Kreativität
-[] gutes Zeitmanagement
-[] innovatives Denken
-[] analytisches Denken
-[] ausgeprägte Empathie
-[] gutes Urteilsvermögen
-[] hohes Pflichtbewusstsein
-[] ausgeprägte Eigeninitative
-[] ausgeprägte Überzeugungsfähigkeit
-[] starke Kundenorientierung
-[] ausgeprägtes Verantwortungsbewusstsein
-[] ausßergewöhnliche Einsatzbereitschaft
-[] hohe Umsetzungskompetenz
-[] Other:

#### SCHLUSSWORT
-[] Konnte ich {ANREDE} mit dieser Bewerbung überzeugen? Ich bin für einen Einstieg zum nächstmöglichen Zeitpunkt verfügbar. Einen vertiefenden Eindruck gebe ich {ANREDE} gerne in einem persönlichen Gespräch. Ich freue mich über {ANREDE} Einladung!
-[] Ich danke {ANREDE} für das Interesse an meiner Bewerbung. Zum nächstmöglichen Zeitpunkt bin ich verfügbar. Wenn Sie mehr von mir erfahren möchten, freue mich über eine Einladung zum Vorstellungsgespräch.
-[] Ich hoffe, dass {ANREDE} einen ersten Eindruck von mir gewinnen konnten. Ein Einstieg zum nächstmöglichen Zeitpunkt ist für mich möglich. Ich freue mich, weitere Details und offene Fragen in einem persönlichen Gespräch auszutauschen.
-[] Other:

#### MEETING_VALUE (here we have an english and a german version)
-[] I look forward to meeting you in person and discussing how my skills can be of value to {FIRMA}.
-[] Ich freue mich darauf, {ANREDE} persönlich kennenzulernen und zu besprechen, wie meine Fähigkeiten für {FIRMA} von Nutzen sein können.
-[] Other:

#### ABSCHIEDS_GRUSS (choose one best fitting to the tone of voice of the company)
-[] Mit freundlichen Grüßen
-[] Beste Grüße
-[] Other:

</ANSCHREIBEN_FORMULAR>
</DATA>

<BETREFF_ZEILE_ANSCHREIBEN>
Bewerbung: {FIRMA} - {POSITION} - { AMS_AUFTRAGS_NUMMER (falls in der Ausschreibung vorhanden) }
</BETREFF_ZEILE_ANSCHREIBEN>

<inserat>
{{...}} </inserat>

<LEBENSLAUF>
---
title: 001 CV_Wyschka_Merlin_DEc_2025_UX_GAMES
---

# Merlin Wyschka

*UX Designer with **expertise in all disciplines** of game production, **accessible interaction design**, and  
 **prototyping for games**, backed by proficiency in **design thinking**, **accessibility** and **Agile product** development. My strengths lie not only in my technical abilities but also in my excellent **communication**, **empathy for user needs**, and a **strong ability to collaborate effectively** within interdisciplinary teams.*

## Arbeits Erfahrungen

2024 - 2024  
[7 Monate]  
**C#Dev & UX.UI Design** **Ort:** PeopleX Software GmbH  
**Tätigkeiten:** C#, Blazor, EF relationale Datenbanken, SQL  
Fullstack Programmierung von CMS für den Arbeitsmarkt  
UX.UI Design & Klick-Prototypen in Figma

2023 - 2023  
[7 Monate]  
**UX. UI. Design & Consultant For Start-ups**
**Tätigkeiten:** UX Methods & Consulting, Interaction Design  
XR - Web Apps and Learning Apps

2022 - 2022  
[7 Monate]  
**3D Asset management** AR - Interactive Software  
Indie Games

2021 - 2021  
[7 Monate]  
**Waren Logistics und IT** **Ort:** Zuckero  
**Tätigkeiten:** Delivery Notes and Data Entry in SAP Software
Logistics Across Various Locations and Catering
IT-Enterprise UX Interface Design Consulting

2020 - 2020  
**VR Technical 3D Artist** **Ort:** Polycular OG, A - 5400 Hallein
**Tätigkeiten:** VR Learning Software for Soft Skills Training
Empathy & Teamwork - Learning Software through Interaction with Embodied Avatars

2018 - 2018  
**VR Games - Management Assistent** **Ort:** Game Gestalt GmbH  
**Tätigkeiten:** VR - Asset Management  
CMS and Agile Project Management admin  
CI, Business Cards, Posters, Banners, and Website

2018 - 2018  
**Interface Programmierung & Gestaltung** **Ort:** Die Angewandte Univ. Wien  
**Tätigkeiten:** Virtual Reality (VR) & Augmented Reality (AR)

2016 - 2017  
**Ausstellungs Technik & Betrieb /
Mediendidaktik und Vermittlung** **Ort:** Die Angewandte Univ. Wien
**Tätigkeiten:** Media Exibitions (VR/AR/MR/XR)

2012 - 2015  
**Game Designer** **Ort:** [http://rarebyte.com/](http://rarebyte.com/)
**Tätigkeiten:** Game Data Design, Analysis, User Research  
UI/UX Design and Monetization  
CMS and Agile Project Management  
Tutorialization

2011 - 2012  
**3D Art & Game Design** **Tätigkeiten:** Level Design and Data Analysis
Environment Design and Asset Management

---

# Ausbildungen

2022 - 2022

UX Design 80% Remote Teamwork

everyone codes gGmbH

User Experience Design (UX) is rapidly evolving into one of the fastest-growing fields, especially in the gaming industry. As gaming companies continuously release new products, there's a significant demand for UX designers who possess a profound understanding of user-product interaction, striving to make games user-friendly, enjoyable, and accessible.

2019 - 2019  
**Diplom in Development C#.net / C++** Univ. Graz, Atelier 04, A-1070 Wien  

2006 - 2016  
**Diplom in Medienkunst - Digitale Kunst** **Ort**: Univ. für Angewandte Kunst A-1010 Wien  
**Thesis:** "The Shadow Inside"  
Interactive Installation with Full-body Tracking Stereoscopic 3D Space - Projection & Shadows Utilizing Unity C# & Kinect for Windows V2 Designing Interaction and User Interface with Experimental Hardware and Software.

2006 - 2006  
**EBCL** **Ort**: WIFI A-Wien

2006 - 2006
**Auto CAD** **Ort**: WIFI A-Wien  

2001 - 2003  
**Grafik-Design** **Ort**: Wiener-Kunst-Schule A-1090 Wien  

## Interessen

**Lernen Lernen** - Jim Kwik * Scott Flansburg * Online Learning Platforms

**Kommunikation** - Chris Voss
- Marshall B. Rosenberg

**Skills for Fun** - Stenography

**Deep Learning, Automation and AI** - OPEN AI
- OPEN CV
- Selenium

**Psychology and Neurology** - Game Theory
- MIT
- Wahrnehmung

**Games and Interaction** - strategy
- roguelike
- actionpuzzler

## UX Design Erfahrungen

- Design Sprints
- Design Thinking
- Prototyping
- User Research & Evaluation
- UX Writing
- Interaction Design
- Design Systems
- Accessibility
- Agile Product Development
- Requirements Engineering & Benchmarking
- Enterprise UX

## Fachliche Kompetenzen

- UX/UI Design
- UI Implementation
- Game Design
- Agile/Kanban Management
- Database Development
- C# & Python
- Virtual Reality
- Motion Tracking Interfaces
- 3D Game Engines
- Excel and Databases
- Microsoft 365
- Google Workspace
- No-Code Apps
- German
- English

## Überfachliche Kompetenzen:

- Willingness to Commit
- Home Office, Remote Work
- Curiosity
- Strong Communication
- Critical Thinking
- Out-of-the-Box Thinking
- Holistic Approach
- Creativity & Creative Methods
- Keen Observation
- Experience in Media, Software & Game Production

---

## Info

### Website

[about.me/merlin.wyschka](about.me/merlin.wyschka)

### Social

#### Béhance

[www.behance.net/merlinwyschka](www.behance.net/merlinwyschka)

#### LinkedIn

[www.linkedin.com/in/merlin-wyschka](www.linkedin.com/in/merlin-wyschka)

## Skills

### UX Design Tools

- Adobe
- Figma
- Miro
- Git
- Jira
- Confluence
- Sheets
- Java Script
- Autodesk Media & Entertainment
- Cinema 4D
- Unity 3D
</LEBENSLAUF>

<ADDITIONAL_SOFTWARE_EXPERIENCE>
### DESIGN AND PROTOTYPING
* Figma
* Figma plugin Development
* Miro
* Unity
* Unreal
* Articy:draft
* Adobe XD
* Sketch

### DOCUMENTATION-PRESENTATION
* Google Workspace
* Google Sheets
* Google Slides
* Google Docs
* APPS Scripts
* Adobe AfterFX
* Adobe Premiere
* Final Cut

### COLLABORATION
* Jira Admin
* Confluence
* Notion
* Hack&Plan
* Git

### 2D ART
* Adobe Suite
* Adobe Photoshop
* Adobe Animate
* Adobe Illustrator

### WEB APP DEVELOPMENT
* Blazor
* Entity Framework
* OData
* Radzen Components
* C#
* CSS
* HTML
* Open XML
* SQL
* Rider

### 3D ART
* Substance Painter
* Substance Designer
* Maya
* Blender
* Cinma 4D
* ZBrush
* 3Ds MAX
* Motion builder
* Meta Human
* Character Creator
* iClone
* Shaper 3D
* Rhino
* Autodesk Autocad

### DEVELOPMENT AND TOOLING
* Rider
* Py Charm
* VS Studio
* VS Code
* Cursor Al
* CSharp
* Python
* MEL
* Java
* Java Script
* SQL
* NoSQL

### ADDITIONAL XP
* TTS as designer
* STT as designer
* Steam VR
* Rokoko Motion capture
* Face Cap
* LIVE Face
* KINECT for Windows v2 Development

### UX DESIGN TOOLS (as highlighted)
* Adobe Suite
* Figma
* Miro
* Git
* Jira
* Confluence
* Sheets
* Cursor AI
</ADDITIONAL_SOFTWARE_EXPERIENCE>   

<ANSCHREIBEN_FORMAT>
    Bitte gib mir das Anschreiben in einem markdown block aus
    (1) wenn z.B. keine physische Adresse im Inserat angegeben bitte auslassen was nicht angegeben ist
    (2) wenn die Firma ein (Projekt) und eine natürliche person ist kann der name der Ansprechperson verwendet werden  
      z.B. Guardians of Eldorim (Projekt) / Elisabeth Weissenboeck
    (3) wenn eine Firma eine offizelle Firma ist bitte nur den namen und die Firmenbezeichnung  
      z.B. Rarebyte GmbH

    <example_format>
    # FIRMA
    Guardians of Eldorim (Projekt) / Elisabeth Weissenboeck

    # ANSCHRIFT
    Elisabeth Weissenboeck
    elisabeth.weissenboeck@gmail.com
    +43 660 4747554

    # DATUM
    29. April 2025

    # HEADER
    Bewerbung: Guardians of Eldorim (Projekt) - Unity Developer

    # ANREDE
    Hallo Elisabeth,

    # AUFMERKSAMKEIT
    ich hoffe, es geht Dir gut! Ich habe Deinen Pitch für "Guardians of Eldorim" beim gamedev meetup am 1. April gesehen und war direkt begeistert von der Idee, Kindern Informatik spielerisch näherzubringen. Michael Hartinger hat mir netterweise nochmals Deinen Kontakt gegeben, und ich möchte mich sehr gerne als Unity Developer für das Projekt bewerben.

    # AUFGABEN
    Wie Du vielleicht schon weißt oder meinem Lebenslauf entnehmen kannst, bringe ich viel Erfahrung als C# Entwickler und UX/UI Designer mit. Bei PeopleX Software habe ich zum Beispiel Fullstack (C#, Blazor) gearbeitet und Klick-Prototypen in Figma gebaut. Für Dein Projekt besonders spannend dürften meine Erfahrungen in der Implementation von Spielen und der Interface Programmierung und Gestaltung sein, die ich unter anderem als Game Designer bei Rarebyte und als VR Technical 3D Artist bei Polycular OG (mit Unity C#) gesammelt habe. Auch das Erstellen von Prototypen in Unity, z.B. für VR, liegt mir gut.

    # MOTIVATION
    Die Herausforderung, ein Point-and-Click-Adventure speziell für Kinder zu entwickeln und dabei Informatik-Konzepte spielerisch zu vermitteln, motiviert mich besonders. Ich möchte meine Fähigkeiten in Unity, C#, UX und Game Design einsetzen, um "Guardians of Eldorim" zu einem fesselnden und lehrreichen Erlebnis zu machen.

    # STÄRKEN
    Meine Stärken liegen in der Unity-Entwicklung (inkl. Point-and-Click Mechaniken), der Konzeption von Lernspielen für Kinder und der strukturierten Umsetzung episodischer Inhalte. Ich arbeite engagiert, lösungsorientiert und bin ein erfahrener Anwender agiler Methoden (seit 2015 durchweg gute Erfahrungen).

    # SCHLUSSWORT
    Ich bin überzeugt, dass meine Skills und meine Begeisterung für das Projekt eine wertvolle Ergänzung für Dein Team wären.

    # MEETING_VALUE
    Ich freue mich darauf, von Dir zu hören und bei einem Gespräch mehr über das Projekt und eine mögliche Zusammenarbeit zu erfahren!

    # ABSCHIEDS_GRUSS
    Viele Grüße

    # UNTERSCHRIFT_DATUM
    Merlin Wyschka, Wien, 29.04.2025
    </example_format>
</ANSCHREIBEN_FORMAT>

<CONTACT_MAIL_FORMAT>
    <example_format>
    Subject: Bewerbung als {STELLE} bei {FIRMA}

    Sehr geehrte/r {ANREDE_KONTAKTPERSON oder Team},

    anbei übersende ich Ihnen meine Bewerbungsunterlagen für die ausgeschriebene Position als {STELLE}.

    Das Anforderungsprofil der Stelle deckt sich hervorragend mit meinen Qualifikationen und Erfahrungen, insbesondere in [1-2 relevante Bereiche kurz nennen, z.B. UX/UI Design für AR/VR, Prototyping mit Figma/Unity].

    Ich bin überzeugt, mit meiner Expertise einen wertvollen Beitrag für Ihr Team leisten zu können und freue mich auf die Möglichkeit eines persönlichen Gesprächs.

    {ABSCHIEDS_GRUSS}

    Mag. Merlin Wyschka
    [Telefonnummer optional]
    [Link zu LinkedIn/Portfolio optional]
    <example_format>
</CONTACT_MAIL_FORMAT>

<additional_context_to_the_CV>
    <AUFGABEN_DER_VERGANGENEN_TÄTIGKEITEN>
    ### DERZEIT_AUFGABEN
    *1 bis 3 '#' seperated Aufgaben*
    -[] Fullstack Entwickler C# Blazor Web App  
    -[] Erstellen von Klick Prototypen in Figma  
    -[] Interface Programmierung und Gestaltung  
    -[] User Interface Design für Mobile Games  
    -[] User Interface Design für Game Editor Tools  
    -[] Produktions Pipeline  
    -[] Implementation von Spielen  
    -[] Erstellen von VR Prototypen in Unity  
    -[] User Tests und Auswertungen  
    -[] Other:  
    </AUFGABEN_DER_VERGANGENEN_TÄTIGKEITEN>

    <EINDRUCK_FITTING_VALUES>
        ### EINDRUCK_FITTING_VALUES
        Ich habe langjährige positive Erfahrung im Home-Office.
        Ich habe langjährige positive Erfahrung im kollaborativem Remote-Arbeiten.
        Ich schätze flache Hierarchien und Kommunikation aud Augenhöhe und möchte zu einem super Arbeitsklima, meinen aktiven Beitrag leisten.
        Ich schätze agiles Arbeiten und habe langjärige positive Erfahrungen bei all meinen Stationen seit 2015 damit gesammelt.
    </EINDRUCK_FITTING_VALUES>

    <ARBEITSWEISE>
        ### ARBEITSWEISE
        *wähle maximal 3 passende stärken aus*
        -[] zuverlässig
        -[] verantwortungsbewusst
        -[] engagiert
        -[] gewissenhaft
        -[] ausdauernd
        -[] präzise
        -[] schnell
        -[] strukturiert
        -[] analytisch
        -[] pragmatisch
        -[] lösungsorientiert
        -[] zuverlässig
        -[] verantwortungsbewusst
        -[] engagiert
        -[] gewissenhaft
        -[] ausdauernd
        -[] präzise
        -[] schnell
        -[] strukturiert
        -[] analytisch
        -[] pragmatisch
        -[] lösungsorientiert
    </ARBEITSWEISE>

    <skills>
        <skill>
            <title>Verständnis der arbeitsmarktpolitischen Förderlandschaft</title>
            <description>Meine Mitarbeit an der Entwicklung einer Softwarelösung für die arbeitsmarktpolitische Förderlandschaft der ÖSB-Gruppe hat mir ein tiefes Verständnis für die komplexen Prozesse und Herausforderungen im Bereich der Arbeitsmarktintegration vermittelt. Ich bin vertraut mit der Bedeutung effizienter Daten- und Terminverarbeitung, wie sie auch in der Beratung von Arbeitssuchenden beim AMS eine zentrale Rolle spielen. Durch meine Erfahrung in der Konzeption und Entwicklung nutzerfreundlicher Softwarelösungen bin ich in der Lage, mich schnell in die Systeme und Prozesse des AMS einzuarbeiten und einen wertvollen Beitrag zur effektiven Unterstützung von Arbeitssuchenden zu leisten. Insbesondere meine Kenntnisse im Bereich der digitalen Arbeitsmarktintegration und CMS, die ich durch die Mitarbeit an der ÖSB-Software erworben habe, ermöglichen es mir, die Online-Selbstbedienungsangebote des AMS kompetent zu vermitteln und Arbeitssuchende bei der eigenständigen Arbeitsuche zu unterstützen.</description>
            <style>detailed-ams</style>
        </skill>

        <skill>
            <title>Schnelle Einarbeitung in neue Systeme und Prozesse</title>
            <description>Als UX/UI-Designer und Berater für Start-ups habe ich meine Fähigkeit unter Beweis gestellt, eigenverantwortlich zu arbeiten und mich flexibel auf wechselnde Anforderungen und dynamische Arbeitsumgebungen einzustellen.</description>
            <style>concise-general</style>
        </skill>

        <skill>
            <title>Vielfältige Tätigkeiten in verschiedenen Branchen</title>
            <description>Die Bandbreite meiner beruflichen Erfahrungen, die sich von der kreativen Spieleentwicklung bis zur strukturierten IT-Beratung erstreckt, beweist meine Flexibilität und meine Fähigkeit, mich schnell in unterschiedliche Arbeitsumgebungen und komplexe Themen einzuarbeiten.</description>
            <style>concise-flexible</style>
        </skill>

        <skill>
            <title>Erfahrung im Projektmanagement und in der Koordination von Teams</title>
            <description>Meine nachweisliche Erfahrung in der Projektassitenz und Teamkoordination, beispielhaft bei Game Gestalt GmbH, unterstreicht meine ausgeprägten organisatorischen Fähigkeiten und meine Fähigkeit, Projekte termingerecht und erfolgreich abzuschließen.</description>
            <style>concise-organized</style>
        </skill>

        <skill>
            <title>Dateneingabe, Logistik und Asset-Management</title>
            <description>Meine Erfahrung in der präzisen Dateneingabe und effizienten Logistik bei Zuckero, kombiniert mit meinen Kompetenzen im strukturierten Asset-Management bei Polycular OG, befähigt mich, administrative Aufgaben mit hoher Genauigkeit und Effizienz zu bewältigen.</description>
            <style>concise-administrative</style>
        </skill>

        <skill>
            <title>Büromanagement und agile Methoden</title>
            <description>Meine umfassende Erfahrung im Büromanagement, erworben als Management Assistent bei Game Gestalt GmbH und als Game Designer bei Rarebyte, beinhaltet nicht nur die Verwaltung von CMS-Systemen und die Anwendung agiler Projektmanagementmethoden, sondern auch die erfolgreiche Einführung agiler Projektmanagementmethoden zur Steigerung von Transparenz, Effizienz und termingerechten Zielsetzungen. Bei Rarebyte habe ich aktiv dazu beigetragen, dem Unternehmen durch die Implementierung agiler Praktiken einen unternehmerischen Mehrwert zu bieten. Diese Erfahrung befähigt mich, administrative Aufgaben präzise und effizient zu erledigen, Arbeitsabläufe zu optimieren und zur reibungslosen Organisation von Prozessen beizutragen, was in der Beratung von Arbeitssuchenden beim AMS von großem Vorteil ist.</description>
            <style>detailed-agile</style>
        </skill>

        <skill>
            <title>Effiziente Bearbeitung und Analyse komplexer Excel-Datenmengen im Game Design</title>
            <description>Meine Fähigkeit zur effizienten Bearbeitung und Analyse großer Excel-Datenmengen habe ich bei der Entwicklung von komplexen Wirtschaftssimulationen und der Spielsystembalance unter Beweis gestellt. Ich bin in der Lage, mithilfe von Pivot-Tabellen, SVERWEIS-Funktionen und Datenvisualisierungstechniken wertvolle Erkenntnisse aus umfangreichen Datensätzen zu gewinnen und diese in die Spielentwicklung zu integrieren.</description>
            <style>detailed-excel-game-design</style>
        </skill>

        <skill>
            <title>Kommunikationsfähigkeit und Kundenorientierung</title>
            <description>Durch meine Erfahrung in der Kundenbetreuung bei Beta-Tests (Rarebyte), im Bereich Mediendidaktik (Universität für angewandte Kunst Wien) sowie in zahlreichen Stakeholder-Meetings in der Softwareentwicklung habe ich meine Kommunikationsfähigkeiten und meine Kundenorientierung deutlich verbessert. Ich bin in der Lage, komplexe Sachverhalte verständlich zu vermitteln, auf die individuellen Bedürfnisse meiner Gesprächspartner einzugehen und effektiv in verschiedenen Kommunikationssituationen zu agieren. Insbesondere die Erfahrung in Stakeholder-Meetings hat meine Fähigkeit geschärft, unterschiedliche Perspektiven zu verstehen und zu vermitteln, was für die Beratung von Arbeitssuchenden und die Zusammenarbeit mit verschiedenen Interessengruppen beim AMS von großem Vorteil ist.</description>
            <style>detailed-communication</style>
        </skill>

        <skill>
            <title>VR-Erfahrung und komplexe Sachverhaltsvermittlung</title>
            <description>Meine Erfahrung in der Entwicklung und Anwendung von VR-Lösungen hat meine Fähigkeit zur klaren und effektiven Vermittlung komplexer Sachverhalte gestärkt. Ich bin in der Lage, auch anspruchsvolle Inhalte durch den Einsatz innovativer Technologien verständlich zu machen.</description>
            <style>concise-vr-communication</style>
        </skill>

        <skill>
            <title>strukturierte Fallbearbeitung und flexible Anpassung an dynamische Anforderungen</title>
            <description>Meine Erfahrung in der IT-Branche, insbesondere in der Entwicklung komplexer Softwareprojekte, hat meine Fähigkeit zur strukturierten Fallbearbeitung und zur flexiblen Anpassung an dynamische Anforderungen gestärkt. Ich bin es gewohnt, komplexe Sachverhalte zu analysieren, Prioritäten zu setzen und effizient Lösungen zu entwickeln, was in der Beratung von Arbeitssuchenden und der Bearbeitung ihrer Anliegen von großem Vorteil ist. Die schnelle Einarbeitung in neue Softwarelösungen, die für die IT typisch ist, hilft mir bei der schnellen Einarbeitung in die AMS Software.</description>
            <style>detailed-structured-it</style>
        </skill>

        <skill>
            <title>Interkulturelle Kompetenz</title>
            <description>Durch meine internationale Arbeitserfahrung habe ich eine ausgeprägte interkulturelle Kompetenz entwickelt, die es mir ermöglicht, effektiv mit Menschen unterschiedlicher kultureller Hintergründe zu kommunizieren und zusammenzuarbeiten.</description>
            <style>concise-intercultural</style>
        </skill>

        <skill>
            <title>Technische Fähigkeiten und Vertrautheit mit MS-Office-Anwendungen</title>
            <description>Durch meine Erfahrung in der Softwareentwicklung und im Designbereich verfüge ich über ein breites Spektrum an technischen Fähigkeiten und bin versiert im Umgang mit MS-Office-Anwendungen. Diese Kompetenzen ermöglichen es mir, komplexe technische Herausforderungen zu bewältigen und administrative Aufgaben effizient und präzise zu bearbeiten.</description>
            <style>concise-technical-office</style>
        </skill>

        <skill>
            <title>Analysefähigkeit und Problemlösungskompetenz</title>
            <description>Meine Erfahrung in der Entwicklung komplexer Softwareprojekte und der Analyse von Spielsystemen hat meine Fähigkeit zur Analyse komplexer Probleme und zur Entwicklung effektiver Lösungen geschärft. Ich bin in der Lage, relevante Informationen zu identifizieren, Zusammenhänge zu erkennen und fundierte Entscheidungen zu treffen, was in der Beratung von Arbeitssuchenden und der Entwicklung individueller Integrationsstrategien von großem Vorteil ist.</description>
            <style>detailed-analytical</style>
        </skill>

        <skill>
            <title>Empathie und soziale Kompetenz</title>
            <description>Meine Erfahrung in der Kundenbetreuung, der Mediendidaktik und der Arbeit mit Menschen in verschiedenen Kontexten hat meine Empathie und soziale Kompetenz gestärkt. Ich bin in der Lage, auf die Bedürfnisse und Gefühle anderer einzugehen, Vertrauen aufzubauen und eine unterstützende Gesprächsatmosphäre zu schaffen, was in der Beratung von Arbeitssuchenden von entscheidender Bedeutung ist.</description>
            <style>detailed-empathy</style>
        </skill>
        
        <skill>
            <title>Organisations- und Zeitmanagement</title>
            <description>Meine Erfahrung im Projektmanagement, der Koordination von Teams und der Bearbeitung großer Datenmengen hat meine Organisations- und Zeitmanagementfähigkeiten deutlich verbessert. Ich bin in der Lage, Aufgaben zu priorisieren, Termine einzuhalten und Arbeitsabläufe effizient zu gestalten, was in der strukturierten Fallbearbeitung beim AMS von großem Vorteil ist.</description>
            <style>detailed-organizational</style>
        </skill>

        <skill>
            <title>Beratungskompetenz und Vermittlungsfähigkeit</title>
            <description>Meine Erfahrung in der Kundenbetreuung, der Mediendidaktik und der Vermittlung komplexer Sachverhalte im VR-Bereich hat meine Beratungskompetenz und Vermittlungsfähigkeit gestärkt. Ich bin in der Lage, individuelle Bedürfnisse zu erkennen, zielgerichtete Beratungsgespräche zu führen und Menschen bei der Erreichung ihrer Ziele zu unterstützen, was in der Beratung von Arbeitssuchenden von zentraler Bedeutung ist.</description>
            <style>detailed-consulting</style>
        </skill>

        <skill>
            <title>Kenntnisse in Arbeitsmarktpolitik und Förderprogrammen</title>
            <description>Durch meine Mitarbeit an der Entwicklung von Softwarelösungen für die arbeitsmarktpolitische Förderlandschaft der ÖSB-Gruppe habe ich fundierte Kenntnisse in Arbeitsmarktpolitik und Förderprogrammen erworben. Ich bin mit den relevanten Gesetzen, Richtlinien und Unterstützungsangeboten vertraut, was mir ermöglicht, Arbeitssuchende kompetent zu beraten und ihnen passende Perspektiven aufzuzeigen.</description>
            <style>detailed-labor-policy</style>
        </skill>

        <skill>
            <title>Kenntnisse in Verwaltungsabläufen und Dokumentation</title>
            <description>Meine Erfahrung in der Dateneingabe, Logistik und im Büromanagement hat meine Kenntnisse in Verwaltungsabläufen und Dokumentation gestärkt. Ich bin in der Lage, administrative Aufgaben präzise und effizient zu erledigen, Dokumente sorgfältig zu verwalten und gesetzliche Vorgaben einzuhalten, was in der Bearbeitung von Fällen beim AMS von großer Bedeutung ist.</description>
            <style>detailed-administrative-processes</style>
        </skill>

        <skill>
            <title>Kenntnisse in relevanten Rechtsbereichen</title>
            <description>Durch meine Erfahrung in der Bearbeitung administrativer Aufgaben und der Einhaltung gesetzlicher Vorgaben habe ich ein grundlegendes Verständnis für relevante Rechtsbereiche entwickelt. Ich bin in der Lage, mich schnell in neue Gesetze und Richtlinien einzuarbeiten und diese korrekt anzuwenden, was in der Bearbeitung von Fällen beim AMS von entscheidender Bedeutung ist.</description>
            <style>detailed-legal-knowledge</style>
        </skill>

        <skill>
            <title>Kenntnisse in der Anwendung von AMS-spezifischer Software</title>
            <description>Durch meine Erfahrung in der Entwicklung von Softwarelösungen für die arbeitsmarktpolitische Förderlandschaft und meine allgemeinen IT-Kenntnisse bin ich in der Lage, mich schnell in AMS-spezifische Software einzuarbeiten und diese effizient anzuwenden. Ich bin vertraut mit der Bedeutung von Datenmanagement und Dokumentation in digitalen Systemen, was mir ermöglicht, die elektronischen Systeme des AMS effektiv zu nutzen.</description>
            <style>detailed-ams-software</style>
        </skill>

        <skill>
            <title>Netzwerkkompetenz</title>
            <description>Durch meine vielfältigen beruflichen Erfahrungen und meine Fähigkeit, effektiv mit Menschen unterschiedlicher Hintergründe zu kommunizieren, habe ich ein breites Netzwerk aufgebaut. Ich bin in der Lage, Kontakte zu knüpfen und zu pflegen, was mir ermöglicht, Arbeitssuchende bei der Jobsuche zu unterstützen und potenzielle Arbeitgeber zu gewinnen.</description>
            <style>detailed-networking</style>
        </skill>

        <skill>
            <title>Kenntnisse in der Anwendung von Gesprächsführungstechniken</title>
            <description>Durch meine Erfahrung in der Kundenbetreuung, der Mediendidaktik und der Durchführung von Stakeholder-Meetings habe ich fundierte Kenntnisse in der Anwendung von Gesprächsführungstechniken erworben. Ich bin in der Lage, zielgerichtete Gespräche zu führen, aktiv zuzuhören, Fragen zu stellen und konstruktives Feedback zu geben, was in der Beratung von Arbeitssuchenden von großer Bedeutung ist.</description>
            <style>detailed-conversation-techniques</style>
        </skill>

        <skill>
            <title>Kenntnisse in der Anwendung von Coaching-Methoden</title>
            <description>Durch meine Erfahrung in der Vermittlung von Wissen und der Unterstützung von Menschen in verschiedenen Kontexten habe ich Kenntnisse in der Anwendung von Coaching-Methoden erworben. Ich bin in der Lage, Menschen bei der Entwicklung ihrer Potenziale zu unterstützen, sie zu motivieren und sie bei der Erreichung ihrer Ziele zu begleiten, was in der Beratung von Arbeitssuchenden von großem Vorteil ist.</description>
            <style>detailed-coaching-methods</style>
        </skill>
        
        <skill>
            <title>Kenntnisse in der Anwendung von EDV gestützten Datenbanksystemen</title>
            <description>Durch meine Erfahrung in der Softwareentwicklung und der Bearbeitung großer Datenmengen bin ich vertraut mit der Anwendung von EDV gestützten Datenbanksystemen. Ich bin in der Lage, Daten effizient zu verwalten, zu analysieren und zu dokumentieren, was in der Bearbeitung von Fällen beim AMS von großer Bedeutung ist.</description>
            <style>detailed-database-systems</style>
        </skill>

        <skill>
            <title>Fähigkeiten im Bereich des 1st-Level-Supports</title>
            <description>Meine Fähigkeiten im Bereich des 1st-Level-Supports konnte ich bereits bei meiner Tätigkeit als Game Designer &amp; UX.UI Designer bei Rarebyte unter Beweis stellen, wo ich unter anderem für die Beantwortung von Nutzeranfragen in Beta Tests zuständig war.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Vielfältige Tätigkeiten in verschiedenen Branchen</title>
            <description>Meine vielfältigen Tätigkeiten in verschiedenen Branchen, von der Spieleentwicklung bis zur IT-Beratung, belegen meine Fähigkeit, mich schnell in neue Aufgabenbereiche einzuarbeiten und komplexe Sachverhalte zu verstehen.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Erfahrung im Projektmanagement und in der Koordination von Teams</title>
            <description>Meine Erfahrung im Projektmanagement und in der Koordination von Teams (z.B. bei Game Gestalt GmbH) zeigt, dass ich über ausgeprägte organisatorische Fähigkeiten verfüge.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Erfahrung in der Dateneingabe und Logistik sowie Tätigkeiten im Asset-Management</title>
            <description>Meine Erfahrung in der Dateneingabe und Logistik bei Zuckero sowie meine Tätigkeiten im Asset-Management (z.B. bei Polycular OG) haben meine Fähigkeit gestärkt, administrative Aufgaben präzise und effizient zu erledigen.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Fähigkeiten im Büromanagement</title>
            <description>Meine Tätigkeiten als Management Assistent bei Game Gestalt GmbH, wo ich unter anderem für CMS und Agile Project Management zuständig war, belegen meine Fähigkeiten im Büromanagement.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Erfahrung in der Kundenbetreuung</title>
            <description>Meine Erfahrung in der Kundenbetreuung im Rahmen von Beta-Tests (bei Rarebyte) sowie meine Tätigkeiten im Bereich Mediendidaktik (Universität für angewandte Kunst Wien) haben meine Kommunikationsfähigkeiten und meine Fähigkeit, auf die Bedürfnisse anderer einzugehen, geschärft.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Erfahrung im VR-Bereich</title>
            <description>Meine Erfahrung im VR-Bereich hat gezeigt, dass ich fähig bin, komplexe Sachverhalte klar zu vermitteln.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Erfahrung als UX/UI-Designer und Berater für Start-ups</title>
            <description>Meine Erfahrung als UX/UI-Designer und Berater für Start-ups zeigt, dass ich in der Lage bin, selbstständig zu arbeiten und mich flexibel an wechselnde Anforderungen anzupassen.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Projektplanung und Flexibilität in der Games-Branche</title>
            <description>Meine Tätigkeiten in der Games-Branche, die oft von schnellen Veränderungen und engen Deadlines geprägt ist, hat meine Projektplanung und Flexibilität gestärkt.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Technische Fähigkeiten und Vertrautheit mit MS-Office-Anwendungen</title>
            <description>Meine Erfahrung in der Softwareentwicklung (C#, Blazor, SQL) sowie meine Kenntnisse in verschiedenen Design-Tools (Adobe, Figma, Unity 3D) belegen meine technischen Fähigkeiten und meine Vertrautheit mit MS-Office-Anwendungen.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Schnelle Einarbeitung in neue Systeme und Prozesse</title>
            <description>Ich kann mich schnell in neue Systeme und Prozesse einzuarbeiten.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Interkulturelle Kompetenz</title>
            <description>Meine internationale Arbeitserfahrung hat meine interkulturelle Kompetenz gestärkt.</description>
            <style>concise</style>
        </skill>

        <skill>
            <title>Entwicklung von Point-and-Click Adventure Mechaniken &amp; Unity Expertise</title>
            <description>Meine Eignung für die Entwicklung von Point-and-Click-Mechaniken basiert auf umfassender Erfahrung im UI/UX- und Game Design (z.B. Rarebyte: UI/UX, Tutorialisierung, User Research) sowie tiefgreifender Unity-Expertise. Meine Diplomarbeit, eine interaktive Installation, habe ich vollständig selbst in Unity entwickelt - von Shadern über Sensor-Tracking bis hin zu Interaktionskonzepten. Diese Erfahrung, kombiniert mit meiner Arbeit in kleinen bis mittleren Teams an interaktiver Software und Fullstack-Applikationen (z.B. PeopleX), ermöglicht es mir, robuste und benutzerfreundliche Interaktionslogiken für die junge Zielgruppe (9-12 J.) zu konzipieren und mittels C# in Unity umzusetzen. Darüber hinaus habe ich Erfahrung in der Entwicklung von Tools direkt in Unity (u.a. mit Odin Inspector) und Figma, was zur Effizienzsteigerung bei der Implementierung, insbesondere von episodischen Inhalten oder spezifischen Adventure-Mechaniken, beiträgt.</description>
            <style>detailed-unity-adventure</style>
        </skill>

        <skill>
            <title>Konzeption und Entwicklung von Lernspielen für Kinder (Educational Game Design)</title>
            <description>Die Entwicklung eines unterhaltsamen und lehrreichen Spiels für Kinder erfordert spezifische Designkompetenzen und ein Verständnis für die Zielgruppe. Neben meiner beruflichen Erfahrung in der Konzeption von Lernanwendungen (UX/UI Consulting: Learning Apps) und VR-Lernsoftware (Polycular OG: Soft Skills Training) bringe ich auch persönliche, praktische Erfahrung mit: Um meine 7-jährige Tochter schulisch zu unterstützen, entwickle ich aktuell gemeinsam mit ihr Mathe-Lernspiele in Unity (C#) und Python. Dieses Projekt gibt mir direkte Einblicke in die Bedürfnisse und die Motivation junger Lernender. Ich verbinde diese Erkenntnisse mit bewährten UX-Methoden (User Research, Prototyping, Interaction Design, Barrierefreiheit) und Game-Design-Erfahrung (Rarebyte: u.a. Tutorialisierung), um Lerninhalte – wie die Informatikkonzepte für "Guardians of Eldorim" – altersgerecht (9-12 J.) und motivierend aufzubereiten. Meine Tätigkeit im Bereich Mediendidaktik (Angewandte) unterstützt zusätzlich mein Verständnis für die effektive Wissensvermittlung durch interaktive Medien.</description>
            <style>detailed-educational-game-design</style>
        </skill>

        <skill>
            <title>Implementierung von episodischen Inhalten in Unity &amp; Iterative Entwicklung</title>
            <description>Die Entwicklung eines Spiels in Form von abgeschlossenen, aber zusammenhängenden Episoden erfordert eine strukturierte und iterative Vorgehensweise. Meine langjährige Erfahrung mit agilen Methoden (Scrum/Kanban) (PeopleX, Rarebyte, Game Gestalt) ist hierfür ideal. Besonders relevant ist der Prozess meiner Diplomarbeit: Hier habe ich in einwöchigen Sprints zahlreiche interaktive Konzepte erprobt und durch User Tests validiert, um Handlungsräume iterativ an Technik und Benutzer innerhalb eines speziell entwickelten Formats anzupassen. Dieser Ansatz ist direkt auf die Entwicklung diskreter Episoden übertragbar. Ergänzt wird dies durch meine Erfahrung im Asset Management (Game Gestalt, Polycular), der Arbeit mit CMS/Datenbanken (PeopleX, Rarebyte) und meiner Fähigkeit, komplexe Software modular zu strukturieren. Meine Erfahrung in der Entwicklung von Editor-Tools in Unity (z.B. mit Odin Inspector) kann zudem genutzt werden, um den Workflow für die Erstellung und Verwaltung der einzelnen Episoden zu optimieren.</description>
            <style>detailed-episodic-development</style>
        </skill>

        <skill>
            <title>Zusammenarbeit mit 3D-Artists und Entwicklerteams</title>
            <description>Durch meine Arbeit als VR Technical 3D Artist (Polycular OG) und in diversen Projekten mit interaktiven Medien (z.B. Diplomarbeit, Rarebyte) bin ich erfahren in der engen Abstimmung mit 3D-Artists und Entwicklern. Ich verstehe die technischen Anforderungen und kreativen Prozesse beider Disziplinen und kann UX/UI-Konzepte effektiv kommunizieren, um eine reibungslose Integration in AR/VR-Anwendungen (speziell in Unity) sicherzustellen.</description>
            <style>refined</style>
        </skill>

        <skill>
            <title>Kunden- und Stakeholder-Kommunikation im Designprozess</title>
            <description>In meinen verschiedenen Rollen, unter anderem als Berater für Start-ups und in technisch leitenden Positionen (wie z.B. als technische Leitung für Maya 3D im CG-Animationsfilm seit 2005) sowie bei späteren Projekten (u.a. für PeopleX, Rarebyte, Polycular, Game Gestalt), habe ich gelernt, Anforderungen präzise zu erfassen, Designentscheidungen klar zu begründen und Feedback konstruktiv in den iterativen Prozess zu integrieren. Ich kann komplexe technische und gestalterische Konzepte verständlich für unterschiedliche Zielgruppen, einschließlich Kunden, aufbereiten.</description>
            <style>refined</style>
        </skill>

        <skill>
            <title>Gespür für visuelle Ästhetik und Interface Design</title>
            <description>Aufbauend auf frühen Erfahrungen als Webdesigner (seit 2002) und 3D Artist (seit 2005), kombiniert mit meiner Ausbildung in Grafik-Design (Wiener Kunstschule) und Medienkunst/Digitale Kunst (Die Angewandte) sowie langjähriger Praxis im UI/UX Design für Spiele, interaktive Installationen und Software, bringe ich ein ausgeprägtes Gespür für visuelle Ästhetik mit. Ich lege Wert darauf, Benutzeroberflächen nicht nur funktional und intuitiv, sondern auch visuell ansprechend zu gestalten, was besonders bei immersiven AR/VR-Anwendungen zur Nutzerakzeptanz beiträgt.</description>
            <style>refined</style>
        </skill>

        <skill>
            <title>Affinität und Erfahrung mit neuen Technologien &amp; immersiven Medien (AR/VR)</title>
            <description>Meine berufliche Laufbahn, insbesondere die Arbeit an AR/VR-Projekten (Polycular, Die Angewandte, XR Consulting) und meine Diplomarbeit über eine interaktive Installation, zeigt meine tiefe Affinität für neue Technologien und immersive Medien. Ich verfolge aktiv digitale Trends (z.B. im Bereich AI, Interaction) und bringe die nötige Neugier und Lernbereitschaft mit, um innovative Interfaces für zukunftsweisende AR/VR-Anwendungen zu gestalten.</description>
            <style>refined</style>
        </skill>

        <skill>
            <title>Expertise in UX/UI Design Tools &amp; Produktions-Pipelines</title>
            <description>Ich bin tiefgehend vertraut mit gängigen Design- und Prototyping-Werkzeugen wie Figma (eingesetzt z.B. bei PeopleX für Klick-Prototypen) und der Adobe Creative Suite (langjährige Nutzung für Grafik, UI Design, etc.). Darüber hinaus kenne ich mich mit allen gängigen Produktions-Pipelines und der Interkonnektivität der Schnittstellen zwischen verschiedenen Design-, Entwicklungs- und Management-Tools (z.B. Jira, Confluence, Unity) aus, um effiziente Workflows sicherzustellen.</description>
            <style>refined</style>
        </skill>

        <skill>
            <title>Erfahrung in dislozierter &amp; kollaborativer Zusammenarbeit (Remote Work)</title>
            <description>Ich verfüge über langjährige, positive Erfahrung in der effektiven Zusammenarbeit in dislozierten (verteilten) Teams und im Home-Office, wobei mein Home-Office-Anteil in vergangenen Tätigkeiten oft bei 50-60% lag. Ich beherrsche die notwendigen digitalen Werkzeuge und Kommunikationsmethoden (z.B. Miro, Jamboards, Confluence, Git, Slide Decks, Videokonferenzen, asynchrone Kommunikation), um auch über Distanz hinweg in interdisziplinären Teams transparent und teamorientiert zu arbeiten.</description>
            <style>refined</style>
        </skill>

    </skills>
</additional_context_to_the_CV>