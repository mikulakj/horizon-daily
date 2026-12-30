---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 28 items, 6 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: Linux remote kernel memory corruption](#item-tech-news-1) ⭐️ 8.0/10
2. [Reported glibc Bug May Enable Local Privilege Escalation](#item-tech-news-2) ⭐️ 7.0/10
3. [In-Place Memory Conversion for Confidential VMs](#item-tech-news-3) ⭐️ 7.0/10
4. [Vercel AI SDK fixes event-loop blocking from denied tool calls](#item-tech-news-4) ⭐️ 7.0/10

**Technology Blog**
1. [A Datasette Video Advent Calendar Retrospective](#item-tech-blog-1) ⭐️ 7.0/10
2. [Marianne North’s Tree Portraits](#item-tech-blog-2) ⭐️ 5.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: Linux remote kernel memory corruption](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A disclosure reports ConfusedTCP, a Linux kernel issue that can cause remote memory corruption on the default configuration. The supplied item does not specify affected versions, a fix, or the conditions needed to trigger it, so its scope and exploitability cannot be established from the item alone.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Technical context」** The disclosure says the issue became possible in Linux v3.6, released on 2012-09-30: the kernel follows a pointer to a per-CPU statistics counter and increments it, corrupting kernel memory. The reported outcomes include a kernel panic and potentially remote code execution.

**「Practical note」** The source does not establish which current kernel releases or distributions are affected, so administrators should consult the disclosure and their distribution’s security advisories before deciding whether a mitigation or update applies.

**「Reader discussion」** One commenter cautioned that the disclosure’s “universal” impact characterization was incorrect and said Linux 7.4 was not affected. Another supplied an iptables command they said was mangled in the mailing-list archive; neither comment independently establishes the issue’s affected-version scope or mitigation status.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security`, `#TCP/IP`, `#memory corruption`

---

<a id="item-tech-news-2"></a>
### [Reported glibc Bug May Enable Local Privilege Escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 7.0/10

Wakefield reports a glibc bug that may allow local privilege escalation. The supplied item does not specify affected glibc versions, confirmed exploitability conditions, or a fix, so the “root without a password” framing is not independently established here.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Reported trigger」** Wakefield’s account describes setting LANGUAGE=de and OUTPUT\_CHARSET=UTF-7 on Debian 12, then running su with invalid arguments. The reported issue involves glibc’s handling of the charset setting during message processing.

**「Discussion」** One commenter outlined a possible chain involving a missed environment-variable blacklist, programmable charset substitutions, ignored options, and NUL-byte handling. Another said they could not test the claim because they did not find an exploit.py in the article; these are commenter observations, not independent validation.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#Linux`, `#privilege escalation`

---

<a id="item-tech-news-3"></a>
### [In-Place Memory Conversion for Confidential VMs](https://lwn.net/Articles/1113887/) ⭐️ 7.0/10

At KVM Forum 2026, two back-to-back presentations covered converting confidential-VM memory pages in place between private and shared states, tracking those states, and the Linux kernel and QEMU work still needed. The supplied account does not specify implementation details or report completed support.

rss · LWN.net · Dec 29, 14:20

**「Why memory state matters」** Confidential computing uses hardware to keep VM memory private from the host. In-place conversion concerns changing whether pages are private or shared while tracking that state.

**Tags**: `#confidential computing`, `#KVM`, `#virtualization`, `#Linux kernel`, `#QEMU`

---

<a id="item-tech-news-4"></a>
### [Vercel AI SDK fixes event-loop blocking from denied tool calls](https://thenewstack.io/vercel-sdk-event-loop/) ⭐️ 7.0/10

Vercel shipped fixes for the AI SDK in versions 7.1.22 and 6.0.355. In a contributor’s local benchmark, replaying denials for 6,700 tool calls in a 985 KB message made a Node.js health check take over eight seconds; with the fix, the delay fell to 197 milliseconds. The test used a mock model, so the delay came from SDK processing before meaningful model inference.

rss · The New Stack · Dec 29, 22:55

**「Why the loop was blocked」** When users deny agent tool calls, the SDK records those decisions in the conversation. The reported bug caused it to search the message again for each denied call; the fix adds an index to locate tool calls without repeatedly scanning the message.

**「Who should check」** Developers using the affected SDK lines can upgrade to 7.1.22 or 6.0.355 to get the fix. The benchmark shows a severe slowdown under a concentrated workload, but the source says it does not establish how often that workload occurs in production.

**Tags**: `#Vercel AI SDK`, `#Node.js`, `#event loop`, `#AI agents`, `#performance`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [A Datasette Video Advent Calendar Retrospective](https://simonwillison.net/2026/Dec/29/advent-calendar-retrospective/) ⭐️ 7.0/10

rss · Simon Willison · Dec 29, 20:24

**「Background」** Simon Willison made a daily video for Datasette’s December 1–25 advent calendar to address a documentation gap and to get more practice making screencasts. Many features had been explained mainly through READMEs and release notes; the calendar offered a way to show them in action, but packing launches into a daily series risked making major releases harder to distinguish.

**「Solution」** Willison recorded 22 videos and Alex Garcia made three. His reliable starting point was a 10–20-minute single take: when he stumbled, he paused and repeated the section, then cut the false starts rather than assembling many clips. Descript handled recording, transcript-driven edits, and audio cleanup; after exporting MP4s, he used MacWhisper for subtitles and coding agents to correct them. For the last few videos, GPT-6.3 Astra and Claude Opus 5.6 edited from the video and SRT, using tools such as ffmpeg, frame contact sheets, and audio analysis. Willison says their edits were comparable to, or slightly better than, his own, though the account offers no broader test of how well that approach generalizes. He also used Claude to turn lightly edited transcripts into web pages with selected screenshots, keeping the prose close to what he had actually said. When Descript lost a screen recording, Claude recovered the raw files from its cache, enabling a final edit from those files. Across 25 videos, the series totaled 20,164 views at the time of writing, with a median of 647; Willison treats those numbers as secondary to the documentation and practice goals.

**「Takeaway」** The calendar helped Willison build a repeatable workflow and pushed ten major features across the finish line, but he concludes that the crowded series was not the best way to give those launches focus. He expects to keep making demo videos throughout the year and use streaks for practice, without repeating this exact format.

**Tags**: `#video-editing`, `#coding-agents`, `#content-workflows`, `#Datasette`, `#AI-assisted-media`

---

<a id="item-tech-blog-2"></a>
### [Marianne North’s Tree Portraits](https://eclecticlight.co/2026/12/29/portraits-of-trees-marianne-north/) ⭐️ 5.0/10

rss · The Eclectic Light Company · Dec 29, 12:30

**「Background」** Marianne North turned to painting flowers after her singing voice failed, then made travel and the depiction of flora her life’s work. This post traces that work through selected tree paintings, showing how widely she travelled and placing each scene in its botanical and historical setting.

**「Solution」** The tour begins in California in 1875, with two Lake Tahoe views, a painting of the sequoias at Calaveras Grove, and Yosemite’s waterfall. The accompanying notes identify local trees and recall the controversy over giant sequoias felled or stripped of bark for exhibition. North’s route then moves to Borneo and Singapore, where palms and the nam-nam tree appear; the post contrasts the forest shown in her Singapore scene with later clearing as the rubber industry expanded. A Himalayan view near Shimla follows, then an Australian grevillea branch and the Swan River, where the author leaves one background tree unidentified. Her Seychelles paintings range from cliffs and palms to a close study of the capucin tree, later named Northia seychellana in her honour, and a view of coco de mer palms known for their exceptionally large seeds. North’s travels ended with a visit to Chile in 1884; the post closes by noting that more than 800 of her botanical paintings are displayed at Kew.

**「Takeaway」** North’s paintings form a record of flora encountered across a remarkable range of landscapes, while the notes make each work a small meeting point of place, botany, and history. The post is chiefly a descriptive gallery tour rather than an account of her artistic methods, but it gives readers a clear sense of the geographic breadth of her project.

**Tags**: `#Marianne North`, `#botanical art`, `#tree painting`, `#art history`, `#botany`

---
{% endraw %}
