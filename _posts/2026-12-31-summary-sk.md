---
layout: default
title: "Horizon Summary: 2026-12-31 (SK)"
date: 2026-12-31
lang: sk
---

{% raw %}
> From 40 items, 10 important content pieces were selected

---

**Technology News**
1. [NIST zverejnil časové plány prechodu v kryptografii](#item-tech-news-1) ⭐️ 7.0/10
2. [USG spresňuje usmernenie k postkvantovej kryptografii](#item-tech-news-2) ⭐️ 7.0/10
3. [Fingerprinting the Terminally Online: čo prezrádza terminál](#item-tech-news-3) ⭐️ 7.0/10
4. [Ladybird je dostupný pre Windows](#item-tech-news-4) ⭐️ 7.0/10
5. [Oprava chyby UI-TARS sa na npm nedostala](#item-tech-news-5) ⭐️ 7.0/10
6. [Ubiquiti opravila kritickú chybu obídenia autentifikácie v UniFi](#item-tech-news-6) ⭐️ 7.0/10

**Technology Blog**
1. [Prečo majú byť softvérové továrne len čiastočne automatizované](#item-tech-blog-1) ⭐️ 6.0/10
2. [USB-C a skryté problémy kompatibility](#item-tech-blog-2) ⭐️ 5.0/10
3. [Paperless-ngx na ceste k bezpapierovej kancelárii](#item-tech-blog-3) ⭐️ 5.0/10
4. [Výber článkov o Macoch z roku 2026](#item-tech-blog-4) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NIST zverejnil časové plány prechodu v kryptografii](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

Stránka NIST o prechode medzi kryptografickými algoritmami upozorňuje na časové plány zavádzania postkvantovej kryptografie a postupného vyraďovania niektorých súčasných algoritmov. Dodané podklady neobsahujú celý obsah stránky, preto z nich nemožno spoľahlivo vyvodiť ďalšie technické podrobnosti.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Časový plán」** Podľa stránky NIST majú byť po 31. decembri 2028 zastarané ďalšie verejnokľúčové algoritmy zraniteľné voči kvantovým útokom vrátane RSA a eliptickej kryptografie na krivkách P-384 a väčších. Po 31. decembri 2032 sa ich všeobecné zakázanie plánuje; ide teda o odlišné míľniky, nie o okamžitý zákaz všetkého RSA či ECC.

**「Diskusia」** Niektorí komentujúci považujú časový plán za príliš vzdialený vzhľadom na možné riziko, iní ho vnímajú ako pomerne agresívny. Ďalší upozornil na odkaz na JSON na stránke ako na užitočný spôsob sledovania budúcich zmien; tieto komentáre sú názormi používateľov, nie potvrdenými technickými závermi.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#post-quantum computing`, `#NIST`, `#cybersecurity`

---

<a id="item-tech-news-2"></a>
### [USG spresňuje usmernenie k postkvantovej kryptografii](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 7.0/10

Vláda USA vydala následné spoločné vyhlásenie k postkvantovej kryptografii. Podľa dostupného opisu prináša konkrétnejšie usmernenia pre určité triedy algoritmov a v niektorých prípadoch ich aj pomenúva; dodaný materiál však neuvádza, ktoré algoritmy ani aké presné odporúčania obsahuje.

hackernews · ledoge · Dec 30, 22:10 · [Discussion](https://news.ycombinator.com/item?id=51125217)

**「Kontext」** Postkvantová kryptografia označuje kryptografické algoritmy navrhnuté tak, aby odolávali útokom využívajúcim kvantové počítače. Jej zavádzanie sa týka systémov, ktoré používajú kryptografiu, a môže vyžadovať plánovanú výmenu algoritmov aj súvisiacich protokolov.

**「Diskusia」** Niektorí diskutujúci považujú vyhlásenie za užitočné práve preto, že podľa nich oproti predchádzajúcemu oznámeniu uvádza konkrétnejšie triedy a niekedy aj algoritmy; iní ho vnímajú ako opakovanie s naliehavejším tónom. Otázky o dopadoch na požiadavky FIPS a o kryptografických podpisoch zostali v komentároch bez doloženej odpovede.

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#cryptographic algorithms`, `#government policy`

---

<a id="item-tech-news-3"></a>
### [Fingerprinting the Terminally Online: čo prezrádza terminál](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

Prednáška „Fingerprinting the Terminally Online: Lies, Damned Lies, and TERM=xterm-256color“ sa venuje tomu, čo o sebe môžu terminálové emulátory prezradiť po prijatí cielene zostavených escape sekvencií. Dodaný opis neuvádza konkrétne zistenia ani technické podrobnosti, preto z neho nemožno posúdiť rozsah úniku informácií.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Kontext」** Terminálový emulátor zobrazuje textové výstupy a interpretuje riadiace sekvencie, ktorými programy ovládajú jeho správanie. Automatické odpovede alebo rozdiely v ich spracovaní môžu slúžiť na rozlíšenie jednotlivých emulátorov.

**「Diskusia」** Jeden komentujúci uvádza, že terminály možno identifikovať aj podľa šírky znakov Unicode či latencie odpovede na požiadavku o polohu kurzora. Iní diskutujú o možnom úniku informácií o klientovi, užitočnom určení písma pri tvorbe ASCII grafiky a o tom, či je automatická detekcia farieb pomocou heuristík žiaduca.

**Tags**: `#terminal emulators`, `#security`, `#privacy`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [Ladybird je dostupný pre Windows](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird vydal verziu pre Windows, čím sprístupnil svoj nezávisle vyvíjaný prehliadač aj používateľom tejto platformy. Dodané informácie neuvádzajú číslo verzie, technické požiadavky ani podrobnosti o rozsahu či zrelosti vydania.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Kontext」** Ladybird je nezávisle vytváraný webový prehliadač s vlastným vykresľovacím jadrom, nejde teda o ďalší prehliadač postavený na jadre Chromium.

**「Skúsenosti komunity」** Niektorí komentujúci vidia v Ladybirde potenciál na vkladanie webového obsahu a oceňujú jeho výkon či nízku spotrebu pamäte; jeden používateľ však na macOS zaznamenal pri náročnom canvase a WebAssembly horší výkon alebo väčšiu latenciu než v Chrome. Ide o jednotlivé dojmy, nie o nezávislé meranie verzie pre Windows.

**Tags**: `#Ladybird`, `#Browser engines`, `#Windows`, `#Open source`, `#Web rendering`

---

<a id="item-tech-news-5"></a>
### [Oprava chyby UI-TARS sa na npm nedostala](https://thenewstack.io/bytedance-ui-tars-npm-vulnerability/) ⭐️ 7.0/10

Podľa správy výskumníkov z Pluto Security zostali balíky @agent-infra/mcp-server-commands a @agent-infra/mcp-server-filesystem na npm zraniteľné aj po tom, čo správca UI-TARS 1. júla zlúčil opravu do repozitára. Vydané balíky verzie 1.2.29 podľa výskumníkov opravený kód neobsahovali; chyba mohla útočníkovi s prístupom k serveru bez autentifikácie umožniť spúšťať príkazy a čítať či zapisovať súbory. Od 27. augusta do 26. decembra zaznamenali balíky spolu viac než 24 000 stiahnutí, no nie je známe, koľko inštalácií bolo dostupných cez sieť. Správa upozorňuje aj na samostatnú, stále neopravenú chybu DNS rebindingu, ktorá môže za určitých podmienok umožniť webovej stránke volať nástroje servera počúvajúceho iba na localhost.

rss · The New Stack · Dec 30, 20:16

**「Ako vzniklo riziko」** Knižnica mcp-http-server, ktorú oba MCP servery používajú na HTTP komunikáciu, mala od zmeny z júna 2025 ako predvolenú adresu ::, teda všetky dostupné sieťové rozhrania. Dokumentácia pritom používateľov navádzala na pripojenie cez 127.0.0.1; samotné obnovenie tejto predvolenej adresy však podľa správy neodstránilo problém s kontrolou hlavičky Host.

**「Odporúčanie pre používateľov」** Pluto Security odporúča spúšťať tieto servery cez štandardné vstupy a výstupy \(stdio\), aby klient komunikoval priamo s procesom a server nemusel otvárať sieťový port. Používatelia by nemali predpokladať, že balíky dostupné cez npm @latest obsahujú opravu zlúčenú do zdrojového kódu.

**Tags**: `#AI agents`, `#cybersecurity`, `#npm`, `#MCP`, `#supply chain security`

---

<a id="item-tech-news-6"></a>
### [Ubiquiti opravila kritickú chybu obídenia autentifikácie v UniFi](https://news.google.com/rss/articles/CBMickFVX3lxTE1kYVN4QVVOZ1Z5QnlaRU1YbVlDVEZzaXYyWGxJakVYWUxZT2loQnpITFVZRDJPQVBKS3hQNVFmSnEydjBueWJiQV9rMDRPY3NjcThCd25fNEc4Vkp4a01BaDFKZkRvWFdBM1A3aE52UDdlQQ?oc=5) ⭐️ 7.0/10

Ubiquiti vydala opravy kritickej chyby obídenia autentifikácie, ktorá sa týka smerovačov, brán a firewallov UniFi. Dodané informácie neuvádzajú identifikátor CVE, dotknuté verzie ani konkrétne verzie opráv.

google\_news · The Hacker News · Dec 30, 15:07

**「Kontext」** Podľa The Hacker News aktualizácie UniFi OS opravujú spolu 10 chýb vrátane troch kritických, ktoré mohli viesť k odhaleniu citlivých údajov alebo obídeniu autentifikácie.

**「Dopad na správcov」** Správcovia dotknutých zariadení by mali overiť dostupnosť príslušnej aktualizácie UniFi OS a postupovať podľa pokynov Ubiquiti; poskytnuté informácie nešpecifikujú dotknuté verzie ani kroky nasadenia.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/ubiquiti-patches-critical.html">Ubiquiti Patches Critical Authentication Bypass Flaw in UniFi ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Ubiquiti`, `#UniFi`, `#networking`, `#vulnerability`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Prečo majú byť softvérové továrne len čiastočne automatizované](https://thenewstack.io/dim-software-factories-2027/) ⭐️ 6.0/10

rss · The New Stack · Dec 30, 15:30

**「Pozadie」** Debata o AI programovacích agentoch sa podľa Manisha Kapura sústreďuje na to, koľko práce zvládnu, no dôležitejšia otázka je, koľko jej možno bezpečne zveriť bez priebežného ľudského dohľadu. Autor uvádza odhad zo štúdie NBER: pri viac než 500 000 vývojároch na GitHube sa počet commitov po zavedení autonómnych agentov zvýšil o 240 %, kým počet vydaní softvéru o 30 %; väčší prísun kódu teda sám osebe neznamená viac dodaného softvéru.

**「Riešenie」** Kapur varuje, že kontrola až pri pull requeste môže prísť neskoro: agent môže nesprávne pochopiť požiadavku a vytvoriť testy, ktoré potvrdia jeho vlastný, hoci chybný predpoklad. Namiesto voľby medzi továrňou, kde ľudia pozorne kontrolujú každý krok, a úplne autonómnou továrňou bez čítania kódu navrhuje „stmavený“ model: tím vopred určí správanie a štandardy, agentom vymedzí právomoci a nezávislé kontroly môžu prácu zastaviť už počas jej vzniku. Opakované pravidlá, ako architektonické obmedzenia, lint alebo analýza, môže agent opraviť sám; zmena akceptačných kritérií či verejného API mu nepatrí a zákaznícky nekompatibilná zmena alebo opakované zlyhanie kontroly má viesť k eskalácii. Overovanie musí byť oddelené od toho, čo agent môže upraviť: agent môže dopĺňať testy, ale nemal by meniť kritériá, podľa ktorých sa posudzuje úspech. Pri otázkach vyžadujúcich úsudok môže iný model pomôcť odhaliť predpoklady, no zhoda dvoch modelov sama osebe nedokazuje správnosť. Keď sa práca zastaví, recenzent má dostať zadanie, prehľad zmien, výsledky kontrol aj doterajšie pokusy o opravu; úroveň dohľadu sa má líšiť podľa rizika, kvality kontrol a regulačných povinností.

**「Záver」** Autor nepovažuje úplnú autonómiu za mierku pokroku: hodnota agentov spočíva v tom, že preberú opakovateľnú prácu, zatiaľ čo inžinieri venujú viac pozornosti požiadavkám, dôsledkom pre zákazníkov a dostatočnosti dôkazov pred vydaním. Úspešná továreň preto podľa neho nie je bez ľudí, ale má jasne určené miesta, kde je ľudský úsudok nenahraditeľný.

**Tags**: `#AI coding agents`, `#software engineering`, `#code review`, `#testing and verification`

---

<a id="item-tech-blog-2"></a>
### [USB-C a skryté problémy kompatibility](https://chuck.is/usb-c/) ⭐️ 5.0/10

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Pozadie」** Článok s názvom „Down the USB-C rabbit hole“ sa venuje praktickým problémom štandardu USB-C, no jeho text tu nie je k dispozícii. Diskusia pod odkazom ukazuje, prečo téma trápi používateľov: rovnaký tvar konektora nezaručuje, že kábel, nabíjačka a zariadenie budú spolupracovať.

**「Riešenie」** Komentujúci opisujú nejednoznačné zlyhania nabíjania: môže za ne kábel, port alebo zariadenie a príčina nemusí byť zjavná. Jeden z nich upozorňuje, že niektoré lacné zariadenia s USB-C sa nenabíjajú z nabíjačiek kompatibilných s USB Power Delivery; ako jednoduchú obchádzku uvádza krátky kábel USB-A–USB-C. Iný spomína nástroje whatcable pre macOS a usbeehive pre Linux, ktoré po pripojení pomáhajú zistiť schopnosti kábla. Zároveň sa objavuje opačná skúsenosť: pre používateľa, ktorému zariadenia fungujú podľa očakávania, USB-C umožňuje zjednotiť nabíjačky a káble.

**「Záver」** Diskusia naznačuje, že USB-C prináša pohodlie jednotného konektora, ale neodstraňuje rozdiely v schopnostiach káblov a zariadení ani neistotu pri poruche. Keďže samotný článok chýba, z dostupných podkladov nemožno posúdiť, či tieto problémy podrobne vysvetľuje alebo dokladá.

**Tags**: `#USB-C`, `#USB Power Delivery`, `#cables`, `#hardware troubleshooting`

---

<a id="item-tech-blog-3"></a>
### [Paperless-ngx na ceste k bezpapierovej kancelárii](https://lwn.net/Articles/1107829/) ⭐️ 5.0/10

rss · LWN.net · Dec 30, 14:55

**「Pozadie」** Myšlienka bezpapierovej kancelárie stále nemá dokonalé riešenie, no správa naskenovaných dokumentov môže papierovanie aspoň zjednodušiť. Paperless-ngx nadväzuje na projekty Paperless a Paperless-ng a podľa autora posúva túto predstavu bližšie k praxi.

**「Riešenie」** Systém rozpoznáva text v dokumentoch pomocou OCR, umožňuje ich označovať štítkami a následne v nich vyhľadávať celý text. Pracovné postupy môžu reagovať na udalosti, napríklad na aktualizáciu dokumentu, a automatizovať tak časť správy. Autor vyzdvihuje aj hromadné vkladanie dokumentov s minimálnym zásahom používateľa, vďaka čomu sa Paperless-ngx hodí na spracovanie väčšieho množstva naskenovaných súborov. Zdroj však neuvádza podrobnosti o implementácii ani merania, ktoré by ukázali, ako systém funguje v konkrétnych podmienkach.

**「启示」** Paperless-ngx spája OCR, vyhľadávanie, štítky a automatizáciu do praktického nástroja na obmedzenie ručnej práce pri správe naskenovaných dokumentov. Je krokom k bezpapierovej kancelárii, nie však dôkazom, že jej ideálne riešenie už existuje.

**Tags**: `#document management`, `#OCR`, `#full-text search`, `#workflow automation`

---

<a id="item-tech-blog-4"></a>
### [Výber článkov o Macoch z roku 2026](https://eclecticlight.co/2026/12/30/icymi-a-selection-of-the-best-mac-articles-of-2026-1/) ⭐️ 5.0/10

rss · The Eclectic Light Company · Dec 30, 07:30

**「Pozadie」** Autor za uplynulý rok publikoval viac než 350 článkov o Macoch a macOS; tento výber zhŕňa témy od hardvéru po bezpečnosť. Namiesto podrobného výkladu jednotlivých problémov čitateľovi ukazuje, ku ktorým článkom sa oplatí vrátiť.

**「Výber」** V oblasti hardvéru autor pripomína aktualizovanú tabuľku frekvencií jadier Apple silicon a články o tom, či môže externé SSD ušetriť peniaze a ako overiť jeho podporu príkazu TRIM. Pri správe úložiska odporúča témy ako spoľahlivé meranie voľného miesta, rýchle uvoľnenie priestoru na štartovacom zväzku a zisťovanie, čo možno odstrániť; upozorňuje pritom, že mazanie súborov nemusí priniesť očakávaný výsledok. Séria o aktualizáciách macOS Tahoe vysvetľuje ich priebeh a stavové automaty, pričom autor vyzdvihuje záverečnú fázu: na počítačoch Apple silicon sa inštalačné súbory zhromažďujú do „stashu“ a posledných päť minút môže trvať najmenej päť minút, hoci ukazovateľ preskočí z 95 % na 100 %. Ďalším novým námetom je Repair Assistant, ktorý v macOS Tahoe na Apple silicon nahradil Apple Diagnostics a spúšťa testy podľa zisteného hardvéru, napríklad displeja, klávesnice, zvuku či hlavného hardvéru. Bezpečnostné články opisujú Dangerzone: podozrivý dokument sa spracuje v izolovanom prostredí, prevedie na obrázky a znovu zostaví do PDF s vyhľadateľným textom cez OCR. Výber zahŕňa aj zmeny skenovania XProtect zamerané na OSAScript používaný pri útokoch ClickFix, kontrolu záznamov pomocou XProCheck a problém s kopírovanými prihlasovacími kľúčenkami, ktoré sa nemusia dať odomknúť.

**「Záver」** Výber ukazuje, že praktické porozumenie Macu zahŕňa nielen hardvér a voľné miesto, ale aj skryté fázy aktualizácií, diagnostiku v Recovery a meniace sa bezpečnostné mechanizmy. Keďže ide najmä o anotovaný zoznam odkazov, technické dôkazy a úplné postupy treba hľadať v pôvodných článkoch.

**Tags**: `#macOS`, `#Apple silicon`, `#storage management`, `#macOS security`, `#system updates`

---
{% endraw %}
