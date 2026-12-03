# Spiel des Jahres and Kennerspiel des Jahres winners: implementation resources

Compiled December 2026, up to and including the 2026 awards.

**About the links.** Only GitHub links were opened and checked. All other links (publisher PDFs, BoardGameGeek, Wikipedia, retailer copies) were taken from search results and **have not been opened**: the research environment could reach only GitHub. Check a PDF before relying on it. Links marked *third-party* are rulebooks hosted by retailers or archives rather than the publisher; check which edition they describe.

**Fit**, for a turn-based planning framework such as TAG:
- **A**: turn-based and discrete; chance and hidden information can be modelled directly.
- **B**: implementable, but needs simultaneous or hidden-commit moves, a lot of card or scenario content, or real-time play serialised into turns.
- **C**: built around language, pictures, physical dexterity or narrative reading. Unsuitable unless the agents are LLMs or VLMs.

---

## 1. Spiel des Jahres winners

| Year | Game (English title) | Designer(s) | In TAG | Fit |
|---|---|---|---|---|
| 1979 | Hase und Igel (Hare & Tortoise) | David Parlett | **Yes** (`hareandtortoise`) | A |
| 1980 | Rummikub | Ephraim Hertzano | | A (huge action space) |
| 1981 | Focus | Sid Sackson | | A |
| 1982 | Sagaland (Enchanted Forest) | Alex Randolph, Michel Matschoss | | A (memory) |
| 1983 | Scotland Yard | Projekt Team III | | A |
| 1984 | Dampfross (Railway Rivals) | David G. Watts | | A (map data) |
| 1985 | Sherlock Holmes Criminal-Cabinet (Consulting Detective) | Edwards, Goldberg, Grady | | C |
| 1986 | Heimlich & Co. (Under Cover) | Wolfgang Kramer | | A |
| 1987 | Auf Achse | Wolfgang Kramer | | A |
| 1988 | Barbarossa | Klaus Teuber | | C (clay modelling) |
| 1989 | Café International | Rudi Hoffmann | | A |
| 1990 | Adel verpflichtet (Hoity Toity) | Klaus Teuber | | B (simultaneous) |
| 1991 | Drunter & Drüber (Wacky Wacky West) | Klaus Teuber | | A |
| 1992 | Um Reifenbreite | Rob Bontenbal | | A |
| 1993 | Bluff (Liar's Dice) | Richard Borg | Close (`perudo`) | A |
| 1994 | Manhattan | Andreas Seyfarth | | A |
| 1995 | Die Siedler von Catan (Catan) | Klaus Teuber | **Yes** (`catan`) | A |
| 1996 | El Grande | Wolfgang Kramer, Richard Ulrich | | B (simultaneous) |
| 1997 | Mississippi Queen | Werner Hodel | | A |
| 1998 | Elfenland | Alan R. Moon | | A |
| 1999 | Tikal | Wolfgang Kramer, Michael Kiesling | | A |
| 2000 | Torres | Wolfgang Kramer, Michael Kiesling | | A |
| 2001 | Carcassonne | Klaus-Jürgen Wrede | | A |
| 2002 | Villa Paletti | Bill Payne | | C (dexterity) |
| 2003 | Alhambra | Dirk Henn | | A |
| 2004 | Zug um Zug (Ticket to Ride) | Alan R. Moon | | A |
| 2005 | Niagara | Thomas Liesching | | B (simultaneous) |
| 2006 | Thurn und Taxis | Karen & Andreas Seyfarth | | A |
| 2007 | Zooloretto | Michael Schacht | | A |
| 2008 | Keltis | Reiner Knizia | | A |
| 2009 | Dominion | Donald X. Vaccarino | **Yes** (`dominion`) | A |
| 2010 | Dixit | Jean-Louis Roubira | | C (pictures) |
| 2011 | Qwirkle | Susan McKinley Ross | | A |
| 2012 | Kingdom Builder | Donald X. Vaccarino | | A |
| 2013 | Hanabi | Antoine Bauza | **Yes** (`hanabi`) | A |
| 2014 | Camel Up | Steffen Bogen | | A |
| 2015 | Colt Express | Christophe Raimbault | **Yes** (`coltexpress`) | A |
| 2016 | Codenames | Vlaada Chvátil | | C (words) |
| 2017 | Kingdomino | Bruno Cathala | | A |
| 2018 | Azul | Michael Kiesling | | A |
| 2019 | Just One | Ludovic Roudy, Bruno Sautter | | C (words) |
| 2020 | Pictures | Christian Stöhr, Daniel Döhring | | C (pictures) |
| 2021 | MicroMacro: Crime City | Johannes Sich | | C (visual search) |
| 2022 | Cascadia | Randy Flynn | | A |
| 2023 | Dorfromantik: The Board Game | Michael Palm, Lukas Zach | | A (campaign) |
| 2024 | Sky Team | Luc Rémond | | A |
| 2025 | Bomb Busters | Hisashi Hayashi | | A |
| 2026 | Dito! (JinxO) | Martin Ang | | C (words) |

## 2. Kennerspiel des Jahres winners (since 2011)

| Year | Game (English title) | Designer(s) | In TAG | Fit |
|---|---|---|---|---|
| 2011 | 7 Wonders | Antoine Bauza | **Yes** (`wonders7`) | A |
| 2012 | Village | Inka & Markus Brand | | A |
| 2013 | Die Legenden von Andor (Legends of Andor) | Michael Menzel | | B (scenario content) |
| 2014 | Istanbul | Rüdiger Dorn | | A |
| 2015 | Broom Service | Andreas Pelikan, Alexander Pfister | | B (simultaneous) |
| 2016 | Isle of Skye | Andreas Pelikan, Alexander Pfister | | B (simultaneous pricing) |
| 2017 | EXIT: Das Spiel | Inka & Markus Brand | | C (physical puzzles) |
| 2018 | Die Quacksalber von Quedlinburg (The Quacks of Quedlinburg) | Wolfgang Warsch | | A |
| 2019 | Flügelschlag (Wingspan) | Elizabeth Hargrave | | B (≈170 unique card powers) |
| 2020 | Die Crew (The Crew: Quest for Planet Nine) | Thomas Sing | Reuse `tricktaking` | A |
| 2021 | Paleo | Peter Rustemeyer | | B (simultaneous, card content) |
| 2022 | Living Forest | Aske Christiansen | | A |
| 2023 | Challengers! | Johannes Krenner, Markus Slawitscheck | | A |
| 2024 | Daybreak | Matteo Menapace, Matt Leacock | | B (card content) |
| 2025 | The Gang | John Cooper, Kory Heath | | B (real-time chip grabbing) |
| 2026 | Rebirth | Reiner Knizia | | A (rules not read) |

---

## 3. Resources by game: Spiel des Jahres

### 1979 Hase und Igel (implemented)
- Rules: [designer David Parlett's rules page](https://www.parlettgames.uk/haretort/htrules.html), covering all editions, with [variants](https://www.parlettgames.uk/haretort/htvariants.html); [German rules PDF](https://www.spielezar.ch/modules/genzo_zar/views/pdf/spielregeln-hase-und-igel.pdf) (third-party); [Wikipedia](https://en.wikipedia.org/wiki/Hare_and_Tortoise); [BGG](https://boardgamegeek.com/boardgame/361/hare-and-tortoise)
- Code: [software-challenge/backend](https://github.com/software-challenge/backend). The German Software-Challenge school AI competition server has a 2-player Hase und Igel in `games/hui` (Kotlin, 2025) and `.old-plugins/hase_und_igel_2010` (Java); no licence stated. [batscs/hase-und-igel](https://github.com/batscs/hase-und-igel): Java, GPL-3.0.

### 1980 Rummikub
- Rules: [Pagat](https://pagat.com/rummy/rummikub.html), with edition differences; [World Rummikub Championship tournament rules](https://mindsportsolympiad.com/wp-content/uploads/2026/07/Official-Rummikub-Rules.pdf); [Sabra rules](https://fgbradleys.com/wp-content/uploads/rules/Rummikub_Rules.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/811/rummikub)
- Code: [aclonegeek/rummikub](https://github.com/aclonegeek/rummikub): Java, MIT, full game. [gregorias/rummikubsolver](https://github.com/gregorias/rummikubsolver): Haskell ILP solver, GPL-3.0. [mjpieters/RummikubConsole](https://github.com/mjpieters/RummikubConsole): Python solver, MIT.
- Note: 2–4 players; hidden racks. Players may rearrange the whole table, so generating legal moves is a set-partition problem; the solvers above show approaches.

### 1981 Focus
- Rules: [SuperDuperGames PDF](https://www.superdupergames.org/rules/focus.pdf); [Wikipedia](https://en.wikipedia.org/wiki/Focus_(board_game)), detailed enough to implement from; [BGG](https://boardgamegeek.com/boardgame/789/focus)
- Code: student projects only.
- Note: 2–4 players (2 is standard). Deterministic and perfect information, and quick to implement.

### 1982 Sagaland
- Rules: [Ravensburger PDF returned for "Sagaland"; not confirmed to be the right game](https://www.ravensburger.de/spieleanleitungen/ecm/Spielanleitungen/240680_22460_X_DE.pdf); [t-online rules explanation (German)](https://www.t-online.de/spiele/id_100390664/sagaland-anleitung-fuer-das-wuerfel-und-merkspiel.html); [BGG](https://boardgamegeek.com/boardgame/938/enchanted-forest)
- Code: [jahani/EnchantedForest](https://github.com/jahani/EnchantedForest): Java, MIT.
- Note: dice plus memory. An agent with perfect memory trivialises the memory part unless recall is limited.

### 1983 Scotland Yard
- Rules: [Ravensburger UK English rules](https://www.ravensburger.co.uk/gameinstructions/ecm/Spielanleitungen/26646%20anl%202050897.pdf); [Wikipedia](https://en.wikipedia.org/wiki/Scotland_Yard_(board_game)); [BGG](https://boardgamegeek.com/boardgame/438/scotland-yard)
- Data and code: [AlexElvers/scotland-yard-data](https://github.com/AlexElvers/scotland-yard-data) has the board graph (stations and connections). [inejc/scotland-yard](https://github.com/inejc/scotland-yard): Java, MIT, MCTS. [anyc/londonlaw](https://github.com/anyc/londonlaw): Python, GPL-2.0.
- Note: one Mr X against a team of detectives; hidden movement with periodic reveals. A strong partial-observability testbed.

### 1984 Dampfross
- Rules: no free rulebook found. BGG: [Dampfross](https://boardgamegeek.com/boardgame/539), [Railway Rivals](https://boardgamegeek.com/boardgame/460/railway-rivals)
- Code: [DavidBarke/Dampfross](https://github.com/DavidBarke/Dampfross): Java, GPL-3.0. [ondras/hex-maps](https://github.com/ondras/hex-maps): map generator.
- Note: a track-building phase, then dice-driven races. Track drawing has a large action space.

### 1985 Sherlock Holmes Criminal-Cabinet
- Rules: no free rulebook found. [BGG](https://boardgamegeek.com/boardgame/2511/sherlock-holmes-consulting-detective-the-thames-mu)
- Code: map tools only.
- Note: narrative deduction from case texts. Unsuitable unless the agent is an LLM.

### 1986 Heimlich & Co.
- Rules: [English Amigo rules in a University of Waterloo archive](https://cs.uwaterloo.ca/~dtompkin/archive/dtlib/base/Heimlich%20+%20Co.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/382/heimlich-and-co)
- Code: [canzinger/HeimlichAndCo](https://github.com/canzinger/HeimlichAndCo): Java, AGPL-3.0, for the TU Wien Strategy Game Engine, with a report. [t3sse3r4ct/DetectiveGoetzbach](https://github.com/t3sse3r4ct/DetectiveGoetzbach): an MCTS agent for it.
- Note: hidden identities on shared pawns, plus dice. A good inference and bluffing testbed.

### 1987 Auf Achse
- Rules: [Schmidt German rules, 2007 edition](https://www.schmidtspiele.de/files/Produkte/4/49090%20-%20Auf%20Achse/Auf_Achse49090D.pdf); [Brettspielwelt online rules](https://brettspielwelt.de/Hilfe/Anleitungen/AufAchse); [BGG](https://boardgamegeek.com/boardgame/110/auf-achse)
- Code: [KalDev-Games/Auf-Achse](https://github.com/KalDev-Games/Auf-Achse): C#, no licence stated.

### 1988 Barbarossa
- Rules: [English translation](https://world-of-board-games.com.sg/docs/Barbarossa.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/550/barbarossa)
- Code: none.
- Note: players sculpt clay objects for the others to guess. Unsuitable.

### 1989 Café International
- Rules: [Amigo German rules](https://rbs.rdsoft.ch/images/amigo/2620a1/2620a1.pdf) (third-party); [Brettspielwelt English rules](https://www.brettspielwelt.de/Hilfe/Anleitungen/CafeInternational?nation=en); [BGG](https://boardgamegeek.com/boardgame/214/cafe-international)
- Code: none for the board game.

### 1990 Adel verpflichtet
- Rules: [Dutch rules, Alea edition](https://www.spellenlab.be/media/files/4466ec05cb536826ca667735ba73aa99051d7b3b.pdf); [German summary](https://hall9000.de/html/ksr/pdf/adel_verpflichtet_RW); [BGG](https://boardgamegeek.com/boardgame/120/hoity-toity)
- Code: none.
- Note: simultaneous hidden choices of location and action card every round.

### 1991 Drunter & Drüber
- Rules: no free rulebook found. BGG: [Drunter & Drüber](https://boardgamegeek.com/boardgame/20204/drunter-und-druber), [Wacky Wacky West](https://boardgamegeek.com/boardgame/19/wacky-wacky-west)
- Code: student projects only.
- Note: secret target colours, tile laying, and votes on demolition.

### 1992 Um Reifenbreite
- Rules: no free rulebook found. [BGG](https://boardgamegeek.com/boardgame/442/um-reifenbreite)
- Code: none.
- Note: cycling race with card-driven movement and slipstreaming.

### 1993 Bluff
- Rules: no official PDF found. [BGG](https://boardgamegeek.com/boardgame/45/liars-dice)
- Code: OpenSpiel's [`liars_dice`](https://github.com/google-deepmind/open_spiel) (C++, Apache-2.0) is plain Liar's Dice. TAG's `perudo` is close; Bluff adds a bidding board and a star (wild) rule.

### 1994 Manhattan
- Rules: [FoxMind English rules (reissue)](https://foxmind.com/wp-content/uploads/2019/10/Manhattan_Rules_Web.pdf); [1994 Hans im Glück rules](https://world-of-board-games.com.sg/docs/Manhattan.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/199/manhattan)
- Code: small student projects only.

### 1995 Catan (implemented)
- Rules: [Catan 25th-anniversary English rules](https://cdn.shopify.com/s/files/1/0024/8617/3749/files/catan-25th-rules_eng-200313.pdf); [catan.com rules page](https://www.catan.com/understand-catan/game-rules); [BGG](https://boardgamegeek.com/boardgame/13/catan)
- Code: [jdmonin/JSettlers2](https://github.com/jdmonin/JSettlers2): Java, GPL-3.0, robot players. [bcollazo/catanatron](https://github.com/bcollazo/catanatron): Python, GPL-3.0, AI simulator.

### 1996 El Grande
- Rules: [Z-Man rules](https://images.zmangames.com/filer_public/ec/f8/ecf8e954-59b8-4ed4-9b7e-37ebb3458c65/zm7560_el_grande_rules.pdf); [Yucata English rules](https://www.yucata.de/langnet/1/ElGrandeRules.pdf); [BGG](https://boardgamegeek.com/boardgame/93/el-grande)
- Code: none substantial.
- Note: the secret, simultaneous Castillo choices need to be modelled as hidden commits.

### 1997 Mississippi Queen
- Rules: no official PDF. [English fan translation (.docx)](https://www.tesera.ru/images/items/568699/MississippiQueenENGTrans.docx); [RulesPal](https://rulespal.com/mississippi-queen/rulebook); [BGG](https://boardgamegeek.com/boardgame/256/mississippi-queen)
- Code: [software-challenge/backend](https://github.com/software-challenge/backend) has a 2-player AI-competition version (Kotlin, 2024; Java, 2017).

### 1998 Elfenland
- Rules: [German Amigo rules](https://www.spielezar.ch/modules/genzo_zar/views/pdf/spielregeln-elfenland.pdf) (third-party); [RulesPal (English)](https://rulespal.com/elfenland/rulebook); the [Rio Grande Elfenroads](http://riograndegames.com/Game/1295-Elfenroads) box (2022) includes Elfenland; [BGG](https://boardgamegeek.com/boardgame/10/elfenland)
- Code: student projects only.

### 1999 Tikal
- Rules: [Rio Grande rules (English and German)](https://www.riograndegames.com/wp-content/uploads/2013/02/Tikal-Rules.pdf); [designer Kramer's site](https://kramer-spiele.hier-im-netz.de/spielregeln/TIKAL_US.pdf); [BGG](https://boardgamegeek.com/boardgame/54/tikal)
- Note: 10 action points per turn make the branching factor large.

### 2000 Torres
- Rules: [Yucata German PDF](https://www.yucata.de/langnet/0/TorresD.pdf); [Yucata English rules](https://www.yucata.de/en/Rules/Torres), which note site-specific changes; [English rules](https://fgbradleys.com/wp-content/uploads/rules/Torres%20-%20rules.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/88/torres)
- Code: none.

### 2001 Carcassonne
- Rules: [Hans im Glück English Big Box rulebook](https://www.hans-im-glueck.de/wp-content/uploads/2023/06/Carc-Big-Box_Rulebook_EN-komprimiert.pdf-komprimiert_1.pdf); [20th-anniversary English rules](https://shop.asmodee.ca/img/product/description/EN-CARCASSONNE-20TH-RULES.pdf); [BGG](https://boardgamegeek.com/boardgame/822/carcassonne)
- Code: [farin/JCloisterZone](https://github.com/farin/JCloisterZone): Java, MIT, with expansions. [tsaglam/Carcassonne](https://github.com/tsaglam/Carcassonne): Java, EPL-2.0, with AI. [wingedsheep/carcassonne](https://github.com/wingedsheep/carcassonne): Python, MIT.

### 2002 Villa Paletti
- Rules: [Zoch rulebook](https://news.simba-dickie.com/data/Storage/Common/downloads/2018/ARTWORK-villapaletti-rulebook.pdf); [BGG](https://boardgamegeek.com/boardgame/2596/villa-paletti)
- Note: dexterity stacking. Unsuitable without a physics simulator.

### 2003 Alhambra
- Rules: [Queen Games English rules, "compact" edition](https://rules.queen-games.com/alhambra_compact_en.pdf); [BGG](https://boardgamegeek.com/boardgame/6249/alhambra)
- Code: small projects only.

### 2004 Ticket to Ride
- Rules: [Days of Wonder English rules, 2024](https://cdn.svc.asmodee.net/production-daysofwonder/uploads/2024/07/7201-T2R-Rules-EN-20240423_LOWRES.pdf); [2025 printing](https://cdn.svc.asmodee.net/production-daysofwonder/uploads/2025/07/7201N_TICKET2RIDEV2_RULES_EN_20250425_WEB.pdf); [BGG](https://boardgamegeek.com/boardgame/9209/ticket-to-ride)
- Code: [Kiryushin-Andrey/TicketToRide](https://github.com/Kiryushin-Andrey/TicketToRide): Kotlin, MIT. [ss2cp/AI-TicketToRide](https://github.com/ss2cp/AI-TicketToRide): Java AI agent.

### 2005 Niagara
- Rules: [Zoch German rules](https://rbs.rdsoft.ch/images/zoch/601124900/601124900.pdf) (third-party); [condensed English rules (fan)](https://www.edp.org/Games/Niagara.pdf); [BGG](https://boardgamegeek.com/boardgame/13308/niagara)
- Code: none.
- Note: simultaneous secret paddle-card choice each round; otherwise deterministic.

### 2006 Thurn und Taxis
- Rules: [Yucata English rules](https://www.yucata.de/en/Rules/ThurnTaxis); [English rules](https://fgbradleys.com/wp-content/uploads/rules/Thurn%20and%20Taxis%20-%20rules.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/21790/thurn-and-taxis)
- Code: [pfruh/Thurn-und-Taxis](https://github.com/pfruh/Thurn-und-Taxis): Java, MIT, student project.

### 2007 Zooloretto
- Rules: [Rio Grande rules, 2014](https://www.riograndegames.com/wp-content/uploads/2020/03/Zooloretto_rules1_2014.pdf); [Rio Grande rules, 2024](https://riograndegames.com/wp-content/uploads/2013/02/Zooloretto2024.pdf); [BGG](https://boardgamegeek.com/boardgame/27588/zooloretto)
- Code: [jaysachs/bga-zooloretto](https://github.com/jaysachs/bga-zooloretto): PHP, Apache-2.0, Board Game Arena port.

### 2008 Keltis
- Rules: [Lost Cities: The Board Game manual (Thames & Kosmos)](https://www.thamesandkosmos.com/manuals/full/696175_LC_BoardGame_Manual.pdf), a near-identical re-theme with small differences; [German Keltis rules](https://www.spielezar.ch/modules/genzo_zar/views/pdf/spielregeln-keltis.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/34585/keltis)
- Code: small projects only.

### 2009 Dominion (implemented)
- Rules: [Rio Grande 2nd-edition rules](https://www.riograndegames.com/wp-content/uploads/2016/09/Dominion2E.pdf); [BGG](https://boardgamegeek.com/boardgame/36218/dominion)
- Code: [Geronimoo/DominionSim](https://github.com/Geronimoo/DominionSim): Java, MIT.

### 2010 Dixit
- Rules: [Libellud "refresh" rules](https://cdn.svc.asmodee.net/production-libellud/uploads/2022/03/DIXIT_REFRESH_RULES_US-UK-AU_BD.pdf), which may cover only the revised scoring; [BGG](https://boardgamegeek.com/boardgame/39856/dixit)
- Code: [jminuscula/dixit-online](https://github.com/jminuscula/dixit-online): Python, MIT.
- Note: picture association with copyrighted art. A testbed only for vision-language agents.

### 2011 Qwirkle
- Rules: [MindWare rules PDF](https://www.mindware.orientaltrading.com/pdf/instructions/32016.pdf); [Wikipedia](https://en.wikipedia.org/wiki/Qwirkle); [BGG](https://boardgamegeek.com/boardgame/25669/qwirkle)
- Code: [colohan/qwirkle](https://github.com/colohan/qwirkle): C++, MIT, greedy AI; small.
- Note: an unbounded grid and multi-tile placements give a large action space.

### 2012 Kingdom Builder
- Rules: [Queen Games English rules](https://rules.queen-games.com/kingdom-builder_en.pdf), with the [index of all Queen rulebooks](https://rules.queen-games.com/); [BGG](https://boardgamegeek.com/boardgame/107529/kingdom-builder)
- Code: [Counterfeiter/KingdomBuilder](https://github.com/Counterfeiter/KingdomBuilder): Python engine, MIT. [torgoton/kbc](https://github.com/torgoton/kbc): Rails, with expansions.

### 2013 Hanabi (implemented)
- Rules: [R&R Games English rules](https://rnrgames.com/Content/RRGames/images/ProductRules/hanabiRules.pdf); [Wikipedia](https://en.wikipedia.org/wiki/Hanabi_(card_game)); [BGG](https://boardgamegeek.com/boardgame/98778/hanabi)
- Code: [DeepMind Hanabi Learning Environment](https://github.com/google-deepmind/hanabi-learning-environment): Apache-2.0, archived 2024. [hanab.live](https://github.com/Hanabi-Live/hanabi-live): GPL-3.0.

### 2014 Camel Up
- Rules: [Z-Man 2nd-edition rules](https://images-cdn.zmangames.com/us-east-1/filer_public/88/09/8809b7bb-3a30-44ea-88db-a4683056794c/zm7480_camel_up_rules.pdf); [Eggertspiele German rules page](https://www.eggertspiele.de/spielanleitungen/); [BGG, 1st edition](https://boardgamegeek.com/boardgame/153938/camel-up) and [2nd edition](https://boardgamegeek.com/boardgame/260605/camel-up-second-edition)
- Code: small projects only, none with an open-source licence.
- Note: the 2nd edition adds backward-moving "crazy" camels; decide which edition to implement.

### 2015 Colt Express (implemented)
- Rules: [Ludonaute 2016 English rules](https://www.data.ludonaute.fr/Colt_Express/RULES/Colt_Express_Rules_2016_EN.pdf), which include the 2-player rules; [BGG](https://boardgamegeek.com/boardgame/158899/colt-express)

### 2016 Codenames
- Rules: [Czech Games Edition English rulebook](https://filemanager.czechgames.com/storage/files/codenames/rules/CN%20rulebook%20EN%2030.pdf); [BGG](https://boardgamegeek.com/boardgame/178900/codenames)
- Code: [CodenamesAICompetition/Game](https://github.com/CodenamesAICompetition/Game): Python, MIT, AI competition framework.
- Note: word association. A natural LLM or embedding testbed.

### 2017 Kingdomino
- Rules: [Blue Orange US rules, 2nd edition](https://www.blueorangegames.com/webroot/img/games/rules/cfa0f38157341a002eab1100aab478ea-Kingdomino-Rules-US-2nd-Edition.pdf); [Blue Orange UK rules](https://blueorangegames.eu/wp-content/uploads/2025/01/Kingdomino-V2-rules-UK.pdf); [BGG](https://boardgamegeek.com/boardgame/204583/kingdomino)
- Code: [mgedda/kdom-ai](https://github.com/mgedda/kdom-ai): Java, MIT. Its agents come from the paper "Monte Carlo Methods for the Game Kingdomino" (IEEE CIG 2018), so there are published baselines.

### 2018 Azul
- Rules: [Next Move English rulebook](https://cdn.svc.asmodee.net/production-nextmove/uploads/sites/4/2024/06/EN-Azul-Rules-Next-Move-web.pdf); [BGG](https://boardgamegeek.com/boardgame/230802/azul)
- Code: [michelleblom/AZUL](https://github.com/michelleblom/AZUL): Python, GPL-3.0, a framework for student AI agents. [Weenkus/azul](https://github.com/Weenkus/azul): Rust RL environment, BSD-3. [dannylevy1/ajul](https://github.com/dannylevy1/ajul): Java with MCTS.

### 2019 Just One
- Rules: [Repos Production English rules](https://cdn.svc.asmodee.net/production-rprod/storage/downloads/games/justone/jo-en01-rules-1612262916hCy2w.pdf); [BGG](https://boardgamegeek.com/boardgame/254640/just-one)
- Note: simultaneous one-word clues. An LLM testbed only.

### 2020 Pictures
- Rules: [PD-Verlag product page](https://www.pd-verlag.de/epages/es719366.mobile/de_DE/?ObjectPath=%2FShops%2Fes719366%2FProducts%2F9723&Locale=de_DE), which lists rules in several languages; [BGG](https://boardgamegeek.com/boardgame/284108/pictures)
- Note: players depict photos with physical materials. Unsuitable.

### 2021 MicroMacro: Crime City
- Rules: [Pegasus rules downloads](https://pegasus.de/en/anleitungen); [BGG](https://boardgamegeek.com/boardgame/318977/micromacro-crime-city)
- Note: visual search across an illustrated map. Unsuitable.

### 2022 Cascadia
- Rules: no publisher-hosted base rulebook found. [Flatout Games page](https://www.flatout.games/cascadia); [BGG](https://boardgamegeek.com/boardgame/295947/cascadia)
- Code: [urunsiyabend/cascadia-bot](https://github.com/urunsiyabend/cascadia-bot): headless Python engine with greedy and MCTS bots; no licence stated.

### 2023 Dorfromantik: The Board Game
- Rules: [Pegasus English page, with a rules PDF](https://pegasus.de/en/Dorfromantik-The-Board-Game-Game-of-the-Year-2023/51240E); [BGG](https://boardgamegeek.com/boardgame/370591/dorfromantik-the-board-game)
- Code: none for the board game.
- Note: fully cooperative, so effectively single-agent. Campaign boxes unlock content over many plays.

### 2024 Sky Team
- Rules: [Scorpion Masqué English rules, part 1](https://www.scorpionmasque.com/sites/scorpionmasque.com/files/st_rules01_en_06jun2023.pdf) and [part 2 (modules)](https://www.scorpionmasque.com/sites/scorpionmasque.com/files/st_rules02_en_06jun2023.pdf); [scenario setups](https://www.scorpionmasque.com/Skyteam/documents/ST_ReadyToPlay_EN.pdf); [BGG](https://boardgamegeek.com/boardgame/373106/sky-team)
- Code: [JrCrespi/AI-SkyTeam](https://github.com/JrCrespi/AI-SkyTeam): Python rules engine for AI; no licence stated.
- Note: 2-player cooperative game with hidden dice and no talking. A good implicit-signalling testbed.

### 2025 Bomb Busters
- Rules: [Cocktail Games English rules](https://cocktailgames.com/wp-content/uploads/2023/10/regles_bombbusters_0923_EN_v6_JKME.pdf); [Pegasus page](https://pegasus.de/en/bombbusters); [BGG](https://boardgamegeek.com/boardgame/413246/bomb-busters)
- Code: [mona-w259/BombBusters](https://github.com/mona-w259/BombBusters): Haskell, BSD-3, with SMT-solver bots. [ettoremodina/BombBuster](https://github.com/ettoremodina/BombBuster): Python with a belief model.
- Note: cooperative deduction over hidden, sorted wire tiles; 66 missions.

### 2026 Dito! (JinxO)
- Rules: no rulebook PDF found. [Spiel des Jahres announcement](https://www.spiel-des-jahres.de/en/dito-is-spiel-des-jahres-2026/); [BGG](https://boardgamegeek.com/boardgame/400495/jinxo)
- Note: simultaneous written answers that score by matching other players. An LLM coordination testbed only.

---

## 4. Resources by game: Kennerspiel des Jahres

### 2011 7 Wonders (implemented)
- Rules: [2nd-edition English rules](https://cdn.svc.asmodee.net/production-asmodeeca/uploads/2023/01/7ED_EN02_Rules.pdf). The award went to the 1st edition; the 2nd changes some cards and wonders.
- Code: [joffrey-bion/seven-wonders](https://github.com/joffrey-bion/seven-wonders): Kotlin, MIT, with bots.

### 2012 Village
- Rules: [English rules hosted on Tabletopia](https://c.tabletopia.com/games/village/rules/village-english-rules/en); [BGG](https://boardgamegeek.com/boardgame/104006)
- Code: none.

### 2013 Legends of Andor
- Rules: [Thames & Kosmos English manual](https://thamesandkosmos.com/manuals/full/691745_andor_manual.pdf); [BGG](https://boardgamegeek.com/boardgame/127398)
- Code: [JDziewonski98/Andor](https://github.com/JDziewonski98/Andor): TypeScript, implements Legend 2 only.
- Note: cooperative and scenario-scripted. Implement one Legend at a time.

### 2014 Istanbul
- Rules: [AEG Big Box rules](https://www.alderac.com/wp-content/uploads/2019/03/IstanbulBigBox-rules.pdf); [BGG](https://boardgamegeek.com/boardgame/148949)
- Code: [ankaraboardgame/ankara](https://github.com/ankaraboardgame/ankara): JavaScript, full game; licence unclear.
- Note: open information and purely sequential. A clean testbed.

### 2015 Broom Service
- Rules: no official PDF found. [RulesPal](https://rulespal.com/broom-service/rulebook); [German short rules (fan)](https://hall9000.de/html/ksr/pdf/broom_service); [BGG](https://boardgamegeek.com/boardgame/181279)
- Code: none for the board game.

### 2016 Isle of Skye
- Rules: [English rules](https://www.spielkarten.com/wp-content/uploads/2019/07/22160078_IsleOfSkye_EN.pdf); [Lookout game page](https://lookout-spiele.de/en/games/isleofskye.html); [BGG](https://boardgamegeek.com/boardgame/176494)
- Code: [FabioLin1999/isle-of-skye-java](https://github.com/FabioLin1999/isle-of-skye-java): Java with AI players, a single commit.

### 2017 EXIT: Das Spiel
- Rules: [Thames & Kosmos product page (Abandoned Cabin)](https://store.thamesandkosmos.com/products/exit-abandoned-cabin)
- Note: physical escape-room puzzles. Unsuitable.

### 2018 The Quacks of Quedlinburg
- Rules: [Schmidt English rules](https://www.Schmidtspiele.de/files/Retail/72dpi_PNG/88220_Quack_rules_english_2024.pdf); [German rules](https://www.Schmidtspiele.de/files/Onlinespiele/Produkte/49341%20-%20Die%20Quacksalber%20von%20Quedlinburg/49341_Quacksalber_Anleitung_DE.pdf) and [ingredient almanac](https://www.Schmidtspiele.de/files/Produkte/4/49341%20-%20Die%20Quacksalber%20von%20Quedlinburg/49341_Quacksalber_Almanach_DE.pdf); [BGG](https://boardgamegeek.com/boardgame/244521)
- Code: small projects only.
- Note: push-your-luck bag drawing. Players draw simultaneously but independently, so turns serialise easily.

### 2019 Wingspan
- Rules: [Stonemaier rules page (rules, appendix, Automa)](https://stonemaiergames.com/?p=13001); [interactive rules](https://wingspan.rulepop.com/); [BGG](https://boardgamegeek.com/boardgame/266192)
- Code: [bmboucher/wingspan](https://github.com/bmboucher/wingspan): Python/PyTorch, MIT. A full core-set engine implementing 174 of 180 bird powers (the other six birds have none). The best starting point for card data.

### 2020 The Crew
- Rules: [Thames & Kosmos product page (manual download)](https://store.thamesandkosmos.com/products/the-crew); [BGG](https://boardgamegeek.com/boardgame/284083)
- AI literature: [Radboud thesis, MCTS for The Crew](https://www.cs.ru.nl/bachelors-theses/2022/Iwan_Litjens___1022950___An_MCTS-based_AI_playing_The_Crew.pdf); [NP-completeness paper (arXiv 2110.11758)](https://arxiv.org/abs/2110.11758)
- Note: cooperative trick-taking with 50 missions defined as data. Can build on TAG's `tricktaking` package.

### 2021 Paleo
- Rules: [Hans im Glück German rules](https://www.hans-im-glueck.de/wp-content/uploads/2023/06/paleo-V3-2021_REGEL_PROD-KORR-210617-komprimiert.pdf); [English rules hosted on Tabletopia](https://c.tabletopia.com/games/paleo/rules/paleo-rulebook-en-compressed/en); [Dized](https://rules.dized.com/paleo); [BGG](https://boardgamegeek.com/boardgame/300531)
- Code: none.

### 2022 Living Forest
- Rules: [Ludonaute English rules](https://www.data.ludonaute.fr/Living_Forest/RULES/EN_LivingForest_Rules.pdf); [BGG](https://boardgamegeek.com/boardgame/328479)
- Code: [gamepark/living-forest](https://github.com/gamepark/living-forest): TypeScript, with a separate rules engine; no licence stated.

### 2023 Challengers!
- Rules: [NextMove product page, with rules download](https://www.nextmove-games.com/en/?p=1146); [German rules](https://www.spielezar.ch/modules/genzo_zar/views/pdf/spielregeln-challengers.pdf) (third-party); [BGG](https://boardgamegeek.com/boardgame/359970)
- Note: duels resolve almost automatically; the decisions are drafting and deck thinning.

### 2024 Daybreak
- Rules: [designers' rulebook PDF](https://daybreakgame.org/assets/documents/Daybreak_rulebook_v1.0.pdf); [how to play](https://daybreakgame.org/how-to-play); [BGG](https://boardgamegeek.com/boardgame/334986)
- Code: none.

### 2025 The Gang
- Rules: [Kosmos German manual](https://cms.kosmos.de/Downloads/4002051683887_TheGang_Manual_DE_web.pdf); no English PDF found.
- Code: [maxwindiff/the-gang](https://github.com/maxwindiff/the-gang): Python/React; no licence stated.
- Note: cooperative Texas Hold'em. The real-time chip grabbing must be serialised, which changes the game.

### 2026 Rebirth
- Rules: [Frosted Games German rulebook](https://frostedgames.de/wp-content/uploads/2025/04/Rebirth_Rulebook_DE_250402_V11.pdf) and [Ireland board side](https://frostedgames.de/wp-content/uploads/2025/06/Rebirth_Rulebook_Irland_WEB.pdf); [BGG](https://boardgamegeek.com/boardgame/417197)
- Code: none.
