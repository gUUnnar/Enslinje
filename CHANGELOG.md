# Changelog

## Release 1.4.1 (kärna 1.4.0)

- Paketrelease som förnyar de medföljande reservkopiorna: principer 2.0, arbetssätt 1.5.0, erfarenheter och acceptanstester enligt `main`. Kärnan (`SKILL.md`) är oförändrad.
- Samma releaseversion i samtliga manifest (`.claude-plugin`, `.codex-plugin`, `plugin.json`). Installerade paket behöver uppdateras i respektive klient; normal aktivering hämtar redan aktuell kunskap från `main`.

## Principer 2.0 och arbetssätt 1.5.0 (kärna 1.4.0)

- Ägarens inriktning 2026-12-17: tre kärnprinciper och två stödregler i stället för åtta principer. Ny numrering; principtexten är under hälften av tidigare längd.
- Justerat efter remiss till ChatGPT (#12): mandat och selektivitet för lärdomar (P-05), proportionalitet och äldre mallar för huvudsyftet, tillförlitlighet och verifiering i P-04, helhetspåverkan och mandat för bortval i P-03, samt mindre återställningar i arbetssättet.
- P-01 *Håll fast vid huvudsyftet och lär löpande* (tidigare P-01 syfte och P-04). Huvudsyftet är bärande och sparas i projektminnet; varje ställningstagande prövas mot både aktuellt problem och huvudsyfte; helhet och användarupplevelse går före uppfyllda krav så länge huvudsyftet nås (tidigare P-03).
- P-02 *Pröva om något är värt att göra innan det görs* (tidigare P-01 satsning och agentregeln om etablerade lösningar).
- P-03 *Motivera varje krav och funktion utifrån verkliga behov* (tidigare P-02).
- P-04 *Gör inte mer än syftet kräver* (tidigare P-05, utvidgad mot överarbete; tar över avslutsregeln från arbetssättet).
- P-05 *Gör beslut begripliga och lär av misstag* (tidigare P-06 och P-07). Lärdomar av misstag bevaras selektivt och inom mandat.
- Till arbetssättet: kunskapshantering (tidigare P-08), samarbete med användaren och ändamålsenligt modellval (tidigare avsnittet om AI-agenter). Nytt avsnitt om huvudsyftet; P-hänvisningar omnumrerade.
- Projektminnesmallar: `nulage.md` får avsnittet *Huvudsyfte* med status utkast eller godkänt; ny `lardomar.md`.
- Acceptanstester H01–H05; B06 omnumrerad. Beteendeeffekten är inte verifierad.
- Ingen ny kärna krävs. Reservkopiorna i installerade paket (principer 1.1, arbetssätt 1.4.0) avviker nu mer och bör förnyas vid nästa release.

## Principer 1.2 och arbetssätt 1.4.3 (kärna 1.4.0)

- Ägarbeslut 2026-12-16 (#2, #3) efter remiss och sammanvägning. Baslinjeprövningen i Claude Code (10 av 10 godkända med föregående text) visade ingen brist; ändringarnas beteendeeffekt är inte verifierad. X02, X03, B07 och andra klienter, däribland Copilot, återstår.
- P-01: kort breddprövning vid betydande vägval; fördjupa bara perspektiv som kan ändra valet, ett bärande antagande, framgångskriterierna eller en väsentlig risk. Ingen ny princip.
- Tillämpning vid AI-agenter: undersök etablerade metoder, verktyg, komponenter, lösningsmönster och befintliga projektfunktioner före betydande lösningsval; bästa lösningsväg, inte maximalt återbruk; beroenden, licenser och förvaltning vägs in.
- Arbetssätt: öppet sökstöd för breddprövning, prövning före nästa meningsfulla steg (avslut) och en gemensam regel för verifiering mot syfte och kvalitetsmål.
- Acceptanstester B01–B08 och X01–X04. Ingen ny plugin behövs för normal aktivering; reservkopiorna i installerade paket (principer 1.1, arbetssätt 1.4.0) bör förnyas vid nästa release.

## Arbetssätt 1.4.2 (kärna 1.4.0)

- Remissdirigering (#7): remisser anges som `owner/repo#n`; att redovisa remisser är status, inte uppdrag. Centrala Enslinje-remisser redovisas bara utan projekt, vid statusbegäran eller när uppgiften gäller Enslinje.
- Val av remiss att handlägga: aktivt projekt först, etiketter före rubrik, senaste adresserade kommentar avgör innehållet. Ingen bekräftelsefråga när mottagare och uppdrag är entydiga.
- Projektanknytning: läsning av Enslinjes kunskapskälla är ingen projektsignal; efter kontextkomprimering eller återupptagande fastställs aktivt projekt på nytt ur kvarvarande signaler.
- Acceptanstester R04–R09, inklusive GitHub Copilot. Ingen ny plugin behövs.

## Arbetssätt 1.4.1 (kärna 1.4.0)

- Aktiveringsrapport: varje aktivering och statusbegäran anger repot agenten arbetar mot, eller uppmanar till projektval, samt antal remisser att besvara och som väntar på svar.
- Remisser märks med `remiss` och `väntar:<mottagare>`; tolkning av äldre ärenden utan etiketter redovisas.
- Acceptanstester L07–L08. Ingen ny plugin behövs.

## 1.4.0 – under acceptansprövning / acceptance testing pending

- Ägarbeslut 2026-12-15 (#4): en enda kunskapskälla, gemensam erfarenhetsbas och projektminne i respektive projekt.
- Pluginen är en startmekanism: `SKILL.md` innehåller bara kärnan (källa, åtkomst, mandat, reservläge). Principer, arbetssätt och erfarenheter hämtas från `main` vid aktivering; medföljande kopior är redovisad reserv.
- Nytt `references/arbetssatt.md` med det arbetssätt som tidigare låg i `SKILL.md`; anger lägsta kärnversion.
- Ny erfarenhetsbas `references/erfarenheter.md` (inte normativ) och ärendemall *Lärdom* med obligatorisk publiceringsbedömning. Arbetssättet beskriver hur agenten hittar, tillämpar och föreslår lärdomar.
- `working_memory.principles_path` borttaget; inga alternativa principkällor. Projektets egna regler hör till projektminnet (`forutsattningar.md`); konflikt med en princip redovisas för beslut. Konfigurationsformat version 2; `repository: null` betyder projektets eget repo.
- Mallen `templates/arbetsminne/` ersatt av `templates/projektminne/`.
- Acceptanstester L01–L06 och kunskapskretsloppet E01–E08.
- Arbetsprincipernas normativa innehåll är oförändrat.

## 1.3.0 – under acceptansprövning / acceptance testing pending

- Projektanknytning: prioriterad identifiering av aktivt projekt (uttryckligt val, chattens/uppgiftens sammanhang, ärendets/PR:ns repo, arbetskatalog), konflikter redovisas i stället för gissning.
- Agenten anknyter alltid till identifierat projekt och redovisar källa, version, läs- och skrivbehörighet separat; teknisk skrivrätt är inte mandat.
- Vägledning när projekt, konfiguration eller åtkomst saknas; fristående arbete fortsätter när uppgiften tillåter det.
- Nytt fält `working_memory.project_path`; äldre konfigurationer bakåtkompatibla.
- Klientoberoende användarinstruktion och korta klientanvisningar.
- Acceptanstester K01–K11.
- Ikon `assets/enslinje.svg` kopplad i plugin.json (com.openai: composerIcon, logo) och .codex-plugin (interface). Ej kopplad i .claude-plugin/plugin.json (fältet `icon` gäller enbart Anthropics katalog och flaggas som okänt av `claude plugin validate` 2.1.195), marketplace.json (fält saknas) eller agents/openai.yaml (sökvägsregel ej verifierad).
- Arbetsprincipernas normativa innehåll är oförändrat.

## 1.2.0 – under acceptansprövning / acceptance testing pending

- Enslinje som genomgående produkt- och skillnamn.
- Fristående distribution med medföljande principer.
- Valfritt, individuellt konfigurerat arbetsminne.
- Generaliserade acceptanstester och plattformsspecifika manifest.
- Ingen privat projekthistorik ingår.
