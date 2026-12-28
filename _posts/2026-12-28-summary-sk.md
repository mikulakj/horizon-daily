---
layout: default
title: "Horizon Summary: 2026-12-28 (SK)"
date: 2026-12-28
lang: sk
---

{% raw %}
> From 27 items, 5 important content pieces were selected

---

**Technology News**
1. [Projekt Linux man-pages údajne končí pre nedostatok financií](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 mení predvolený typ kľúča a pridáva postkvantové podpisy](#item-tech-news-2) ⭐️ 8.0/10
3. [Kompromitácia Ansible Galaxy: skontrolujte kolekcie](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop: sporný šifrovaný binárny súbor](#item-tech-news-4) ⭐️ 7.0/10
5. [Ako hackovali terminál Starlinku](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Projekt Linux man-pages údajne končí pre nedostatok financií](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Správa, na ktorú odkazuje položka, uvádza, že projekt Linux man-pages sa pre nedostatok financií už nebude udržiavať. Keďže nie je k dispozícii samotný zdrojový obsah, položka neuvádza podrobnosti o financovaní, rozsahu zastavenia údržby ani o plánoch do budúcnosti.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Čo projekt pokrýva」** Man-pages sú referenčnou dokumentáciou k rozhraniam a správaniu Linuxu; diskusia naznačuje, že projekt zahŕňa stránky, ktorých obsah si používatelia cenia pre presnosť a zrozumiteľnosť. Z komentárov však nemožno určiť, ktoré stránky spravuje tento projekt a ktoré udržiavajú samostatne jednotlivé softvérové balíky.

**「Čo hovoria diskutujúci」** Viacerí diskutujúci vyzdvihli technickú hodnotu a kvalitu písania man-pages; jeden spomenul osobnú skúsenosť s ich užitočnosťou pri štúdiu a práci. Iný upozornil na prepúšťanie dokumentačných pracovníkov a ďalší sa pýtal, ktoré stránky projekt vlastne spravuje — ide o názory a otázky z diskusie, nie o potvrdené vysvetlenie príčin ani rozsahu zmeny.

**Tags**: `#Linux`, `#documentation`, `#open source`, `#funding`, `#software maintenance`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 mení predvolený typ kľúča a pridáva postkvantové podpisy](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 prináša podľa správcov mimoriadne veľký balík opráv; za približne 2,5 mesiaca od vydania 10.6 pribudlo v kódovej základni viac zmien než za celý rok 2025. V časti týkajúcej sa kryptografie mení predvolený typ kľúča nástroja ssh-keygen z Ed25519 na ECDSA na krivke NIST P-384, pridáva podporu ES384 pre bezpečnostné kľúče FIDO a U2F a umožňuje zložené podpisy a certifikáty kombinujúce ML-DSA-87 s ECDSA P-384. Existujúce kľúče Ed25519 zostávajú použiteľné a možno ich aj naďalej výslovne vytvárať; skripty, ktoré typ kľúča neurčujú, však teraz vytvoria iný typ. Správcovia označujú P-384 za dočasnú možnosť počas prechodu k postkvantovej kryptografii.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Kontext」** Projekt uvádza, že reaguje na rastúcu neistotu okolo klasickej kryptografie, najmä kryptografie konečných polí a eliptických kriviek v 256-bitových prvočíselných poliach. Deklarovaným cieľom je urýchliť prechod na postkvantovú kryptografiu a dovtedy uprednostňovať klasické algoritmy s väčšou bezpečnostnou rezervou.

**「Dopad na používateľov」** Správcovia skriptov a systémov, ktoré spúšťajú ssh-keygen bez určenia typu kľúča, by mali skontrolovať, či im nový predvolený ECDSA kľúč vyhovuje; používatelia môžu naďalej výslovne zvoliť Ed25519. Vydanie obsahuje aj bezpečnostné opravy, no dodaný zdroj neuvádza, koľko zmien súvisí so skenerom Anthropic ani koľko opráv pochádza z jeho hlásení.

**「Diskusia」** Jeden komentujúci víta odklon od kompresie na tejto vrstve a argumentuje oddelením zodpovedností aj kryptografickými rizikami. Iní sa pýtajú na praktické dôsledky návratu k ECDSA, napríklad opätovné použitie nonce a prevádzkové opatrenia, no komentáre na tieto otázky neposkytujú overenú odpoveď.

**Tags**: `#OpenSSH`, `#cybersecurity`, `#post-quantum cryptography`, `#cryptography`

---

<a id="item-tech-news-3"></a>
### [Kompromitácia Ansible Galaxy: skontrolujte kolekcie](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy, oficiálny register na distribúciu automatizačného obsahu pre Ansible, bol podľa dostupného súhrnu kompromitovaný. Organizáciám sa odporúča overiť integritu kolekcií stiahnutých od 7. decembra vrátane tých získaných cez zrkadlo alebo vyrovnávaciu pamäť; úplný rozsah ani technický mechanizmus incidentu tu nie sú doložené.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Kontext incidentu」** Register Ansible Galaxy je distribučný kanál pre kolekcie, ktoré môžu používatelia začleniť do automatizačných prostredí. Blog spoločnosti Lava uvádza, že 26. decembra 2026 zistila zneužitie zero-day zraniteľnosti v produkčnej infraštruktúre Galaxy; ide o tvrdenie tohto blogu, nie o nezávislé potvrdenie.

**「Čo majú správcovia urobiť」** Správcovia, ktorí od 7. decembra získali kolekcie z Galaxy priamo alebo cez zrkadlo či cache, by mali skontrolovať ich integritu a zistiť, ktoré verzie a zdroje majú nainštalované.

**「Diskusia」** Jeden z komentujúcich upozornil na praktickú potrebu inventarizovať nainštalované kolekcie a role vrátane ich verzií, ciest, zdrojov a dátumov. Iní vyjadrili obavy z vystavených systémov a zvýšeného rizika pre repozitáre balíkov; išlo o názory diskutujúcich, nie potvrdené zistenia o rozsahu incidentu.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Ansible`, `#open source`, `#registry compromise`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop: sporný šifrovaný binárny súbor](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Dodané podklady neobsahujú pôvodný príspevok ani nezávislé potvrdenie toho, čo binárny súbor robil, preto samotný titulok nedokazuje, že Anthropic do Claude Desktop vložil trójskeho koňa. Diskutujúci na Hacker News tvrdí, že aplikácia obsahovala 255 kB šifrovaný súbor \`resources/umber-finch.bin\` bez lokálneho kľúča; podľa jeho opisu sa kľúč posielal zo servera v odpovedi \`/device\_check\_token\` a následný šifrovaný report sa ťažko kontroloval. Ide o tvrdenia komentujúceho, nie o nezávisle overené zistenia.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Kontext」** Správy o tomto prípade uvádzajú, že Addy Osmani z Anthropic označil kontrolu zariadenia za test zameraný na odhaľovanie hromadne zakladaných účtov a predajcov a že Anthropic ju následne vypol. Ide o informácie z externých správ; dostupný zdrojový príspevok tu nie je k dispozícii na priame overenie.

**「Reakcie komunity」** Komentujúci kritizujú najmä to, že serverom odomykateľný kód s nepriehľadným sieťovým reportom sťažuje používateľom kontrolu správania aplikácie. Niektorí vyjadrujú stratu dôvery alebo obavy z rozsahu oprávnení nástrojov napojených na poskytovateľa inferencie; tieto reakcie sú názory a samy osebe nedokazujú škodlivú činnosť.

<details><summary>References</summary>
<ul>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Claude Desktop`, `#software supply chain`, `#privacy`, `#transparency`

---

<a id="item-tech-news-5"></a>
### [Ako hackovali terminál Starlinku](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

Prednáška „A SpaceX Odyssey: Hacking the Starlink User Terminal“ sa venuje bezpečnostnému kompromitovaniu používateľského terminálu Starlinku. Komentujúci uvádzajú, že SpaceX opravila chybu v démonovi TFTP ešte v deň jej nahlásenia; dodané podklady však neobsahujú technické podrobnosti o zraniteľnosti ani exploite.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Ako sa terminál pripája」** Terminál Starlinku, označovaný aj ako Dish, slúži ako vstupný bod do satelitnej siete. Podľa stránky prednášky SpaceX na obmedzenie pripájania neoprávnených zariadení vo veľkej miere používa mTLS s hardvérovo chránenými prihlasovacími údajmi klientov.

**「Dôsledok pre používateľov」** Komentár uvádza, že oprava démona TFTP prišla v ten istý kalendárny deň, keď SpaceX dostala hlásenie. Používatelia z toho môžu vyvodiť, že daná chyba bola opravená rýchlo, no podklady neuvádzajú, ktorých verzií alebo zariadení sa oprava týkala.

**「Reakcie komunity」** Jeden komentujúci chváli údajne rýchlu opravu, odmenu 100 000 dolárov a následné spevnenie ďalších častí systému; tieto tvrdenia sú v diskusii, nie v dodanom opise prednášky. Iný komentujúci sa pýta, prečo bola chyba nahlásená SpaceX, a nie Ukrajincom.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey : Hacking the Starlink User Terminal - 40 C 3</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#embedded systems`, `#Starlink`, `#hardware security`

---
{% endraw %}
