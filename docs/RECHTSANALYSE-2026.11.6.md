# Rechtsanalyse 2026.11.6 — LLM-Findings im Detail (Quellen & neueste Rechtsprechung)

> Stand: 29.11.2026 · Anlass: Akzeptanz `llm-legal-verification` in Release 2026.11.6
> (15 Findings de/at/hu, Review-Pflicht vor dem nächsten Release).
> **Disclaimer:** Diese Analyse ist eine interne Rechts-Recherche auf Basis öffentlicher
> Quellen (EUR-Lex, curia.europa.eu, BGH-Pressemitteilungen, EDPB-Leitlinien, Ptk./Fgytv.),
> **keine Rechtsberatung**. Die HU-Klauseln (Ptk. 6:102) und die AGB-Gestaltung sollten
> vor Umsetzung durch Rechtsanwält:innen geprüft werden.

---

## 1. Verfahrensrechtlicher Rahmen: Google Play ≠ Entlastung

**EuGH, Urt. v. 8.10.2020 – C-641/19 (PE Digital):** Bei Online-Marktplätzen muss der
Vertragspartner klar identifiziert werden; die Auslegung der Informationspflichten ist
verbraucherschutzfreundlich. Konsequenz für uns (bereits richtig umgesetzt): DE-AGB
nennt **Google Commerce Limited** als Verkäufer (Merchant of Record) und Beemaster als
Erbringer der digitalen Dienstleistung. **Aber:** Die Pflichten aus Art. 6 RL 2011/83
(Informationspflichten) treffen uns als Erbringer der Dienstleistung ** zusätzlich** zu
Googles Kaufinformationen — Google-Play-Pages ersetzen sie nicht vollständig (genau das
war Finding 1).

---

## 2. DE — AGB (`agb/de.md`)

### 2.1 CRD Art. 6 (wesentliche Vertragsinformationen)

**Rechtslage:** Art. 6 Abs. 1 RL 2011/83/EU, § 246a § 1 EGBGB (DE-Umsetzung). Die
Informationen müssen **vor Vertragsschluss** klar und verständlich bereitstehen — für
Fernabsatz per Weblink, aber **verbindlich im Vertragstext selbst** verankert sein dürfen
nicht nur Verweise.

**Neueste Rechtsprechung/Legislation:**
- **EuGH, Urt. v. 9.7.2026 – C-234/25 (Sky Österreich, Erste Kammer):** Ein Dienst, dessen
  Konzept auf **Anpassung an das Nutzerverhalten** ausgerichtet ist (Tracking der
  Konsumgewohnheiten + personalisierte Präsentation), ist keine Lieferung „digitaler
  Inhalte" (Art. 2 Nr. 11) i.S.d. Art. 16 Abs. 1 lit. m, sondern eine **„digitale
  Dienstleistung"** (Art. 2 Nr. 16). Folge: Der Ausschluss des 14-tägigen
  Widerrufsrechts über die „Beginn-der-Erfüllung"-Klausel ist **unzulässig**; das
  Widerrufsrecht bleibt bestehen (erlischt erst mit vollständiger Erbringung der
  Dienstleistung). Art. 16 lit. m ist eng auszulegen (Ausnahme vom Verbraucherschutz).
- **Richtlinie (EU) 2023/2673 (elektronische Widerrufsfunktion):** seit **19.6.2026**
  anwendbar; verlangt einen dauerhaft verfügbaren, eindeutig beschrifteten
  („Vertrag widerrufen") **Widerrufsbutton** mit zweistufigem Prozess und
  Eingangsbestätigung auf dauerhaftem Datenträger; die Widerrufsbelehrung muss
  Existenz **und Platzierung** der Funktion nennen. Umsetzung: Österreich im **FAGG**;
  Deutschland: Entwurf (BT-Drs. 21/018/21-3345, Beschluss des 6. Ausschusses 12/2025),
  § 356a BGB-E — noch nicht in Kraft, **aber inhaltlich verbindliche Vorgaben der
  RL gelten bereits**.

**Was in `agb/de.md` fehlt (Findings 1–3):**
1. Ein eigenständiger Abschnitt **„Vertragslaufzeit, Preis, Kündigung, Widerruf"** im
   AGB-Text mit den Kernen: Laufzeit (Monat/Jahr, automatische Verlängerung
   § 10 Nr. 7), Kündigungsweg (Play-Abo-Verwaltung), Preis inkl. USt. (§ 10), Hinweis,
   dass Play-Abrechnung gilt — alles **im AGB**, nicht nur mit Verweis auf Google.
2. In §13: ausdrückliche **„14 Tage"**-Formulierung (Art. 9 Abs. 2 lit. a):
   „… binnen 14 Tagen ohne Angabe von Gründen …".
3. **Klassifizierung nach C-234/25:** Unser Angebot (Sprachassistent, adaptive
   Agent-Features) ist nach dem „Anpassung an das Nutzerverhalten"-Test **eine digitale
   Dienstleistung** → § 356 Abs. 5 BGB (Erlöschen erst mit vollständiger Erbringung,
   Wertersatz anteilig nach § 357a Abs. 2), **nicht** § 356 Abs. 6 (digitale Inhalte,
   Erlöschen mit Beginn). §13 Nr. 3 sollte die Einordnung offen darstellen und klar
   sagen, dass das Widerrufsrecht bei unserer Dienstleistung **nicht schon durch
   Nutzungserklärung erlischt**; die Zustimmungsmechanik von Google Play (Nr. 3
   Ende) nur für den Fall digitaler Inhalte erwähnen.
4. (Neu, aus RL 2023/2673) In §13 den **In-App-Widerrufsweg** dokumentieren — der
   `::: warning`-Kasten erwähnt ihn bereits („Die Widerrufsfunktion ist … über die
   Einstellungen der App erreichbar"). Prüf-Kriterium: der Button muss **während der
   gesamten Widerrufsfrist** vorhanden sein und der Ablauf zweistufig sein — das ist
   eine **Produkt-Anforderung**, nicht nur Text (Backlog für die App).

### 2.2 DCD Art. 9 (Rechtsbehelfe bei Nicht-/Schlechtleistung)

**Rechtslage:** RL (EU) 2019/770 Art. 9–14 → § 327 ff. BGB: Nacherfüllung,
Herabsetzung, Rücktritt, Schadensersatz; **Vertragsmäßigkeit** inkl. Übereinstimmung
mit Beschreibung, Funktionsfähigkeit, Sicherheit, Updates (Erwägung 47: Updates
für erwartbare Dauer), Integration in die Umgebung (Art. 9).

**Was in `agb/de.md` fehlt (Finding 3):** Ein Absatz „Nicht-/Schlechtleistung der
digitalen Dienstleistung": Nutzer muss über Mängel informieren können (Kanal), Anbieter
nimmt Nacherfüllung vor (Frist: verhältnismäßig), bei Fehlschlag Herabsetzung des
Entgelts (dann Rücktritt), Schadensersatz nach allgemeinen Regeln; Hinweis auf
„mängelfreie" Versorgungsleistung bei Updates. Ohne eigenen Text gelten die
gesetzlichen §§ 327ff. — der AGB-Verweis allein wurde vom LLM-Gate als zu dünn
bewertet.

---

## 3. DSGVO — Art. 17 / 20 / 34 / 7 (de/at/hu)

### 3.1 Art. 17 (Löschung)

**Rechtsprechung/Praxis:**
- **EuGH, Urt. v. 4.9.2025 – C-655/23:** DSGVO gewährt **keinen präventiven
  Unterlassungsanspruch**, wenn nicht zugleich Löschung verlangt wird; nationale
  Rechtsbehelfe bleiben zulässig.
- **EuGH, Urt. v. 13.2.2025 – C-383/23:** Bußgeldbemessung (Konzernumsatz) —
  Compliance-Risikoframe.
- Deutsche Praxis (Hessen-Praxisbericht 2026): „Löschsurrogate" und
  Aufbewahrungsfristen sind zentraler Prüfgegenstand.

**Unser Ist:** Die Datenminimierungs-Tabelle hat feste Löschfristen (d. h. die
**technische** Seite ist bewiesen: `delete-account`, Backups 9 Monate/30 Tage,
Belege 8 Jahre steuerlich, Audit-Log 3 Jahre, Consent-Nachweis bis Verjährung +Legal
Hold). **Der Text** (Abschnitt „Deine Rechte") nennt die Rechte nur stichpunktartig
(Art. 17/20 als Bullet). **Fix (de/at/hu):** Kurzer Absatz „Löschung (Art. 17)":
- Löschung bei Kontolöschung inkl. Backups (Fristen aus der Tabelle), 
- **Ausnahmen ausdrücklich**: gesetzliche Aufbewahrungspflichten (steuerlich 8 Jahre),
  Geltendmachung/Verteidigung von Ansprüchen (Verjährung, max. 3 Jahre), 
  Audit-Log 3 Jahre (Nachweispflicht der Löschung), 
- „Löschsurrogat" bei Datenschutzverletzungen im Backup: Sperrung/Löschung bei
  Wiederherstellung.

### 3.2 Art. 20 (Datenübertragbarkeit)

**Rechtslage:** Nur bei Einwilligung **oder** Vertrag (Art. 6 Abs. 1 a/b) — bei uns
gegeben (Vertrag mit Nutzern, Einwilligung für optionale Features). Format:
„strukturiert, gängig, maschinenlesbar", interoperabel (Erwägungen 68/69); direkte
Übermittlung soweit technisch machbar. Leitlinien: WP 242 rev.01 (von der EDSA
gebilligt).

**Unser Ist:** JSON-Export existiert (Feature) — Text erwähnt ihn nur als Bullet in
„Deine Rechte" und im Backup-Abschnitt. **Fix (de/at/hu):** Abschnitt „Datenübertragbarkeit
(Art. 20)": Format **JSON** (strukturiert, maschinenlesbar), Weg (Einstellungen → Export),
Umfang (Beuten, Völker, Inspektionen, Einstellungen), keine Behindderung des
Wechsels; Art. 20 lässt Art. 17 unberührt (Löschung bleibt möglich).

### 3.3 Art. 34 (Meldung hohes Risiko)

**Rechtslage + maßgebliche Leitlinie:** **EDSA, Leitlinien 9/2022 rev.1** (Meldung von
Datenschutzverletzungen):
- Rn. 85–87: Inhalt nach Art. 34 Abs. 2 (Art. 33 Abs. 3 b–d).
- **Rn. 88–92 (zentral für das Finding):** Betroffene werden per **dafür geschaffener,
  eigener Mitteilung** informiert (nicht im Newsletter/Regelupdate gebündelt);
  geeignete Kanäle: E-Mail/SMS/Banner; **„in den relevanten Sprachversionen"** —
  regelmäßig die **bisher im Geschäftsverkehr verwendete Sprache** (Rn. 91).
- **Rn. 125:** Entscheidungen (auch: keine Meldung, Ausnahmen nach Abs. 3) müssen
  **dokumentiert** werden.

**Unser Ist:** Privacy-Text sagt, wir „benachrichtigen" — ohne Modalitäten/Sprache.
**Fix (de/at/hu):** Absatz „Datenschutzvorfälle (Art. 34)": unverzügliche, eigens
erstellte E-Mail (nicht in Regeln-Newslettern gebündelt), in der **Sprache der
Consent-Jurisdiktion** (= unsere Sprach-/Consent-Schicht existiert bereits
technisch: `consent-jurisdiction`), Inhalt gem. Art. 33 Abs. 3 b–d, Ausnahmen
(Encrypted-at-rest, Risiko entfallen) mit Begründungsdokumentation.

### 3.4 Art. 7 (Nachweisbarkeit der Einwilligung) — nur AT-Finding

**Rechtslage:** Art. 7 Abs. 1 DSGVO (Nachweispflicht), **WP 259 rev.01** (gebilligt von
der EDSA): Verantwortliche müssen die **Einwilligung selbst dokumentieren** können
(wer, wann, was, wie, Version des Textes). Unser Ist: Consent wird gespeichert; der
Nachweis wird aufbewahrt (Premium: Nutzungsdauer + max. 3 Jahre; Legal Hold). Das ist
kompliant — **im AT-Text fehlt die Aussage**. Fix: ein Satz im AT-Text (dieselbe
Formulierung wie DE/HU).

### 3.5 AT gesamt

AT ist nachweislich ein **Punkter der DE-Fassung** (`noindex`-Draft; publiziert:
de/at/hu). **Entscheidung:** (a) AT-Fassung vollständig aus DE ableiten und die
österreichischen Besonderheiten (z. B. Konsumentenschutzgesetz-Kreuzverweise) ergänzen
— Aufwand mittel; oder (b) **solange `noindex` + klare „DE-Fassung maßgeblich"**-Zeile
lassen und im Text sagen, dass die DE-Fassung gilt. Empfehlung: (a) für Art. 17/20/34
(Bausteine sind identisch), (b) für Vertragsrecht-Verweise.

---

## 4. HU — AGB/EULA (Ptk. 6:102) und Credits

### 4.1 Rechtsrahmen (aktualisiert)

- **Ptk. 6:102 (1):** Eine AGB ist sittenwidrig und unwirksam, wenn sie in Verletzung
  von Treu und Glauben Rechte und Pflichten des Vertragspartners einseitig und ohne
  sachliche Rechtfertigung festlegt.
- **Ptk. 6:104 (1):** Graue Liste (z. B. einseitige Änderungsrechte ohne
  Kündigungsrecht, Beweislastumkehr, Gerichtsstand in kleine Orte).
- **Enforcement seit 1.3.2024 drastisch verschärft:** Korm. rendelet 327/2024
  (XI. 14.): Mindestbuße 100.000 HUF (KKK-Webshop), **max. 5 % des Jahresumsatzes bzw.
  650 Mio. HUF** (nicht-KKV); Kúria BH 2025.91 (unfair terms, Versicherungsvertrag) —
  Tendenz: strenge Kontrolle.
- **EuGH:** **C-108/21** (21.9.2023): Änderungsvorbehalte brauchen **sachliche
  Gründe + klare Grenzen/Kriterien + Zustimmungspflicht bei wesentlichen Änderungen**;
  **C-541/20** (4.10.2024, Große Kammer, Fernabsatz-Finanzdienstleistungen): einseitige
  Änderungsbefugnisse nur im engen Rahmen; Grundsatz der „ausgewogenen Verhältnisse" und
  Transparenz; **C-234/25** (s. o.).
- **BGH-Linie (relevant als Signal):** Zustimmungsfiktionsklauseln (Schweigen =
  Zustimmung) sind im Verbraucherverkehr **unwirksam** (XI ZR 26/20, 27.4.2021;
  bestätigt XI ZR 45/24, 3.6.2025); Änderungsverträge brauchen **tatsächliche
  Zustimmung** (XI ZR 161/23, 4.2.2025); Vertragsstand muss **versioniert** zugänglich
  sein (III ZR 59/24, 10.7.2025 — bereits in DE-AGB §10 Nr. 6 zitiert).
- **2026 (HU):** Erweiterung des Konsumentenschutzes auf **KKV** (Fgytv.-Änderung,
  2026) — verstärkt den Druck auf B2B-Bedingungen ähnlicher Qualität.

### 4.2 Befunde in `agb/hu.md` / `eula/hu.md`

**a) 10. § (1): „bármikori módosítás" (jederzeitige Änderungsbefugnis)**
- DE-Gegenstück §10 Nr. 6 hat „**triftiger Grund** + Versionierung + Kündigungsrecht"
  (kompliant). Die HU-Fassung **fehlt** diese Beschränkung → klassische
  6:102-Verletzung nach C-108/21 (keine Gründe, keine Grenzen).
- **Fix:** DE-Standard 1:1 übersetzen: „A Szolgáltató a feltételeket csak **fontos
  okból** (pl. jogszabály-változás, új funkció) módosíthatja, **30 nap előzetes
  értesítéssel**, a szerződés verziózott szövege online elérhető marad; lényeges
  változás esetén a felhasználó a változás napjáig **ingyen lemondhat**."

**b) 11. § (2): einseitige Felmondung durch den Anbieter (14 Tage)**
- An sich zulässig (mit Erstattung), aber nur **mit sachlichem Grund** und ohne
  Diskriminierung; bitte „indokolt esetben" ergänzen.

**c) 12. § (4): „kizárólagos illetékesség" (ausschließlicher Gerichtsstand am
Anbietersitz)**
- Für Verbraucher inkonsistent formuliert (2. Halbsatz erlaubt Heimatgericht).
- **EuGH C-191/15 (Amazon, Rechtswahl/AGB):** Klauseln müssen klarstellen, dass
  **zwingende Verbraucherschutzvorschriften des Heimatstaates** (Roma I Art. 6)
  unberührt bleiben — das haben wir in 12. § (2) —, aber das Wort **„kizárólagos"**
  gehört entfernt bzw. auf „nem fogyasztók" beschränkt: „Nem fogyasztóknál a
  Szolgáltató székhelye szerinti bíróság illetékes; fogyasztóknál jogszabály szerinti
  illetékesség (lakóhely szerinti bíróság)."

**d) EULA-HU: einseitige Änderungsklausel „ohne sachliche Rechtfertigung"** —
wie (a) fixieren.

**e) CREDIT-CLOSED-LOOP (HU):**
- DE (§10 Nr. 9/12) regelt Rückerstattung beim Restguthaben-Löschen und die
  Kompensation bei Satzänderung — die HU-Fassung hat die Kompensation (10. §
  aus dem Zitat) aber formuliert den **Erstattungspfad beim Löschen** weniger klar.
- **Fix:** Der HU-Absatz sollte dieselben drei Kernsätze enthalten wie DE:
  1) Credits nur für Beemaster-KI-Leistungen, keine Übertragung/Auszahlung,
  2) bei Satzänderung wertneutrale Anpassung zu Gunsten des Nutzers,
  3) bei Kontolöschung Restguthaben aus **gekauften** Credits erstattet (Google
     Play Erstattungsrichtlinien für die Kaufabwicklung).

### 4.3 Wichtig: Anwaltliche Prüfung

Die Ptk.-6:102-Klauseln (Haftungsausschluss, Änderung, Gerichtsstand) sind der
Punkt, an dem im Streitfall **Klauseln nichtig** und Bußen (bis 5 % Umsatz) drohen.
Der LLM-Textvorschlag ist ein **Entwurf**, kein Ersatz für die Prüfung durch eine
ungarische Kanzlei (Kúria BH 2025.91 zeigt die strenge Linie).

---

## 5. Umsetzungsplan (technisch)

1. **Quelle ändern:** `beemaster-android/docs/legal/source/{agb,eula,privacy}/{de,at,hu}.md`
2. **Render + Sync:** `legal-render.py write` → Sync nach `beemaster-privacy` (HTML)
   + `beemaster-marketing` (Website-Build).
3. **Gates:** `validate-legal-render` · `validate-i18n-legal` (374 Checks) ·
   `privacy-retention-disclosure` (Code ↔ Text, bidirektional) ·
   **`llm-verify-legal-texts` 3× grün** (Votes=3) · Supervisor-Freigabe für
   geschützte Pfade.
4. **Produkt-Backlog (aus RL 2023/2673):** Widerrufsbutton in der App (zweistufig,
   „Vertrag widerrufen", Bestätigung auf dauerhaftem Datenträger) — prüfen, ob die
   Play-Kauf-Flows (Google) ausreichend sind oder der In-App-Weg ergänzt werden muss.
5. **Vor dem nächsten Release:** Anwaltliche Prüfung HU-Klauseln (Ptk. 6:102)
   + Freigabe der Formulierungsvorschläge.

## 6. Quellen (Auswahl)

- EuGH C-234/25 (9.7.2026) — curia.europa.eu, cp260097de.pdf; verbraucherrecht.at (Urteil PDF)
- EuGH C-541/20 (4.10.2024, Große Kammer) — curia.europa.eu
- EuGH C-108/21 (21.9.2023) — Klauselkontrolle
- EuGH C-641/19 (8.10.2020) — PE Digital
- EuGH C-191/15 — Rechtswahlklauseln (Amazon/ÖVK)
- EuGH C-655/23 (4.9.2025) — kein präventiver Unterlassungsanspruch
- BGH III ZR 59/24 (10.7.2025) — versionierte AGB; XI ZR 26/20; XI ZR 45/24 (3.6.2025); XI ZR 161/23 (4.2.2025)
- EDSA Leitlinien 9/2022 rev.1 — Rn. 85–92, 125 (Art. 34, Sprache, Dokumentation)
- WP 259 rev.01 — Einwilligung/Nachweis
- RL (EU) 2019/770 (DCD) Art. 9 ff.; RL 2011/83 (CRD) Art. 6/9/14/16
- RL (EU) 2023/2673 — elektronische Widerrufsfunktion (seit 19.6.2026; DE-Entwurf § 356a BGB-E)
- Ptk. 6:102/6:104; Korm. rendelet 327/2024 (Bußgelder); BH 2025.91
