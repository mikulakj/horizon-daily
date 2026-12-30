---
layout: default
title: "Horizon Summary: 2026-12-30 (SK)"
date: 2026-12-30
lang: sk
---

{% raw %}
> From 28 items, 6 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: poškodenie pamäte v jadre Linuxu](#item-tech-news-1) ⭐️ 8.0/10
2. [Hlásená chyba glibc na eskaláciu lokálnych privilégií](#item-tech-news-2) ⭐️ 7.0/10
3. [Konverzia pamäte dôverných VM za behu](#item-tech-news-3) ⭐️ 7.0/10
4. [Vercel AI SDK opravuje blokovanie event loopu](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [Retrospektíva videí Datasette](#item-tech-blog-1) ⭐️ 7.0/10
2. [Cesty Marianne Northovej medzi stromami](#item-tech-blog-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: poškodenie pamäte v jadre Linuxu](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

Oznámenie opisuje ConfusedTCP, vzdialenú chybu poškodenia pamäte v jadre Linuxu, ktorá podľa názvu oznámenia zasahuje predvolenú konfiguráciu. Dodané podklady neuvádzajú presný rozsah dotknutých verzií ani podmienky zneužitia, preto z nich nemožno posúdiť, ktoré systémy sú zraniteľné.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Technické pozadie」** Podľa oznámenia chyba vznikla vo verzii jadra 3.6 z roku 2012: jadro sleduje ukazovateľ na počítadlo štatistík pre konkrétne CPU a zvýšením jeho hodnoty poškodí pamäť. Následkom môže byť pád jadra alebo potenciálne vzdialené spustenie kódu.

**「Diskusia」** Komentujúci upozornili, že príkaz iptables v archíve mailing listu je poškodený, a uviedli opravenú verziu. Ďalší spochybnil označenie rozsahu ako univerzálneho s tým, že verzia 7.4 vraj nie je zasiahnutá; ide o tvrdenie komentára, nie o nezávislé potvrdenie.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security`, `#TCP/IP`, `#memory corruption`

---

<a id="item-tech-news-2"></a>
### [Hlásená chyba glibc na eskaláciu lokálnych privilégií](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 7.0/10

Článok Wakefield opisuje hlásenú chybu v glibc, ktorá by za určitých okolností mohla umožniť lokálnemu útočníkovi získať vyššie privilégiá. Dodaný podklad neuvádza dotknuté verzie, úplné podmienky zneužitia ani opravu, preto z neho nemožno potvrdiť rozsah zraniteľnosti alebo jej dostupnosť v konkrétnych distribúciách.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Technické pozadie」** Podľa vyhľadávacieho výsledku autor článku skúšal na Debiane 12 premenné prostredia LANGUAGE=de a OUTPUT\_CHARSET=UTF-7 pri spustení príkazu su s neplatnými argumentmi; výsledok naznačuje súvislosť medzi prekladmi a spracovaním znakovej sady. Ide o zhrnutie externého výsledku, nie o nezávislé potvrdenie chyby ani jej opraviteľnosti.

**「Diskusia」** Jeden komentujúci načrtol možný reťazec problémov: nedostatočný zoznam zakázaných premenných prostredia, pravidlá substitúcie v názve znakovej sady a zmeny dĺžky reťazca pri kódovaní UTF-7. Iný čitateľ uviedol, že v článku nenašiel exploitovací skript, a preto si nemohol overiť, či zneužitie funguje; tieto komentáre samy osebe nepotvrdzujú zneužiteľnosť.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#Linux`, `#privilege escalation`

---

<a id="item-tech-news-3"></a>
### [Konverzia pamäte dôverných VM za behu](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

Článok LWN opisuje dve nadväzujúce prezentácie z KVM Forum 2026 o prevode stránok pamäte dôverných virtuálnych strojov medzi súkromným stavom, ktorý chráni hardvér pred hostiteľom, a zdieľaným stavom. Prezentácie sa zaoberali aj evidenciou tohto stavu a prácou, ktorá ešte zostáva v jadre Linuxu a QEMU; zdroj neuvádza, že by už išlo o hotovú, všeobecne dostupnú schopnosť.

rss · LWN.net · Dec 29, 14:20

**「Súvislosti」** V dôverných výpočtoch hardvér obmedzuje prístup hostiteľa k pamäti VM. Prevod stránok medzi súkromným a zdieľaným režimom je potrebný na ich bezpečné používanie v oboch režimoch, preto treba sledovať, v akom stave sa stránky nachádzajú.

**Tags**: `#confidential computing`, `#KVM`, `#virtualization`, `#Linux kernel`, `#QEMU`

---

<a id="item-tech-news-4"></a>
### [Vercel AI SDK opravuje blokovanie event loopu](https://thenewstack.io/vercel-sdk-event-loop/) ⭐️ 7.0/10

Vercel opravil chybu v open-source AI SDK, ktorá pri opakovanom vyhľadávaní zamietnutých volaní nástrojov blokovala event loop Node.js a zdržiavala aj nesúvisiace požiadavky. V lokálnom teste spracovanie správy s veľkosťou 985 kB a 6 700 zamietnutými volaniami predĺžilo odpoveď na chatovú požiadavku na takmer 8,4 sekundy a kontrolu zdravia služby z najviac 17 ms na podobný čas; po oprave kleslo oneskorenie kontroly na 197 ms. Oprava je dostupná vo verziách SDK 7.1.22 a 6.0.355; test používal modelovú náhradu odpovedajúcu jediným slovom, takže namerané zdržanie vzniklo ešte pred relevantnou latenciou inferencie.

rss · The New Stack · Dec 29, 22:55

**「Ako chyba vznikala」** Pri odmietnutí akcie agenta SDK zaznamená rozhodnutie do konverzácie. V opísanom scenári funkcia processUIMessageStream\(\) pri opakovanom spracovaní zakaždým znovu hľadala príslušné volanie nástroja; oprava pridala index, aby ho SDK našlo bez opakovaného prehľadávania správy.

**「Čo to znamená pre vývojárov」** Tímy používajúce AI SDK vo verziách 7.1.22 alebo 6.0.355 a starších by mali zvážiť aktualizáciu, ak ich aplikácie ukladajú konverzácie s odmietnutými volaniami nástrojov. Benchmark však neukazuje, ako často sa takto veľká koncentrácia odmietnutí vyskytuje v produkcii.

**Tags**: `#Vercel AI SDK`, `#Node.js`, `#event loop`, `#AI agents`, `#performance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Retrospektíva videí Datasette](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) ⭐️ 7.0/10

rss · Simon Willison · Dec 29, 20:24

**「Pozadie」** V roku 2026 pribudlo v ekosystéme Datasette veľa funkcií, no ich dokumentácia sa často obmedzovala na poznámky k vydaniam, README a občasné články; video ukážky projekt takmer nevyužíval. Simon Willison preto od 1. do 25. decembra zverejnil každý deň krátke video: chcel lepšie vysvetliť novinky a zároveň si pravidelným cvičením znížiť vlastný odpor k tvorbe videí.

**「Postup」** Willison nahral 22 videí a Alex Garcia ďalšie tri. Pri nahrávaní zistil, že sa mu najlepšie pracuje v jednom 10- až 20-minútovom zábere: po chybe alebo lepšom nápade nechal ticho a zopakoval pasáž, takže strihanie opakovaní bolo jednoduchšie než skladanie klipov. V Descripte čistil zvuk a najprv strihal ručne; pri posledných videách prenechal úpravy modelom GPT-6.3 Astra a Claude Opus 5.6. Agenti dostávali video aj titulky SRT, používali ffmpeg, kontaktné hárky snímok a analýzu zvuku; podľa Willisonovho subjektívneho hodnotenia dosiahli porovnateľný, miestami o trochu lepší výsledok než jeho ručný strih, no článok neukazuje, ako dobre tento postup funguje mimo konkrétneho projektu. Claude mu tiež pomohol vytvárať stránky s ľahko upraveným prepisom a vybranými snímkami, aby videá neostali osamotenými artefaktmi. Keď Descript po páde zobrazil nahrávku obrazovky ako čiernu plochu, Claude našiel v cache pôvodné súbory a Willison z nich zostavil finálny strih. Séria priniesla 25 videí s celkovým počtom 20 164 zhliadnutí; priemer bol 807 a medián 647. Desať významných funkcií dokončil Willison až počas decembra, pričom termíny videí mu pomohli dotiahnuť ich do konca, no ich rozptýlenie medzi 25 príspevkov podľa neho zatienilo väčšie uvedenia.

**「Poučenie」** Projekt Willisonovi vytvoril opakovateľný postup, vďaka ktorému mu podľa jeho odhadu stačilo aj pol hodiny na použiteľný päťminútový záznam, a ukázal, že agenti môžu pomôcť so strihom aj obnovou poškodených podkladov. Do budúcna si chce ponechať pravidelné cvičenie ako spôsob osvojovania zručnosti, nie však decembrový maratón: podobné ukážky plánuje vydávať priebežne pri projektoch, ktorým video prospieva.

**Tags**: `#video-editing`, `#coding-agents`, `#content-workflows`, `#Datasette`, `#AI-assisted-media`

---

<a id="item-tech-blog-2"></a>
### [Cesty Marianne Northovej medzi stromami](https://eclecticlight.co/2026/12/29/portraits-of-trees-marianne-north/) ⭐️ 5.0/10

rss · The Eclectic Light Company · Dec 29, 12:30

**「Pozadie」** Marianne Northová sa po neúspešnom začiatku speváckej kariéry obrátila k maľovaniu rastlín a po smrti otca v roku 1869 zasvätila život cestovaniu a zachytávaniu svetovej flóry. Článok sleduje jej vybrané obrazy stromov z ciest od Kalifornie cez juhovýchodnú Áziu a Indiu až po Austráliu a Seychely.

**「Prehliadka」** Namiesto rozboru maliarskej techniky autor skladá geografickú prehliadku diel a ku každému miestu pripája stručný botanický či historický kontext. Kalifornské obrazy z roku 1875 zachytávajú jazero Tahoe, ihličnaté lesy, sekvojový háj Calaveras aj yosemitský vodopád; pri sekvojách pripomína ich úctyhodný vek i pobúrenie, ktoré vyvolalo ich ničenie. Z cesty na východ v roku 1876 vyberá pohľady na rieku v Borneu a lesnatý Singapur s nam-namom, ktorého pôvodnú krajinu neskôr výrazne zmenilo rozširovanie kaučukárstva. Indický horský výhľad z roku 1878, austrálsku grevilleu a seychelské palmy potom spája s miestnou flórou: seychelský endemit Northia seychellana dostal meno na počesť maliarky a palma coco de mer vytvára obrovské semená. Northová zomrela v roku 1890; podľa článku je v galérii v Kew vystavených vyše 800 jej botanických obrazov vrátane všetkých tu predstavených.

**「Záver」** Séria obrazov ukazuje rozsah Northovej ciest a rozmanitosť stromov, ktoré maľovala, pričom botanické a historické poznámky dávajú jednotlivým krajinám konkrétnejší rámec. Hodnota článku spočíva najmä v tejto čitateľnej, miestami geograficky širokej prehliadke, nie v hlbšej analýze jej maliarskeho postupu.

**Tags**: `#Marianne North`, `#botanical art`, `#tree painting`, `#art history`, `#botany`

---
{% endraw %}
