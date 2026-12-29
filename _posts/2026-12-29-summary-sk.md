---
layout: default
title: "Horizon Summary: 2026-12-29 (SK)"
date: 2026-12-29
lang: sk
---

{% raw %}
> From 26 items, 3 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7: P-384 ako predvolený kľúč](#item-tech-news-1) ⭐️ 8.0/10
2. [Kompromitácia oficiálneho registra Ansible Galaxy](#item-tech-news-2) ⭐️ 8.0/10
3. [Výskum hacknutia terminálu Starlink](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7: P-384 ako predvolený kľúč](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 obsahuje podľa správcov nezvyčajne veľký počet opráv vrátane niektorých bezpečnostných zmien. Vydanie mení predvolený typ kľúča, ktorý vytvorí \`ssh-keygen\` bez určenia typu: namiesto Ed25519 sa teraz použije ECDSA na krivke NIST P-384. Pribudla aj podpora ES384 pre bezpečnostné kľúče FIDO a U2F, ako aj zložených podpisov a certifikátov kombinujúcich ML-DSA-87 s ECDSA P-384; projekt označuje P-384 za dočasnú možnosť pri prechode na postkvantovú kryptografiu.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Súvislosti」** Ed25519 kľúče zostávajú použiteľné a nové možno naďalej vytvárať výslovným zadaním ich typu. Skripty, ktoré volajú \`ssh-keygen\` bez parametra určujúceho typ kľúča, však po aktualizácii vytvoria kľúč P-384.

**「Dopad na používateľov」** Správcovia skriptov závislých od predvoleného Ed25519 by mali skontrolovať volania \`ssh-keygen\` a prípadne doplniť typ kľúča, aby zachovali doterajšie správanie. Vydanie uvádza aj zraniteľnosť typu use-after-free, ktorú bolo možné vzdialene zneužiť pri použití multiplexovania relácií s nepredvoleným režimom \`-O proxy\` na pripojenie k dôveryhodnému, ale škodlivému serveru.

**「Diskusia komunity」** Jeden komentujúci víta odklon od kompresie na tejto vrstve a považuje ho za lepšie oddelenie zodpovedností, pričom spomína aj jej kryptografické riziká. Iní sa pýtajú na praktické riziko opätovného použitia nonce pri prechode na ECDSA a na možnosti nasadenia postkvantového OpenSSH; ide o otázky a názory diskutujúcich, nie o potvrdené závery.

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#cryptography`, `#software releases`

---

<a id="item-tech-news-2"></a>
### [Kompromitácia oficiálneho registra Ansible Galaxy](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Bezpečnostná firma Lava uvádza, že útočník 7. decembra 2026 zneužil zero-day zraniteľnosť a kompromitoval produkčnú infraštruktúru Ansible Galaxy. Organizácie, ktoré od tohto dátumu stiahli kolekcie priamo alebo cez zrkadlo či cache, by mali overiť ich integritu; dostupné podklady nemenia toto varovanie na potvrdenie, že konkrétny balík bol pozmenený.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Kontext incidentu」** Lava tvrdí, že kompromitáciu odhalila 26. decembra a v ten istý deň ju oznámila spoločnosti Red Hat. Podľa dostupného vyhľadávacieho výsledku bol Galaxy následne offline; tieto údaje pochádzajú z hlásenia Lavy a sekundárnych správ, nie z nezávislého technického potvrdenia.

**「Čo majú preveriť používatelia」** Správcovia by mali skontrolovať kolekcie stiahnuté od 7. decembra vrátane tých získaných cez zrkadlá alebo cache a overiť ich integritu.

**「Diskusia」** Jeden komentujúci upozorňuje, že pri preverovaní môže pomôcť evidencia nainštalovaných kolekcií a rolí vrátane verzií, ciest, zdrojov a dátumov. Iní diskutujúci hovoria všeobecne o rizikách repozitárov balíkov a obmedzovaní vystavených služieb; tieto názory samy osebe nepotvrdzujú ďalšie fakty o incidente.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.pk-sharma.com/briefing/ansible-galaxy-offline-lava-says-attack-came-19-days-before-it-was-found">Ansible Galaxy: Lava dates the attack 19 days before ...</a></li>

</ul>
</details>

**Tags**: `#software supply chain security`, `#Ansible`, `#open source`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [Výskum hacknutia terminálu Starlink](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

Prednáška na 40. Chaos Communication Congress predstavuje bezpečnostný výskum používateľského terminálu Starlink. Dodaný opis neuvádza technické podrobnosti zraniteľnosti ani postup jej zneužitia.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Kontext」** Stránka konferencie opisuje výskum ako prvý známy úplný vzdialený exploit proti terminálu Starlink: podľa nej stačí prístup do miestnej siete a netreba fyzický prístup k zariadeniu.

**「Čo uvádzajú komentujúci」** Komentujúci tvrdia, že SpaceX opravila službu TFTP ešte v deň nahlásenia; iný komentár uvádza odmenu 100 000 dolárov a pozvanie výskumníkov do Redmondu na prácu na zabezpečení ďalších častí systému. Ide o tvrdenia z diskusie, nie o nezávisle potvrdené údaje.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Starlink`, `#embedded systems`, `#hardware security`

---
{% endraw %}
