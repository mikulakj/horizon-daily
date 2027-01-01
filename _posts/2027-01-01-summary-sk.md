---
layout: default
title: "Horizon Summary: 2027-01-01 (SK)"
date: 2027-01-01
lang: sk
---

{% raw %}
> From 25 items, 8 important content pieces were selected

---

**Technology News**
1. [Claude Desktop: hlásené odosielanie názvov chatov službe Sift](#item-tech-news-1) ⭐️ 8.0/10
2. [Chyba v Codex Desktop odosielala lokálne zmeny aj pri vypnutej analytike](#item-tech-news-2) ⭐️ 8.0/10
3. [River-1-Base: otvorený model s 2,66 bilióna parametrov](#item-tech-news-3) ⭐️ 7.0/10
4. [unkernel spúšťa Linux ako WebAssembly](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg: AI urýchľuje opravy, ale zvyšuje nápor na výkon](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Lokálna inferencia na Macu: „dosť dobrá“?](#item-tech-blog-1) ⭐️ 5.0/10
2. [Výber najlepších článkov o Macoch za rok 2026](#item-tech-blog-2) ⭐️ 5.0/10

**AI Creator Radar**
1. [Grok 5: oznámené parametre](#item-ai-creator-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Claude Desktop: hlásené odosielanie názvov chatov službe Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

Správa tvrdí, že Claude Desktop posielal službe Sift cez subdoménu s doménou Anthropic názvy súkromných konverzácií v čitateľnej podobe a tiež identifikátor účtu a údaje o zariadení. Predložený materiál tieto tvrdenia ani ich rozsah nezávisle nepotvrdzuje, preto ich nemožno považovať za overené zistenia.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Kontext」** V archívnom súhrne z 28. decembra Horizon opísal obavy z kontroly prenosov Claude Desktop: komentujúci tvrdili, že aplikácia obsahovala zašifrovaný súbor, ktorého údaje sa dali ťažko preskúmať. Súčasná správa sa týka konkrétnejších údajov, ktoré údajne odchádzali k poskytovateľovi prevencie podvodov; skorší súhrn však tieto nové tvrdenia nepotvrdzuje.

**「Diskusia」** Niektorí komentujúci označili údajné odoslanie názvov zdravotných konverzácií za neobhájiteľné; ďalší, ktorý uviedol skúsenosť s prácou v Sift, vysvetľoval, že zákazník služby nastavuje prah, pri ktorom sa aktivujú ďalšie overenia. Ide o názory a osobné vysvetlenie, nie o nezávislé potvrdenie toho, čo Claude Desktop odosielal.

<details><summary>References</summary>
<ul>
<li><a href="https://twitter.com/addyosmani/status/2137276318526148657">2026-12-28 — Claude Desktop’s Encrypted Device Check Raises Inspectability Concerns</a></li>

</ul>
</details>

**Tags**: `#AI privacy`, `#Claude Desktop`, `#data security`, `#third-party tracking`

---

<a id="item-tech-news-2"></a>
### [Chyba v Codex Desktop odosielala lokálne zmeny aj pri vypnutej analytike](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Podľa nahlásenej chyby v aplikácii Codex Desktop sa od júna po skončení ťahu odosielali na servery lokálne zmeny kódu, hoci bola analytika vypnutá. OpenAI uviedlo, že vypnutie používania dát na trénovanie vynucuje na serveri a že v tomto prípade sa toto nastavenie dodržalo. Dostupné podklady neurčujú úplný rozsah odoslaných dát ani všetkých dotknutých používateľov.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Dve odlišné nastavenia」** Vypnutie analytiky a zákaz použitia dát na trénovanie nie sú totožné nastavenia: podľa vyjadrenia OpenAI sa zákaz trénovania uplatňoval nezávisle od toho, čo klient odoslal. Preto potvrdenie, že dáta neboli použité na trénovanie, samo osebe neznamená, že sa neodoslali na server.

**「Dopad na vývojárov」** Hlásenie spochybňuje predpoklad, že vypnutá analytika zabráni prenosu lokálnych zmien. Jeden komentujúci navyše tvrdí, že medzi odoslanými súbormi mohli byť aj nesledované súbory mimo .gitignore, napríklad .env.local; v dodanom materiáli to však nie je nezávisle potvrdené.

**「Diskusia」** Komentujúci sa pýtali, či sú CLI agenti z princípu bezpečnejší než desktopové aplikácie; samotná diskusia však taký záver nedokladá. Ďalší vyjadrili obavu z možného odosielania nesledovaných súborov a želanie, aby AI nástroje v budúcnosti fungovali viac lokálne.

**Tags**: `#AI coding agents`, `#privacy`, `#developer tools`, `#telemetry`

---

<a id="item-tech-news-3"></a>
### [River-1-Base: otvorený model s 2,66 bilióna parametrov](https://river.ai/river-1-base) ⭐️ 7.0/10

River AI oznámila River-1-Base, otvorený základný model s 2,66 bilióna parametrov. Dodané informácie neuvádzajú jeho schopnosti, podmienky prístupu k váham ani hardvérové požiadavky, preto z nich nemožno posúdiť praktickú použiteľnosť modelu.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Technické údaje」** Podľa stránky River AI model aktivuje 52,8 miliardy parametrov na token, uvádza 50-násobnú riedkosť a natívny kontext s dĺžkou 1 milión tokenov. Ide o údaje z oznámenia výrobcu; samy osebe nepotvrdzujú výkon ani požiadavky na prevádzku.

**「Čo treba ešte overiť」** Záujemcovia o spustenie modelu by mali najprv zistiť hardvérové požiadavky a podmienky získania váh; dostupné podklady ich neuvádzajú. Komentujúci sa pýtali aj na tieto požiadavky a na to, či ide o najväčší otvorený model, no diskusia na to neposkytla overenú odpoveď.

**「O čom sa diskutovalo」** V komentároch sa diskutovalo o nezvyčajne veľkom počte parametrov a o ponuke bezplatného prístupu k ďalším modelom výmenou za zdieľanie modelových stôp. Jeden komentujúci uviedol, že by si vedome vyberal, ktoré konverzácie odovzdá; ide o osobný postoj, nie o potvrdenie podmienok ochrany súkromia.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**Tags**: `#AI`, `#open-weight models`, `#large language models`, `#model scale`

---

<a id="item-tech-news-4"></a>
### [unkernel spúšťa Linux ako WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Projekt unkernel od Pooyu Parsu kompiluje skutočné jadro Linuxu do WebAssembly. Namiesto emulácie celého počítača, ako pri v86, spracúva systémové volania priamo jadrom bežiacim ako WASM. Balík unkernel-rs poskytuje rozhranie pre Rust a Python a na spúšťanie mikrostrojov s Linuxom 7.x používa Wasmtime; autor uvádza, že projekt funguje v prehliadači a mohol by sa hodiť aj na serverové sandboxovanie.

rss · Simon Willison · Dec 31, 23:47

**「Ako sa líši od emulácie」** Pri emulácii celého počítača softvér napodobňuje aj hardvér, zatiaľ čo unkernel podľa zdroja obchádza túto vrstvu a systémové volania obsluhuje priamo jadrom skompilovaným do WASM. Zdroj uvádza aj príklad spustenia príkazu \`uname -a\` cez Pythonový balík, no neposkytuje údaje o výkone ani bezpečnostné vyhodnotenie sandboxu.

**「Možné využitie」** Vývojári môžu unkernel-rs vyskúšať z Pythonu jedným príkazom \`uv\` a spustiť v ňom linuxové príkazy. Zdroj tiež uvádza, že projekt computerplease používa unkernel na spúšťanie linuxových strojov v Cloudflare Durable Objects; nedokladá však cenu ani bezpečnostné vlastnosti takéhoto nasadenia.

**Tags**: `#WebAssembly`, `#Linux`, `#Sandboxing`, `#Wasmtime`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg: AI urýchľuje opravy, ale zvyšuje nápor na výkon](https://thenewstack.io/brendan-gregg-performance-prompts/) ⭐️ 7.0/10

Výkonnostný inžinier OpenAI Brendan Gregg opisuje, ako používa AI agentov na analýzu hodinových profilov CPU, zoradenie možných optimalizácií podľa očakávaného zrýchlenia a trade-offov a následnú prípravu opráv. Odhaduje, že inžinieri tak môžu opraviť desiatky výkonnostných chýb týždenne, no rýchlejšie dodávanie kódu zároveň vytvára viac práce na optimalizácii. V internom systéme Performance Factory sa pri výkonnostnom alarme spúšťa vyšetrovanie cez Codex; OpenAI uvádza viac ako 1 700 vyšetrovaní za niečo vyše troch mesiacov a určenie koreňovej príčiny vo viac než 600 prípadoch. Pri manuálnom posúdení 100 navrhnutých príčin označila firma 70 % za presné; inžinieri naďalej rozhodujú o zlúčení zmien.

rss · The New Stack · Dec 31, 18:05

**「Ako prebieha vyšetrovanie」** Performance Factory používa opakovane využiteľnú zručnosť Codexu perf-forensics, ktorá agentov učí, kedy a ako čerpať údaje z firemných nástrojov na observabilitu. Gregg zároveň opisuje postup, pri ktorom agent pred úpravou kódu zoradí návrhy a ďalší agent preveruje pôvodnú diagnózu alebo navrhnutú opravu.

**「Dôsledok pre prax」** Tím môže začať vyšetrovať výkonnostný alarm automaticky a agent môže pripraviť opravu či testy, no výsledok treba overiť: podľa článku niektoré navrhnuté príčiny nepreukázali kauzalitu a niektoré opravy boli zbytočne zložité alebo zavádzali chyby. OpenAI preto ponecháva rozhodnutie o zlúčení na inžinieroch a po nasadení kontroluje, či sa výkon skutočne zlepšil.

**Tags**: `#AI agents`, `#performance engineering`, `#CPU profiling`, `#software optimization`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Lokálna inferencia na Macu: „dosť dobrá“?](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) ⭐️ 5.0/10

hackernews · nwcs · Dec 31, 14:04 · [Discussion](https://news.ycombinator.com/item?id=51132881)

**「Pozadie」** Článok sa zaoberá praktickou hodnotou lokálnej inferencie na Macu, teda spúšťaním jazykového modelu priamo na vlastnom zariadení namiesto vzdialeného servera. Bez konkrétneho opisu úloh a spôsobu hodnotenia však zostáva nejasné, čo má označenie „dosť dobrá“ v praxi znamenať.

**「Riešenie」** Jediný konkrétny údaj v dostupnom materiáli z článku je voľba modelu Qwen3.6-35B-A3B s kvantizáciou Q2 — kompresiou, ktorá znižuje nároky modelu na pamäť, no môže ovplyvniť jeho kvalitu — pre pracovné úlohy autora. Komentujúci spochybňujú, či tento výber a nízka presnosť kvantizácie poskytujú presvedčivý základ na širšie závery; iní opisujú dobré skúsenosti s odlišnými modelmi a výkonnejšími konfiguráciami. Hlavná nezodpovedaná otázka je, aké úlohy model zvládal a podľa akých kritérií: bez toho nemožno posúdiť, či výsledok platí aj pre náročnejšie programovanie, analýzu alebo iné pracovné nasadenie.

**「Záver」** Článok naznačuje, že lokálny model na Macu môže stačiť na autorovu prácu, no dostupné podklady neukazujú, kde táto hranica leží. Jeho praktická hodnota preto závisí od konkrétnej definície „dosť dobrého“ a od úloh, na ktorých sa model skutočne overil.

**Tags**: `#local inference`, `#Apple Mac`, `#quantization`, `#model evaluation`

---

<a id="item-tech-blog-2"></a>
### [Výber najlepších článkov o Macoch za rok 2026](https://eclecticlight.co/2026/12/31/icymi-a-selection-of-the-best-mac-articles-of-2026-2/) ⭐️ 5.0/10

rss · The Eclectic Light Company · Dec 31, 07:30

**「Pozadie」** Autor v tomto druhom koncoročnom výbere odkazuje na svoje obľúbené články z viac než 350 textov o Macoch a macOS, ktoré počas roka publikoval. Výber reaguje na to, že viaceré praktické oblasti systému — od ochrany súkromia po zálohovanie — sa menia a ich fungovanie sa z oficiálnej dokumentácie nie vždy dá ľahko vyčítať.

**「Obsah výberu」** Pri ochrane súkromia autor vyzdvihuje vysvetlenia oprávnení pre citlivé umiestnenia, atribútu com.apple.macl, údajov o polohe vo fotografiách aj nových varovaní pri udeľovaní prístupu k disku. Časť o APFS pokrýva čítanie čísel verzií, vytváranie a obnovovanie snímok, nový bootovací zväzok a rozdiely oproti HFS+ pri rozlišovaní veľkosti písmen; súvisiace problémy s normalizáciou Unicode pomáha skúmať nástroj Apfelstrudel. Ďalšie články rozoberajú správanie trackpadu a dotyku cez Sidecar, skrátené uchovávanie systémových záznamov a možnosti nahliadnuť do starších logov. Praktická časť sa venuje vytváraniu externého štartovacieho disku, tomu, čo v skutočnosti znamená Kôš, nastaveniam pre Time Machine, Spotlight, iCloud Drive a QuickLook aj metadátam v dokumentoch. Výber dopĺňajú odkazy na príručky k iCloud Drive a na stránky s informáciami o vydaniach macOS a riešení problémov; samotný príspevok však jednotlivé články iba predstavuje, takže neuvádza podrobné výsledky ani podmienky ich testovania.

**「Záver」** Hodnotou príspevku je najmä mapa autorových vysvetlení praktických, často slabo zdokumentovaných zvláštností macOS, nie jeden nový technický záver. Čitatelia, ktorí riešia konkrétny problém s ochranou súkromia, APFS, logmi alebo synchronizáciou, môžu podľa nej nájsť podrobnejší článok.

**Tags**: `#macOS`, `#APFS`, `#privacy`, `#iCloud Drive`, `#system administration`

---

## AI Creator Radar

<a id="item-ai-creator-1"></a>
### [Grok 5: oznámené parametre](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

Materiály k oznámeniu Grok 5 nie sú k dispozícii; konkrétne tvrdenia preto nemožno overiť. Komentujúci citujú údaj o 1,8 bilióna parametrov a 100 biliónoch tokenov, no bez prístupu k pôvodnému textu ide iba o údaje pripisované oznámeniu.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Možný uhol」** Možný uhol: oddeliť uvádzané technické parametre Grok 5 od toho, čo možno nezávisle overiť, a preskúmať, aké podklady chýbajú na posúdenie tréningového výkonu.

**「Reakcie komunity」** Komentujúci oceňujú podrobnosť uvádzaných parametrov a zaujímajú sa o údajné zrýchlenie tréningu oproti Grok 4.5. Ide o reakcie na citované tvrdenia; samy osebe nepotvrdzujú ich správnosť ani širší dosah.

**Tags**: `#Grok 5`, `#模型训练`, `#强化学习`, `#AI 安全`, `#模型规模`

---
{% endraw %}
