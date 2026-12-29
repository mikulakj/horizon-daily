---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 26 items, 3 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 adds fixes and changes ssh-keygen’s default](#item-tech-news-1) ⭐️ 8.0/10
2. [Report alleges Ansible Galaxy compromise](#item-tech-news-2) ⭐️ 8.0/10
3. [A SpaceX Odyssey: Starlink Terminal Security Research](#item-tech-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 adds fixes and changes ssh-keygen’s default](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 includes an unusually large batch of bug fixes, some with security impact, and the project’s first stated response to uncertainty about classical cryptography. The release changes ssh-keygen’s default key type from Ed25519 to ECDSA on NIST P-384, adds ES384 support for FIDO and U2F keys and certificates, and supports composite signatures and certificates combining ML-DSA-87 with ECDSA P-384. The project describes P-384 as an interim option as it moves toward post-quantum cryptography; the supplied release account does not say how many fixes came from Anthropic’s scanner.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Key types and composite signatures」** SSH key-generation tools can choose a default type when a command does not specify one, so changing that default affects newly generated keys but does not by itself invalidate existing keys. Composite signatures combine a post-quantum algorithm with a classical one; OpenSSH 10.7’s stated combination is ML-DSA-87 and ECDSA P-384.

**「What users should check」** Scripts that run ssh-keygen without specifying a key type will now create ECDSA P-384 keys instead of Ed25519 keys. Users who want Ed25519 can still request it explicitly, and existing Ed25519 keys remain usable.

**「Community discussion」** One commenter welcomed moving compression away from this protocol layer, arguing that it better separates responsibilities and noting compression’s cryptographic risks. Another asked about nonce-reuse precautions when using ECDSA; the comment raises an operational question but does not establish that the new default introduces a problem.

**Tags**: `#OpenSSH`, `#security`, `#post-quantum cryptography`, `#cryptography`, `#software releases`

---

<a id="item-tech-news-2"></a>
### [Report alleges Ansible Galaxy compromise](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A report alleges that Ansible Galaxy, Ansible’s official registry, was compromised. Organizations that downloaded collections after December 7 are advised to verify their integrity; the available item does not identify any altered collection.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Incident timeline」** Lava says it discovered the compromise on December 26, reported it to Red Hat that day, and that Galaxy has been offline since. These are claims in Lava’s report, not independent confirmation.

**「Community response」** One commenter pointed readers to an Ansible forum post intended to help inventory installed collections and roles, including their versions, paths, sources, and dates. Other comments speculated about AI and repository security, but did not provide evidence about this incident.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#software supply chain security`, `#Ansible`, `#open source`, `#cybersecurity`

---

<a id="item-tech-news-3"></a>
### [A SpaceX Odyssey: Starlink Terminal Security Research](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

A 40C3 conference talk presents research into hacking the Starlink user terminal. The supplied event description does not provide technical details sufficient to assess the findings independently.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Technical context」** The event page describes the research as a remote full-chain exploit requiring local network access but no physical access to the terminal.

**「Community discussion」** Commenters report that SpaceX fixed a TFTP daemon issue on the same calendar day it was reported; one also says the researchers received a $100,000 bounty and were invited to help harden the wider stack. These are commenter accounts, not independently established details in the supplied event description.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Starlink`, `#embedded systems`, `#hardware security`

---
{% endraw %}
