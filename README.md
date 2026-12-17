<div align="center">

![Filiaalportaal](docs/readme-banner.svg)

**Vrachtplanning en Kruidvatclub-scanningspercentages op één plek.**

[![Open het Filiaalportaal](https://img.shields.io/badge/Open_het_Filiaalportaal-BA2925?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kv.tijnd.nl/)

[Snel starten](#snel-starten) · [Vrachtplanner](#vrachtplanner) · [Scanningspercentage](#scanningspercentage) · [Beheer](#beheer) · [Updates](#updates)

</div>

---

## Snel starten

1. Open [kv.tijnd.nl](https://kv.tijnd.nl/) en meld je aan met je bestaande portaalaccount.
2. Kies je filiaal als je toegang hebt tot meerdere filialen.
3. Kies **Vrachtplanner** voor de dagelijkse planning of **Scanningspercentage** voor de Kruidvatclub-rapporten, als je daar toegang toe hebt.

Het oude adres `vrachtplanner.tijnd.nl` verwijst door naar het nieuwe. Op het nieuwe adres meld je je één keer opnieuw aan. Voor gebruik van het portaal zelf heb je geen Microsoft-account nodig; dat is alleen relevant voor het koppelen van bronnen.

<details>
<summary><strong>🔔 Meldingen instellen en als app op je beginscherm zetten</strong></summary>

Je kunt het Filiaalportaal op telefoon en desktop als app op je beginscherm zetten en optionele pushmeldingen ontvangen, zonder aparte berichtenapp.

1. Open **Account → Meldingen** in de bovenbalk.
2. Kies **Meldingen inschakelen** om dit apparaat aan te melden voor meldingen van je actieve filiaal.
3. Vink aan welke meldingen je wilt ontvangen (afhankelijk van je rol en rapportrechten):
   - **Dagelijks vrachtoverzicht** — op verwerkingsdagen op je zelfgekozen tijdstip (standaard `07:45`), met verwachte aankomsttijd, aantal colli, berekende eindtijd (of melding als gegevens nog ontbreken) en directe link naar die dagplanning.
   - **Herinnering vrachtregistratie** — voor leidinggevenden en beheerders: op verwerkingsdagen rond de actuele voorspelde eindtijd en nog een tweede keer op een zelf instelbaar tijdstip (standaard `18:00`, met minimaal 60 minuten ertussen) zolang de vracht nog niet klaar is gemeld, met directe link naar die dagplanning. Zodra iemand de eindtijd registreert, vervallen resterende herinneringen voor dat filiaal automatisch.
   - **Vrachtvertraging** — zodra Simacan 20 minuten of meer vertraging meldt.
   - **Capaciteitstekort** — zodra colli en rooster voor een aankomende vrachtdag niet uitkomen.
   - **Nieuwe scanningsrapporten** — zodra de wekelijkse iManage-cijfers binnen zijn.
   - **Bronlogin verlopen** — voor beheerders, als een bron opnieuw aanmelden vraagt.
4. Gebruik **Testmelding sturen** om direct te controleren of meldingen doorkomen. Meldingen bevatten geen medewerkersnamen.
5. Wil je het portaal als app installeren? Gebruik **Installeer als app** in hetzelfde venster (Android/desktop) of tik op iPhone/iPad op **Deel → Zet op beginscherm** en open daarna de app vanaf je beginscherm.

</details>

## Vrachtplanner

Van rooster en vrachtgegevens naar een verwachte eindtijd voor de colli.

1. **Kies je dag** in **Planning**. Selecteer de datum waarop je de vracht verwerkt.
2. **Controleer de invoer** onder **Personeel** en **Vrachtgegevens**.
3. **Bekijk de prognose** onder **Overzicht**. Daar staan ook de verdeling van de bezetting en de opties voor extra inzet.

Klap een functie uit voor de uitleg en gebruiksstappen. Welke knoppen je ziet, hangt af van je rol.

<details>
<summary><strong>📋 Dagplanning en bezetting bekijken</strong></summary>

Open **Planning → Overzicht**. Je ziet het aantal colli, de start van het vullen, de verwachte eindtijd en eventuele waarschuwingen over de bezetting.

- **Berekening bekijken** toont hoe voorbereiding, kassa, pauzes en overig werk meetellen.
- **Aantallen tonen** maakt de verdeling van de capaciteit per tijdvak zichtbaar. Uitgebreidere uitleg vind je overal via de compacte **ⓘ**-knop naast een kop of veld.
- **Vrachtgegevens** bevat het aantal colli, de trolleys en de vroegste start voor de voorbereiding. De verwerkingsdatum kan afwijken van de leverdatum.

</details>

<details>
<summary><strong>👥 Rooster bekijken, aanpassen of terugzetten</strong></summary>

Open **Planning → Personeel** en controleer de diensten en pauzeminuten. Leidinggevenden en beheerders kunnen diensten toevoegen, wijzigen of verwijderen. De prognose verandert direct mee.

Bij een handmatig rooster verschijnt **Gebruik bronrooster** zodra er een geldig WatsOnline-rooster voor die dag beschikbaar is. Klik daarop om de handmatige diensten en pauzes te vervangen door het bronrooster. Dezelfde knop staat bij **Vrachtgegevens**. Een bronverversing alleen laat handmatige wijzigingen staan.

</details>

<details>
<summary><strong>⏱️ Een streeftijd zetten en extra inzet berekenen</strong></summary>

1. Vul in **Overzicht** bij **Streeftijd colli klaar** de gewenste eindtijd in. Deze tijd wordt voor de geselecteerde vrachtdag opgeslagen.
2. Als het rooster tekortschiet of de streeftijd buiten bereik ligt, open je **Extra inzet berekenen**.
3. Het venster begint bij het kleinste aantal extra medewerkers waarvoor het een passend tijdvak vindt. Verschuif de regelaar om te zien welk tijdvak en welke eindtijd bij een ander aantal horen.
4. Kies **Oproep bekijken** om de tekst te lezen, of **Kopieer oproep** om die in de groepsapp te plakken.

Bij een lege streeftijd gebruikt de berekening het einde van de laatste dienst. Ze zoekt vanaf dat doel in kwartierstappen terug en stopt zodra een tijdvak voldoet. Wil je gericht in de ochtend klaar zijn, kies dan een ochtendtijd als doel. De berekening zoekt één gezamenlijk blok van maximaal zes uur per extra medewerker en slaat het voorstel niet op in het rooster.

</details>

<details>
<summary><strong>🚚 Vrachtaankomst en bronstatus lezen</strong></summary>

Bij **Vrachtaankomst** zie je de geplande tijd, het levervenster, de ETA en de werkelijke aankomst zodra die beschikbaar zijn. Met een werkelijke aankomst én een levervenster toont de planner of de levering vóór, binnen of na het venster viel.

Onder **Vrachtgegevens** staan de bronstatussen voor Simacan, WatsInStore en WatsOnline. Bij een storing kan de planner opgeslagen waarden blijven tonen, met hun laatste succesvolle ophaaltijd. Beheerders kunnen **Bronnen verversen** of via **Beheer → Bronnen** opnieuw aanmelden als de betreffende bron dat vraagt.

</details>

<details>
<summary><strong>💬 Planning delen via WhatsApp</strong></summary>

Open **WhatsApp-bericht maken** in het overzicht. Kies **Kort** voor de belangrijkste tijden en colli, of **Uitgebreid** voor voorbereiding, start vullen en eventueel trolleywerk. Het voorbeeld werkt direct bij.

Vink **Link naar deze planning toevoegen** aan als je de filiaal- en datumlink wilt meesturen. Klik op **Kopieer bericht** en plak het in WhatsApp.

</details>

<details>
<summary><strong>✅ Vracht klaar melden en terugkijken</strong></summary>

Leidinggevenden en beheerders klikken op **Vracht klaar**, controleren de werkelijke eindtijd en kunnen het aantal gereedgemaakte trolleys invullen. Bij de registratie bewaart de server de berekende prognose, het rooster, de normen en de gebruikte brongegevens. Correcties vragen om een reden en worden aan de historie toegevoegd.

Beheerders openen **Historie & analyse** voor drie tabbladen (**Overzicht**, **Analyse** en **Medewerkers**) met snelle periodeknoppen (`30 dgn`, `90 dgn`, `Dit jaar`, `Alle dagen`) en aangepaste datumkeuze:

- **Overzicht** — toont vier kern-KPI’s (gemiddelde afwijking, betrouwbaarheid binnen ±15/±30/±60 min, historisch effectief tempo t.o.v. de huidige dagnorm en gemiddelde werkelijke eindtijd), een interactieve grafiek **Verloop per vrachtdag** (wissel tussen **Afwijking**, **Eindtijden** en **Tempo**; klik of tik op een vrachtdag voor details), een vergelijking **Per vrachtdag** (per weekdag), **Model & norminzicht** en de filterbare lijst met **Geregistreerde vrachtdagen** inclusief details, brongegevens en correcties.
- **Analyse** — biedt verdiepende inzichten over een instelbaar aantal vrachten: **Colli en effectieve werktijd** met de huidige dagnorm als referentielijn, **Vrachtgrootte & uitloop** (kleine, gemiddelde en grote vrachten), **Normversies vergeleken**, **Aankomst vs. eindtijd (Simacan)** waar beschikbaar en optioneel **Inhoud-1**.
- **Medewerkers** — toont (alleen wanneer ingeschakeld voor het filiaal) één gecombineerd **Overzicht per medewerker** met inline afwijkingsbalk (links eerder klaar, rechts later klaar), gemiddelden met en zonder overlap, dagparen-uitkomst en sortering op **Naam** of **Afwijking**; klik of tik op een medewerker voor de detailgrafieken. Deze functie staat standaard uit zolang gebruik van persoonsgebonden gegevens niet is goedgekeurd. Na goedkeuring kan een platformbeheerder dit per filiaal aan- of uitzetten via **Beheer → Filialen**.

De periodefilter geldt ook voor CSV- en JSON-exports. De databasebackup omvat alle opgeslagen dagen van het actieve filiaal, zonder accounts of wachtwoorden. Normen worden nooit automatisch aangepast.

</details>

## Scanningspercentage

Open **Scanningspercentage** via het menu. Dit dashboard toont de Kruidvatclub-weekscores van het gekozen filiaal. Welke onderdelen je ziet, hangt af van je rapportrechten.

<details>
<summary><strong>📈 De weekscore, kanalen en trends bekijken</strong></summary>

- Gebruik de weekknoppen (`‹`/`›`) of de weekkiezer bovenaan om snel tussen beschikbare rapportweken te wisselen. Op mobiel staat er een compacte weekbalk met een knop **Kies** om een andere week of ander filiaal te kiezen; uitgebreide toelichtingen, CUM-vergelijkingen en brongegevens open je per onderdeel via **`ⓘ`** of uitklapknoppen.
- De **Filiaalscore** is scanning op omzet (omzet klantenkaart ÷ totale omzet, inclusief het iManage-verschil in gescande kaarten t.o.v. budget). De **kassa- en kanaalscores** komen uit het iManage-caissièrerapport, met het aantal transacties (bonnen) als volume. Het dashboard toont geen omzetbedragen.
- **Bemande kassa’s vs. Zelfscan (SCO)** — bij filialen met zelfscan staat één compacte vergelijking met officiële iManage-scores, transactievolumes, volume-aandeel en het onderlinge verschil. Filialen zonder zelfscan zien deze SCO-onderdelen niet.
- **Verloop per week** — één strakke, analytische grafiek over de volle breedte die automatisch een passende standaardperiode kiest op basis van de beschikbare historie (zoals **Alle (6 wk)**, **4 wk** of **12 wk**, naast **26 wk** en **Jaar**) met aan- en uitzetbare lijnen voor **Filiaalscore (omzet)**, **Filiaalbudget** en (bij filialen met zelfscan) **Bemande kassa’s** en **Zelfscan (SCO)**. Alle belangrijke weekpercentages zijn direct bij de datapunten afleesbaar (zonder overlap); beweeg met de muis over een week of tik erop voor een interactieve tooltip met exacte scores, verschil t.o.v. budget, transacties en (waar aanwezig) het SCO-aandeel. Ontbrekende weken blijven leeg.
- **Uitgegeven kaarten** toont de nieuw uitgegeven klantenkaarten van de gekozen week en het cumulatieve totaal.

</details>

<details>
<summary><strong>🏅 Hall of Fame en ranglijsten lezen</strong></summary>

- Direct onder de KPI-kaarten staat het **Hall of Fame**-podium over de volle breedte met de exacte 4-weekse periode (bijv. *W46 t/m W49*) voor medewerkers die alle vier weken actief waren op bemande kassa's (≥25 transacties per week).
- Daaronder staan de **Ranglijsten** op volle breedte met wissel tussen **week** en **jaar**. De weekranglijst gebruikt per caissière het officiële weektotaal (**Totaal**) uit iManage (alleen bemande kassa's) en houdt **CUM** apart. Lange lijsten tonen de top 8 direct met een knop om alle overige caissières open te klappen.
- Individuele kassascores, ranglijsten en streaks per medewerker horen bij de afzonderlijke toegang tot individuele gegevens. Houd bij het interpreteren van hoge of lage percentages rekening met het volume en het aantal beschikbare weken.

</details>

<details>
<summary><strong>🎯 Dagpatroon en Coachen &amp; complimenteren</strong></summary>

Met toegang tot individuele kassascores toont het dashboard twee aparte, overzichtelijke kaarten voor de gekozen week:

- **Dagpatroon kassa’s** — toont als zelfstandig blok het daggewogen percentage en aantal transacties per dag van de week (en bij filialen met zelfscan direct per weekdag ook de SCO-score).
- **Complimenten · Grootste stijgers** — licht tot drie collega's uit die minstens +1,0 procentpunt hoger scoorden dan hun eigen jaargemiddelde (**CUM**, bij ≥25 transacties).
- **Coachen · Onder weekbudget** — toont wie onder de filiaalbudget-richtlijn bleef (≥25 transacties) met een patroonlabel (*Incidenteel*, *Stijgend*, *Dip t.o.v. CUM* of *Structureel*), de zwakste werkdag en een indicatieve vuistregel bij gemiddelde bonwaarde (of *bijna op richtlijn* bij kleine verschillen).

</details>

<details>
<summary><strong>📲 Resultaten als WhatsApp-teamposter delen</strong></summary>

Je hoeft niet alle collega's toegang tot het dashboard te geven om wekelijks of maandelijks de resultaten te delen:

1. Klik bovenaan in **Scanningspercentage** op **Deel poster**.
2. Kies **Week** of **4 weken**, kies **Licht** (standaard) of **Donker** en bepaal of je **Met namen** of **Anoniem** wilt delen.
3. De poster (scherp 4:5 PNG-formaat) toont in één oogopslag de filiaalscore t.o.v. budget, uitgegeven kaarten, team op budget, compacte Kassa vs. Zelfscan (alleen bij SCO-filialen), het Top 3- of Hall of Fame-podium, de grootste stijgers t.o.v. eigen CUM en een mini-trendlijn van de laatste weken — bewust zonder coachlijst of laagste scorenden.
4. Gebruik **Deel via WhatsApp** (op telefoon), **Kopieer afbeelding** (direct plakken in WhatsApp Web) of **Download PNG**, en kopieer zo gewenst de korte **Begeleidende tekst** erbij.

</details>

<details>
<summary><strong>🔄 Ontbrekende of nog niet vernieuwde rapporten</strong></summary>

iManage levert het filiaaltotaal en het rapport per caissière afzonderlijk. Die kunnen op verschillende momenten beschikbaar zijn. Een lege week betekent niet automatisch dat er niets is gescand. Is een rapport nog niet zichtbaar? Controleer de bronstatus met je beheerder.

</details>

## Beheer

Via de horizontale navigatiebalk bovenin wissel je snel tussen **Overzicht** (met live statuskaarten en eventuele meldingen voor bronnen of systeemcontroles), **Filialen** (of **Mijn filiaal**), **Rekeninstellingen**, **Bronnen**, **Gebruikers** en **Systeemstatus**.

<details>
<summary><strong>🔗 Bronnen aanmelden (Microsoft-bronnen &amp; WatsOnline) en iManage-imports beheren</strong></summary>

1. Kies eerst het juiste filiaal en open **Beheer → Bronnen**.
2. Optioneel (eenmalig): stel onder **Beheer → Filialen → Bronkoppeling** het **Microsoft-account voor bronnen** in zodat dit bij aanmelden automatisch wordt ingevuld (wachtwoorden worden nooit opgeslagen).
3. Tik op **Aanmelden bij Microsoft-bronnen**. De echte Microsoft-aanmeldpagina opent op telefoon direct in mobiel formaat. Vul je wachtwoord in via **Invoeren &amp; doorgaan** en kies met één tik voor telefonische verificatie (**Bellen naar …**), terwijl alle overige MFA-opties op het scherm beschikbaar blijven.
4. Zodra de aanmelding gelukt is, verbindt en controleert het portaal **Simacan**, **Colli (WatsInStore)** én **iManage** automatisch en start direct de verversing — handmatig klikken op **Klaar en controleren** is normaal niet meer nodig. Ook bij latere iManage-imports wordt een nog geldige Microsoft-sessie stil hergebruikt.
5. Voor **Rooster · WatsOnline** (meestal een eigen account los van Microsoft) gebruik je **Inloggen bij WatsOnline**. Ook dit sluit en ververst automatisch zodra het rooster laadt.
6. Met **Haal weekrapporten op** kan een bevoegde beheerder voor iManage ook een specifieke week aanvragen of opnieuw ophalen om een opgeslagen week bij te werken; als ophalen mislukt blijven bestaande gegevens behouden. Ontbrekende eerdere weken worden bij automatisch ophalen dagelijks opnieuw geprobeerd. Voor de status per bron ga je naar **Beheer → Systeemstatus → Bronstatus**.

De twee scanningsrapporten worden afzonderlijk verwerkt. iManage bepaalt welke weken nog beschikbaar zijn voor import. Het eigen portaalaccount en de bronaanmelding staan los van elkaar.

</details>

<details>
<summary><strong>🛡️ Rapportrechten per filiaal beheren</strong></summary>

Platformbeheerders openen **Beheer → Gebruikers** en gaan bij het gewenste account naar **Scanningsrechten per filiaal**. Daar staan twee afzonderlijke opties:

- **Filiaaltotalen bekijken** geeft toegang tot de resultaten van het filiaal.
- **Individuele kassascores bekijken** is een extra recht voor persoonsgebonden uitsplitsingen.

Geef gebruikers alleen de toegang die ze nodig hebben voor het juiste filiaal. Een rol voor vrachtplanning geeft niet automatisch toegang tot individuele kassascores. Deel screenshots of exports met medewerkersgegevens niet buiten de bevoegde groep.

</details>

<details>
<summary><strong>⚙️ Rekeninstellingen, filialen, gebruikers en systeemstatus beheren</strong></summary>

Onder **Beheer → Rekeninstellingen** staan tempo, kassacapaciteit, **Voorbereiding & overig** en winkeltijden overzichtelijk in afzonderlijke kaarten (met bovenin snelle onderwerpfilters). Wijzigingen worden automatisch opgeslagen voor het actieve filiaal. Bij **Kassa opmaken** vul je klokminuten in; de planner reserveert twee medewerkers tegelijk, dus 30 minuten kost samen één persoonuur. Trek dat alleen van **Overig werk** af als het daar al in zat.

Onder **Beheer → Filialen** (of **Mijn filiaal**) stel je lever- en verwerkingsdagen van maandag t/m zondag in, reguliere openingstijden per weekdag en de bronkoppeling. Bij **Gebruikers** filter en beheer je accounts, rollen, actieve toegang en wachtwoorden. Onder **Systeemstatus** controleer je database-integriteit, worker, bronstatus en download je met één knop een databasebackup van het actieve filiaal. Onder **Account** kies je lichte of donkere modus; bij aanmelden kun je kiezen om 30 dagen aangemeld te blijven op dat apparaat.

</details>

<details>
<summary><strong>🔑 Medewerkers uitnodigen en zelf hun wachtwoord laten kiezen</strong></summary>

1. Open **Beheer → Gebruikers → Medewerker uitnodigen**. Kies een gebruikersnaam, rol en filiaal.
2. Klik op **Maak uitnodigingslink** en deel de link en de gebruikersnaam privé met de medewerker.
3. De medewerker opent de link, kiest een wachtwoord en meldt zich daarna aan. Het account wordt aangemaakt zodra het wachtwoord is opgeslagen.

Voor een bestaand actief account gebruik je **Account bewerken → Wachtwoord resetten → Maak resetlink**. Zodra de medewerker een nieuw wachtwoord opslaat, worden bestaande sessies van dat account ingetrokken. Beide links werken één keer en zijn 24 uur geldig. Maak voor dezelfde gebruiker een nieuwe link om de vorige te vervangen.

</details>


## Wie kan wat?

De rollen hieronder gaan over het portaal en de vrachtplanning. Voor scanningsrapporten gelden daarnaast de aparte rapportrechten per filiaal.

👁️ **Verkoopmedewerker** — Compact of uitgebreid alleen-lezen overzicht, afhankelijk van het account.

📋 **Leidinggevende** — Dagplanning en rooster aanpassen, planning delen en vrachtafhandeling registreren of corrigeren.

🏪 **Filiaalmanager** — Ook bronverversing en bronaanmelding, rekeninstellingen, historie en gebruikersbeheer voor het eigen filiaal.

🗂️ **Platformbeheerder** — Ook filialen aanmaken en filiaaloverstijgend beheren.

---

## Hoe rekent de planner?

<details>
<summary><strong>⏱️ Tempo, pauzes en kassa</strong></summary>

- **Vrachttempo** — Standaard 80 colli per persoonuur vóór 18:00 en 100 vanaf 18:00. Beide zijn instelbaar.
- **Pauzes en kassa** — Pauzes worden geschat binnen de dienst en vanaf 10:00. De kassa gebruikt tijdens openingstijd standaard 0,50 medewerker tot 12:00 en daarna 0,75.

</details>

<details>
<summary><strong>📦 Kassa-opmaak, voorbereiding en overig werk</strong></summary>

- **Kassa-opmaak** — Bij een ingestelde duur zoekt de planner het eerste aaneengesloten blok waarin twee medewerkers beschikbaar zijn. Met 0 minuten staat deze taak uit.
- **Binnenhalen en splitsen** — Standaard 30 minuten met twee vrije medewerkers. Met minder beschikbare medewerkers duurt de voorbereiding naar verhouding langer. Het vullen begint zodra de voorbereiding klaar is en er vulcapaciteit beschikbaar is.
- **Overig werk** — Standaard één persoonuur, zo vroeg mogelijk ingepland. Tijdens het splitsen komt dit werk bij andere vrije medewerkers terecht. Resterend werk kan het vullen uitstellen.

</details>

<details>
<summary><strong>🛒 Trolleywerk</strong></summary>

- **Trolleywerk** — Schatting van 15 persoonsminuten per trolley. De weergegeven eindtijd geldt voor de colli.

</details>

De prognose gebruikt geplande inzet en geschatte pauzes. Werkelijk verwerkte colli, individuele werksnelheid en verschillen in vrachtmix worden niet gemeten. Bij onvoldoende bezetting toont de planner een tekort. Een eventuele uitloopprognose gaat uit van dezelfde vulbezetting na de laatste dienst.


---

## Updates

Tijden zijn in Nederlandse tijd (Europe/Amsterdam).

| Datum | Tijd | Wat is er veranderd? |
| --- | --- | --- |
| 17 dec 2026 | 15:41 | **Beheer** volledig herontworpen in dezelfde stijl als de rest van het Filiaalportaal: één horizontale navigatiebalk voor **Overzicht**, **Filialen**, **Rekeninstellingen**, **Bronnen**, **Gebruikers** en **Systeemstatus**, een nieuw live **Beheer → Overzicht** met statuskaarten en waarschuwingen, overzichtelijkere kaarten voor weekdagen, bronstatussen, gebruikers en databaseback-ups, en volledige mobiele en donkere ondersteuning. |
| 15 dec 2026 | 10:32 | Het volledige Filiaalportaal opgeschoond voor meer visuele rust en minder scrollen (vooral op mobiel): overbodige ondertitels, herhalingen en vanzelfsprekende hulpteksten zijn verwijderd en uitgebreidere toelichtingen zijn verplaatst naar compacte informatieknoppen (**ⓘ**) en inklapbare secties op Vrachtplanner, Scanningspercentage, Historie & analyse, Rekeninstellingen, Gebruikers, Filialen, Bronnen en Meldingen. |
| 14 dec 2026 | 23:55 | Nieuw optioneel meldingstype **Herinnering vrachtregistratie** onder **Account → Meldingen** (voor leidinggevenden en beheerders): stuurt op verwerkingsdagen een herinnering rond de actuele voorspelde eindtijd en een tweede herinnering op een zelf instelbaar tijdstip (standaard `18:00`, met minstens 60 min ertussen) zolang de vracht nog niet klaar is gemeld, met directe link naar die dagplanning; zodra iemand de vracht registreert vervallen resterende herinneringen direct. |
| 14 dec 2026 | 22:25 | **Bronnen aanmelden** sterk vereenvoudigd en mobielvriendelijker gemaakt: één **Aanmelden bij Microsoft-bronnen** verbindt en controleert Simacan, Colli (WatsInStore) en iManage automatisch zonder op *Klaar en controleren* te klikken, met per filiaal instelbaar Microsoft-account, mobiele weergave van de echte Microsoft-pagina, één prominente knop voor telefonische MFA (**Bellen naar**) met behoud van overige opties, stille SSO-verversing voor iManage en automatische afronding bij WatsOnline. |
| 14 dec 2026 | 21:22 | Tabblad **Medewerkers** in Historie & analyse vereenvoudigd door de losse afwijkingsgrafiek en medewerkerstabel samen te voegen tot één overzichtskaart met inline balken, sorteermogelijkheid (**Naam** / **Afwijking**) en compacte mobiele kaarten zonder dubbele informatie. |
| 14 dec 2026 | 21:07 | **Historie & analyse** volledig herontworpen in lijn met de Vrachtplanner en Scanningspercentage: snelle periodeknoppen (`30 dgn`, `90 dgn`, `Dit jaar`, `Alle dagen`), vier overzichtelijke KPI-kaarten met nauwkeurigheidsbalk en effectief tempo t.o.v. norm, interactieve grafiek **Verloop per vrachtdag** (`Afwijking`, `Eindtijden`, `Tempo`) met klikbare details, **Per vrachtdag**-vergelijking, **Model & norminzicht**, verdiepende analyses (vrachtgrootte, normversies, Simacan-aankomst en colli vs. werktijd met normlijn), filterbare registraties en een moderne mobiele weergave in lichte en donkere modus. |
| 14 dec 2026 | 17:26 | **Deel poster** toegevoegd aan Scanningspercentage: maak in één klik een scherpe, motiverende 4:5 **WhatsApp-teamposter** (week- of 4-wekenoverzicht, licht of donker, met namen of anoniem) met filiaalscore, budget, nieuwe kaarten, team op budget, compacte Kassa vs. Zelfscan (bij SCO), Top 3-podium, grootste stijgers, mini-trendlijn en begeleidende WhatsApp-tekst — direct deelbaar, te kopiëren of te downloaden als PNG. |
| 14 dec 2026 | 16:18 | Mobiele weergave van **Scanningspercentage** mobile-first herontworpen met compacte weekbalk (uitklapbare week-/filiaalkiezer), duidelijkere KPI-hiërarchie, grotere en beter leesbare teksten en grafieklabels, een overzichtelijk dagpatroon per weekdag en uitklapbare uitleg (`ⓘ`), CUM-details en brongegevens (desktopweergave ongewijzigd). |
| 14 dec 2026 | 15:57 | **Verloop per week** vernieuwd naar een strakke analytische grafiek met dunnere lijnen, subtielere punten, directe percentages bij alle datapunten (slim gepositioneerd zonder overlap), strakkere Y-asschaal, zonder vlakvulling of SCO-aandeel onder de X-as, betere schaling per schermformaat en interactieve weektooltips bij aanwijzen of tikken. |
| 14 dec 2026 | 15:40 | De grafiek **Verloop per week** rustiger en overzichtelijker gemaakt bij filialen met zelfscan (eindlabels zonder overlap bij meerdere lijnen, weeklabels zodra je één lijn kiest) en voorzien van een slimme standaardperiode op basis van de beschikbare historie (zoals **Alle (6 wk)**). |
| 14 dec 2026 | 15:28 | **Verloop per week** in Scanningspercentage samengevoegd tot één overzichtelijke grafiek over de volle breedte met gedeelde periodefilter (`4 wk`, `12 wk`, `26 wk`, `Jaar`) en afzonderlijk aan- en uitzetbare lijnen voor filiaalscore, bemande kassa's, zelfscan (bij SCO-filialen) en filiaalbudget. |
| 14 dec 2026 | 15:15 | **Scanningspercentage** verder opgeschoond en compacter gemaakt: minder dubbele cijfers, **Hall of Fame**-podium prominent over de volle breedte met duidelijke weekperiode, **Ranglijsten** op volle breedte, compacte grafieken naast elkaar, zelfstandig **Dagpatroon**, aangescherpte statistische uitleg (omzet vs. transactievolume) en korter scrollen op mobiel. |
| 14 dec 2026 | 14:55 | Volledig vernieuwd **Scanningspercentage**-dashboard met compacte weeknavigatie (`‹`/`›`), helder onderscheid tussen scanning op omzet en op transacties, prominente vergelijking **Bemande kassa’s vs. Zelfscan (SCO)** (inclusief volume-aandeel, verschil en historische kanaaltrend bij filialen met zelfscan), compactere ranglijsten en een vernieuwde **Coachen & complimenteren**-weergave in lichte en donkere modus. |
| 14 dec 2026 | 14:20 | iManage-import van Scanningspercentage verbeterd voor filialen met zelfscan (SCO) en voor het betrouwbaarder ophalen van eerdere rapportweken. |
| 14 dec 2026 | 10:10 | Volledig herontwerp van de Vrachtplanner (**Overzicht**, **Personeel** en **Vrachtgegevens**) met moderne kaarten, duidelijke statuskleuren, snelle dagwissel-knoppen (`‹`/`›`) tussen verwerkingsdagen en een compacte mobiele weergave in lichte en donkere modus. |
| 14 dec 2026 | 09:33 | Optionele dagelijkse pushmelding op verwerkingsdagen toegevoegd onder **Account → Meldingen** (standaard `07:45`, per gebruiker instelbaar) met aankomsttijd, aantal colli, berekende eindtijd en directe link naar de dagplanning. |
| 14 dec 2026 | 01:17 | Scanningspercentage opent voortaan automatisch op de meest recente beschikbare rapportweek en schakelt pas over naar de nieuwe week zodra dat rapport binnen is. |
| 14 dec 2026 | 01:05 | Scanningspercentage uitgebreid met de kaart **Coachen & complimenteren** (stijgers t.o.v. eigen CUM, coachfocus, dagpatroon en optioneel zelfscan); **Account → Meldingen** toegevoegd voor optionele pushmeldingen en installatie als app op telefoon of desktop. |
| 14 dec 2026 | 00:22 | Scanningspercentage toont nu ook de filiaalnaam in de kop en de donkere modus start zonder kleurflits. |
| 13 dec 2026 | 22:33 | Overzichtelijkere beheerschermen voor **Gebruikers**, **Systeemstatus** en **Filialen**; **Scanningspercentage** volgt nu zowel lichte als donkere modus. |
| 13 dec 2026 | 22:21 | WatsOnline kiest nu automatisch de juiste roosterweek op basis van de verwerkingsdatum. |
| 13 dec 2026 | 22:08 | **Beheer → Bronnen** vernieuwd met statusbadges en gescheiden blokken voor Vrachtplanner-bronnen en iManage. |
| 13 dec 2026 | 21:57 | De weekranglijst gebruikt per caissière het officiële **Totaal** uit iManage (**CUM** blijft apart); handmatig opnieuw ophalen kan bestaande weken bijwerken en diverse bron- en planningsmeldingen zijn verbeterd. |
| 5 dec 2026 | Onbekend | Het Filiaalportaal verhuist naar [kv.tijnd.nl](https://kv.tijnd.nl/). Links op het oude adres verwijzen door. |
| 5 dec 2026 | Onbekend | Scanningspercentage toegevoegd aan de bestaande navigatie, met iManage als bron, week- en jaaroverzichten en afzonderlijke rapportrechten. |

<details>
<summary><strong>🕘 Eerdere updates van de Vrachtplanner</strong></summary>

Tijden zijn in Nederlandse tijd. Het overzicht begint bij de opening van de openbare gids op 13 november en bevat ook de live updates van die dag.

| Datum | Tijd | Wat is er veranderd? |
| --- | --- | --- |
| 20 nov 2026 | 15:21 | Medewerkers toont een staafgrafiek met de gemiddelde normafwijking op dagen met overlap. |
| 20 nov 2026 | 15:15 | Platformbeheerders kunnen de medewerkersanalyse per filiaal aan- en uitzetten. |
| 20 nov 2026 | 15:00 | Het tabblad Medewerkers vervangt de fictieve demo. Persoonsgebonden analyse blijft uitgeschakeld. |
| 20 nov 2026 | 12:45 | Beheerders kunnen onder Historie & analyse dagparen en onzekerheid verkennen met fictieve medewerkers en vrachtdagen. |
| 14 nov 2026 | 00:04 | Dit updateoverzicht toegevoegd aan de gebruikersgids. |
| 13 nov 2026 | 23:09 | De gebruikersgids is openbaar beschikbaar en kan worden gedeeld. |
| 13 nov 2026 | 22:53 | Medewerkers kunnen zelf hun wachtwoord kiezen via een eenmalige uitnodigings- of resetlink. |
| 13 nov 2026 | 22:27 | Extra inzet heeft een schuifregelaar. **Gebruik bronrooster** staat ook onder **Personeel**. |
| 13 nov 2026 | 22:17 | Streeftijd per vrachtdag, voorstellen voor extra inzet en een kopieerbare groepsoproep toegevoegd. Opgeslagen brongegevens blijven zichtbaar bij een storing. Bij aankomst staat of de vracht binnen het levervenster viel. |
| 13 nov 2026 | 21:57 | De voorbereiding begint volgens het rooster. Het overzicht toont de berekende starttijd als er geen aankomsttijd beschikbaar is. |
| 13 nov 2026 | 21:47 | WhatsApp krijgt een korte en uitgebreide versie, een voorbeeld en een optionele link. |
| 13 nov 2026 | 21:32 | De uitleg staat direct onder **Overig werk** en **Kassa opmaken**. |
| 13 nov 2026 | 21:28 | De planner reserveert twee medewerkers tegelijk voor kassa-opmaak. |
| 13 nov 2026 | 21:25 | Kassa-opmaak kreeg een eigen instelling bij **Voorbereiding en overige werkzaamheden**. |

</details>

