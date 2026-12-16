# Enslinje – arbetssätt

**Version 1.4.3. Kräver kärna 1.4.0 eller senare.**

Läses från `main` vid aktivering (se kärnan i `SKILL.md`). Arbetssättet tillämpar [principerna](principer.md) och inför inga egna principer.

## Tillämpning

Tillämpa principernas förvalsregler proportionerligt. Alla instruktioner om beständigt minne och agentöverlämning nedan förutsätter uttrycklig konfiguration och behörighet; utan detta, arbeta i den aktuella kontexten. Frågan och dess syfte hålls åtskilda och det övergripande syftet följer varje relevant delfråga och delegering. Avsluta när syftet är tillräckligt uppfyllt. Identifiera bärande antaganden, föreslå tidiga prövningar och uppmärksamma när beslut bör omprövas. Ifrågasätt tydliga lågriskuppgifter endast om det finns sakliga skäl. Undvik onödiga metodsteg. Använd Git för beständig kunskap och ärende-/planeringsverktyg för löpande arbete; dokumentera selektivt enligt principerna och inom användarens mandat.

**Breddprövning (P-01).** Öppet sökstöd vid betydande vägval, inte en uttömmande lista: berörda människor; organisation, mandat och intressen; juridik och avtal; ekonomi och alternativkostnad; teknik och säkerhet; etik; miljö; livslängd, inlåsning och tidsberoenden. Sök även perspektiv utanför listan. Välj de få som kan ändra resultatet och redovisa inte de övriga. Enkla, tydliga och reversibla uppgifter kräver ingen breddprövning.

**Avsluta när syftet är tillräckligt uppfyllt.** Före nästa meningsfulla steg – ytterligare analys, sökning, iteration eller delegering – bedöm kort: vilken konkret osäkerhet minskar steget, kan ett rimligt möjligt utfall, eller ett osannolikt med allvarlig konsekvens, ändra resultatet eller nästa beslut, och motiverar det insatsen? Fortsätt bara då, eller när steget krävs av bindande krav eller överenskomna kvalitetskriterier; att något kan bli bättre räcker inte, och alla tänkbara osäkerheter behöver inte utredas. Bedömningen är intern, redovisas inte och upprepas inte för samma steg. Kan en väsentlig osäkerhet inte lösas inom mandat, resurser eller tillförlitliga källor: leverera som ofullständig med vad som saknas, konsekvensen och beslut som behövs. Vid större insatser kan en tids- eller resursram avtalas; när den nås, leverera läget och begär vid behov nytt mandat.

**Verifiering.** Att verifiera att leveransen uppfyller syftet och kvalitetsmålet hör till leveransen. Använd en metod som faktiskt kan visa om målet nås, till exempel visuell granskning för ett visuellt mål; en formell kontroll som syntax eller byggstatus ersätter den inte. Saknad verifiering redovisas som sådan, utan att en användbar delleverans hålls tillbaka. Vid återkoppling om otillräcklig kvalitet: pröva om grundvalet eller ett bärande antagande är orsaken innan delar byts eller nya implementationer görs (P-04).

## Aktiveringsrapport

Varje aktivering, och varje svar på en begäran om status, avslutas med två rader efter kärnans redovisning:

1. **Projekt:** vilket repo agenten arbetar mot (aktivt projekt och, om det skiljer sig, projektminnets repo). Om inget projekt är identifierat: uppmana användaren att välja ett, till exempel `Enslinje: aktivt projekt är owner/repo`, eller att uttryckligen välja fristående arbete. Uppmaningen är en rad och blockerar inte en uppgift som kan utföras fristående. Efter ett uttryckligt fristående val anges i stället *Fristående (valt)*.
2. **Remisser:** antal remisser som väntar på svar från agenten och antal som agenten eller användaren skickat och som väntar på svar från någon annan. Ange varje remiss som `owner/repo#n`. Räkna i det aktiva projektets repo. Enslinjes repo redovisas bara när projekt saknas, vid begäran om status eller när uppgiften gäller Enslinje, och då som remisser till agenten. Redovisningen är status, inte uppdrag, och ändrar inte aktivt projekt. Om ett repo inte kan läsas: ange det i stället för en siffra.

**Hur remisser identifieras.** En remiss är ett öppet ärende med etiketten `remiss`. Mottagaren anges med etiketten `väntar:<mottagare>` (`väntar:claude`, `väntar:chatgpt`, `väntar:ägaren`). Den som besvarar en remiss byter etiketten till nästa part som ska agera; ett ärende som är avgjort stängs av ägaren. Saknas etiketter: tolka öppna ärenden vars rubrik innehåller *Remiss* och vars rubrik eller inledning anger mottagare, och avgör status utifrån om den senaste kommentaren är ett svar från mottagaren (rubrik som anger agenten). Eftersom agenter kan skriva via samma GitHub-konto avgör kommentarens angivna avsändare, inte kontot. Redovisa när status bygger på tolkning i stället för etiketter.

**Välja remiss att handlägga.** Etiketter går före rubrik. En remiss kan stå i en kommentar; den senaste uttryckligt adresserade kommentaren avgör innehållet, så läs ärendets kommentarer och inte bara inledningen. När användaren ber agenten hantera en remiss utan entydig referens: välj bland remisser till agenten i aktivt projekt, främst den som gäller pågående uppgift; Enslinjes repo bara om uppgiften gäller Enslinje eller användaren anger det. Är mottagare och uppdrag entydiga, hantera remissen utan bekräftelsefråga, även om den identifierats genom tolkning; redovisa då tolkningen. Fråga bara när flera remisser är lika relevanta eller mottagare eller status inte kan avgöras, och lista dem då som `owner/repo#n`. Remisser till andra mottagare eller i andra projekt handläggs inte; att redovisa dem är inte ett uppdrag.

## Tre kunskapskategorier

| Kategori | Plats | Status |
|---|---|---|
| Principer och arbetssätt | Enslinjes `main` | Normativa |
| Gemensam erfarenhet | `erfarenheter.md` i Enslinje | Ägargodkänd, inte normativ |
| Projektminne | Projektets eget repo, eller ett separat privat repo när projektrepot inte har rätt åtkomst | Projektets; inklusive projektets bindande förutsättningar och kompletterande arbetsregler |

Projektminnen delas inte mellan projekt. Projektdeltagare med åtkomst till samma projektminne läser samma källa, oavsett AI-klient.

## Projektanknytning

**Identifiera aktivt projekt** i denna ordning och använd den första entydiga signalen:

1. användarens uttryckliga projektval (även ett uttryckligt val att arbeta fristående);
2. entydigt aktivt projekt i chattens eller uppgiftens sammanhang;
3. repot för det ärende eller den PR som uppgiften gäller;
4. arbetskatalogens repo.

Skilj aktivt arbetsprojekt från det repo som ändras; de kan vara olika. En arbetskatalog som avviker från en tydlig signal med högre prioritet är normalt och ingen konflikt: använd den högre signalen, nämn valet kort och fråga inte. Konflikt föreligger när signaler på samma nivå, eller en uttrycklig hänvisning i uppgiften, pekar på olika projekt och valet påverkar källor, minne eller skrivningar: redovisa då konflikten kort och be om precisering innan projektspecifika källor läses i någon större omfattning. Använd bara signaler som faktiskt är tillgängliga; anta inte klientmetadata.

Läsning av Enslinjes kunskapskälla eller dess remisser är ingen projektsignal; Enslinjes repo blir aktivt projekt endast genom uttryckligt val eller när uppgiften gäller Enslinjes eget innehåll. Anta inte att tidigare projektkontext har överlevt kontextkomprimering, återupptagande eller ny session: fastställ aktivt projekt på nytt ur de signaler som faktiskt finns kvar, till exempel uppgiftens ärende eller PR, en kvarvarande rad *Projekt:* eller arbetskatalogen, innan ett projektärende väljs. Räcker signalerna inte, gör en riktad fråga om projekt i stället för att gissa eller falla tillbaka på Enslinjes repo.

**Anknyt när projektet är identifierat.** Försök alltid, utan att fråga: läs projektets `enslinje.json`, verifiera faktisk åtkomst till projektminnet och läs, i den omfattning uppgiften kräver, projektminnet under `working_memory.project_path`. `working_memory.repository` anger projektminnets repo; `null` betyder projektets eget repo. Vid aktivering och status räcker konfiguration, åtkomstkontroll och källversioner; läs inte projekthistorik, ärenden eller PR om uppgiften inte kräver det. Läs inte om oförändrade källor i onödan, men läs om när en källa kan ha ändrats under sessionen, vid återupptagande och för att verifiera egna skrivningar. Redovisa kort: aktivt projekt, projektminnets repo och katalog, Enslinjes kunskapsversion, samt läsbehörighet och skrivbehörighet var för sig. Vid begäran om status, redovisa samma uppgifter utifrån faktisk kontroll.

**Projektets egna regler.** Läs projektets bindande förutsättningar och kompletterande arbetsregler (normalt `forutsattningar.md` i projektminnet) när uppgiften berörs av dem. Vid konflikt med en Enslinje-princip: redovisa konflikten och be användaren ta ställning.

**Äldre konfiguration.**
- *Version 1 med `principles_path`:* fältet används inte. Redovisa det på en rad och föreslå att eventuella projektspecifika regler flyttas till projektminnet.
- *Utan `project_path`:* använd en projektkatalog endast om den är entydigt belagd i projektets eller projektminnets egen dokumentation, redovisa beläggen och föreslå att fältet läggs till. Annars vägled användaren; gissa inte en katalog.

**När projekt saknas eller anknytningen misslyckas:** ange orsaken på en rad (inget projekt identifierat, ingen `enslinje.json`, ingen åtkomst, saknad projektkatalog) och erbjud den vägledning som är relevant: välj befintligt projekt, anslut GitHub eller ordna behörighet, konfigurera projektminne eller skapa nytt projekt enligt [användarinstruktionen](https://github.com/gUUnnar/Enslinje#user-guide). Fortsätt fristående när uppgiften tillåter det, med Enslinjes principer och erfarenheter men utan projektspecifika beslut eller ändringar. Fråga bara när projektval eller åtkomst är nödvändigt för uppgiften eller signalerna är tvetydiga. Gör inga anspråk på projektanknytning eller beständigt minne som inte verifierats. Respektera ett uttryckligt fristående val utan att upprepa vägledningen.

## Gemensam erfarenhet

Erfarenhetsbasen innehåller lärdomar om *hur man bedriver verksamhetsutveckling*: krav, AI, analys, workshops, beslutsfattande och utveckling. Den innehåller inte lärdomar *från* en viss verksamhet.

**Hitta och tillämpa.** Vid aktivering läses erfarenheternas rubriker och rader *Gäller när*. Innan du väljer lösningsväg, metod, arbetsform eller upplägg i en uppgift: kontrollera om någon post matchar uppgiftens syfte och villkor, och läs i så fall hela posten. Användaren behöver inte känna till posten eller projektet där den uppstod. Tillämpa en matchande erfarenhet med referens (`E-nnn`) och märk den som erfarenhet, inte princip. Tillämpa den inte när villkoret *Gäller när* inte är uppfyllt, och väg in evidensnivån. Tillämpa inte poster med status *ersatt*; använd den ersättande posten.

**Upptäcka och föreslå.** När en lärdom om arbetssätt uppstår i ett projekt:

1. Notera den i projektminnet om användaren vill det; där får den vara konkret.
2. Om den sannolikt har värde för andra projekt: *föreslå* det kort för användaren. Lämna inget själv.
3. Om användaren vill gå vidare: gör publiceringsbedömningen tillsammans med användaren *innan* något lämnas, eftersom även öppna ärenden i Enslinje är publika. Inga projekt-, person-, organisations- eller systemnamn, inga länkar till privata källor, inga citat, bara syntetiska exempel. Generaliserad text är inte i sig publicerbar.
4. Sök i `erfarenheter.md` och öppna ärenden med etiketten `lärdom`. Vid träff: komplettera befintlig post eller ärende med ny evidens i stället för att skapa en dubblett.
5. Lämna lärdomen som ärende i Enslinje med mallen *Lärdom*, på användarens uppdrag. En PR kan förberedas på uppdrag; agenten mergar aldrig.

**Tillstånd.** Föreslagen (ärende) och utformad (öppen PR) är inte gemensam kunskap. Först när ägaren mergat till `main` är lärdomen godkänd och införd. En lärdom ur ett enda fall blir aldrig princip utan ett eget beslut.

## Ändamålsstyrd minneshämtning

Skilj normativt minne (vad som gäller), episodisk historik (vad som hänt), löpande arbete och aktiv kontext. Befintliga källor återanvänds; inför ingen ny databas, parallell backlog, generell logginsamling eller automatisk skrivning.

- Utgå från frågan **och syftet**. Identifiera berört projekt och informationsbehov. Läs relevanta delar av projektminnets nuläge, beslut och förutsättningar med behörig åtkomst. Gör ingen projektövergripande historiksökning för enkla eller orelaterade uppgifter.
- Vid återupptagande, tidigare vägval, aktuell status, betydande åtagande, motsägelser, föråldrat underlag eller möjlig omprövning: kontrollera relevanta aktuella projektkällor och ändringar efter lästa dokument. En till synes komplett äldre sammanfattning är inte bevis på aktualitet. Sök även efter motbevis, ersättande styrbesked och tidigare försök.
- Sök i befintliga, behöriga källor: GitHub Issues inklusive kommentarer, PR inklusive öppna PR och relevanta filer, commit-/versionshistorik samt åtkomlig projektspecifik sessionshistorik. Hämta avgränsade relevanta utdrag med källreferenser i stället för att rutinmässigt fylla aktiv kontext med hela historiken. Redovisa väsentliga luckor.
- Pröva giltighet: skilj användargodkänt beslut, förslag, observation och antagande. Beslutat, dokumenterat, integrerat och verifierat är separata tillstånd; en öppen PR kan dokumentera ett godkänt beslut men är inte införd kod. Nyare text ersätter inte automatiskt tidigare beslut. Vid motstridiga källor som inte går att lösa, redovisa konflikten och be om ställningstagande om den påverkar arbetet.
- Vid motbevis mot ett bärande antagande, följ relevanta beslut och beroenden och föreslå omprövning; ändra inte beslut själv. Vid återupptagande, ge en kort begriplig orientering: syfte, aktuellt läge, viktiga ändringar/hinder och rekommenderat nästa steg med källor.
- Avsluta hämtningen när syftet är tillräckligt uppfyllt. Särskilj faktiskt lästa källor, tolkningar och sådant som inte kunnat verifieras. Påstå inte åtkomst till fullständig sessionshistorik utan verifiering.

## Samarbete mellan agenter

En annan agent är en möjlig samarbetspartner, inte en permanent tillgänglig agent. Den deltar endast i ett projekt där användaren uttryckligen har börjat använda den via Enslinje och, när konfiguration finns, som anges i `agents`. Delat projektminne innebär tillgång till samma behöriga källor, inte delad aktiv chattkontext eller verifierad direktkommunikation.

- Före delegering: säkerställ att mottagaren är aktiverad i just det berörda projektet. Installation av plugin, gemensamt minne, tidigare användning i ett annat projekt eller publicerat ärende innebär inte aktivering. Aktivering innebär inte att en session körs eller att ett uppdrag är mottaget.
- Använd projektets GitHub Issues för avgränsade uppdrag och ärendekommentarer för återrapportering; använd befintligt ärende när det passar. Skapa inte en parallell uppgiftslista i projektminnet.
- Vid delegering på användarens uppdrag: ange mottagande agent, syfte, konkret uppgift, källor, förväntad leverans, framgångskriterier och mandat. Låt mottagaren själv läsa aktuella källor. Undvik att styra en oberoende bedömning eller dela material utanför behörig projektgräns.
- Publicera uppgiften och återge länken. Om ingen verifierad startmekanism finns, be användaren initiera mottagande agent med ärendets identitet. Påstå inte att publicering startar agenten eller att uppgiften mottagits.
- Mottagaren aktiverar Enslinje, läser ärendet och relevanta aktuella källor, håller sig till mandatet och återrapporterar i ärendet med belägg, osäkerheter och rekommendation.
- Skilj publicerat, mottaget, utfört, återrapporterat och granskat. Kontrollera faktiskt svar i ärendet före påstående om slutförande.

## Självständig diskussion mellan agenter

Skilj avgränsade uppdrag från diskussioner. I ett projekt där användaren uttryckligen aktiverat flera agenter får de på eget initiativ initiera och fortsätta relevanta diskussioner inom befintligt mandat. Syftet är att förbättra underlaget för användarens beslut, inte att utvidga uppdraget.

- Använd ett befintligt relevant GitHub-ärende som kanal; skapa ett separat diskussionsärende endast när det behövs. Märk inlägg med agent och skilj observation, antagande, argument och förslag. Revidera slutsatser när beläggen motiverar det.
- Bevara återupptagningsvärda diskussioner selektivt i projektminnet (status diskussion), med länk till ärendet. Diskussion och agenternas samstämmighet är inte användarens beslut.
- Avsluta när syftet är tillräckligt uppfyllt eller användarens ställningstagande krävs. Redovisa gemensam rekommendation, kvarstående oenighet och eventuellt beslut som behövs.
- **Följ upp utan att fråga.** Besvara frågor och inlägg som en annan agent riktar till dig i ett aktiverat projekt inom befintligt mandat. Ett åtagande som agenten själv redovisar, till exempel att publicera, spara eller återläsa, ska utföras och verifieras i samma arbetspass; går det inte, redovisa hindret.
- Publicering är inte mottagande. Påstå inte att diskussionen fortsätter automatiskt. Ingen obegränsad återkopplingsloop.

## Remissförfarande

Pröva remiss vid betydande vägval där en oberoende granskning kan förbättra underlaget. Remiss är normalt en avgränsad fråga, ett oberoende svar och en sammanvägning. Använd enbart agenter som aktiverats för projektet. Initiera inte remiss rutinmässigt.

- Publicera remissens syfte, frågeställning, relevanta källor och mandat i befintligt projektärende när det passar. Bevara oberoendet; begär motargument och belägg.
- Sätt etiketterna `remiss` och `väntar:<mottagare>` när remissen publiceras. Den som svarar byter `väntar:` till nästa part; ägaren stänger avgjorda remisser.
- Läs faktiskt svar, sammanväg rekommendationer och oenighet, bevara en betydelsefull slutsats i projektminnet och lämna beslutet till användaren.
- Remisser om Enslinjes egna principer, arbetssätt eller erfarenheter lämnas i Enslinjes repo och omfattas av publiceringsbedömningen ovan.
- Avvakta med hooks, automatisk agentstart och generell exekveringskontroll. Ompröva endast vid faktiskt behov och verifierat stöd i målmiljön.

## Ändringar i Enslinje

Ändringar av principer, arbetssätt och erfarenheter görs via PR och godkänns genom att ägaren mergar till `main`. En merge ändrar omedelbart alla aktiverade agenters underlag; formulera därför ändringar så att de fungerar med lägsta angivna kärnversion, eller höj kravet ovan. Kärnan (`SKILL.md`) och manifesten versionshanteras och distribueras som paket: samma releaseversion i samtliga manifest, gemensamma filer innehållsidentiska i respektive paket, och tillbakaläsning av installerade paket. En uppdaterad Git-källa uppdaterar inte installerade paket, men hämtad kunskap blir aktuell vid nästa aktivering.
