---
title: "I Asked an AI Panel to Read the Voynich Manuscript"
date: 2026-12-24
author: "SocraticDev"
image: /images/voynich-ai-panel-v2.png
tags:
  - ai
  - devops
  - philosophy
  - fun
is_archived: false
---

> **AI generated with Mistral.AI.** This post was drafted with Mistral.AI from my research notes. The named experts and their dialogue are fictional personas, not real scholars. Their cold-read hypotheses are not a decipherment, a peer-reviewed finding, or established Voynich scholarship.

As a DevOps engineer, I spend much of my time turning vague problems into observable, testable pipelines. As a philosopher, I am interested in the moment when a coherent explanation starts feeling more certain than the evidence deserves. The Voynich manuscript let me indulge both habits at once.

I have my own copy of the manuscript facsimile published by Yale's Beinecke Library and Yale University Press, and I have perused the whole thing. I have also listened to podcasts and watched YouTube videos about it. Each encounter made the book feel simultaneously more familiar and more mysterious. Knowing the scholarship is not quite the same as looking at a plant, a diagram, or a line of strange writing and wondering what it was doing there.

I wanted a more intimate kind of insight. Could AI help me examine the pages rather than merely recite what everybody says about them?

### The manuscript before the experiment

The [Voynich manuscript](https://en.wikipedia.org/wiki/Voynich_manuscript) is an illustrated codex handwritten in an undeciphered script usually called "Voynichese". Radiocarbon dating of samples of its parchment produced a range of 1404–1438. That dates the material, however, not the meaning of the text. The manuscript is named after Wilfrid Voynich, the book dealer who purchased it in 1912, and it has been held by Yale University's Beinecke Rare Book and Manuscript Library since 1969.

[Yale's own introduction](https://beinecke.library.yale.edu/beinecke/collections/beinecke-cipher-voynich-manuscript) describes six broad sections: plant specimens; astronomical and astrological drawings; balneological scenes of baths and bathing; cosmological medallions; pharmaceutical drawings of herbs and roots; and unillustrated text, possibly recipes, marked by star-like flowers. The Beinecke also makes high-resolution images of the entire manuscript available through its digital library.

Most important for what follows: the manuscript has never been demonstrably deciphered. None of the panel's conclusions below should be mistaken for a solution.

### A cold read, with the tooling left visible

I began with two questions: **what is the theme of the book, and who commissioned it?** Then I imposed the experiment's most important constraint: the expert personas had to examine the document without using prior knowledge of this specific manuscript. They were to describe what was visible before reaching for Wikipedia's worth of explanations.

This was not a literal swarm of independent AI agents. It was one model running separate, disciplined passes, each with its own lens. The value was separation of concerns, not parallel consciousness.

The DevOps part was less glamorous but essential. The original PDF was too large and blocked from automated fetching, so I compressed it locally and uploaded the smaller file. The page images were then extracted programmatically, producing a digital working set of 211 images. A classification sweep mapped the document before targeted persona passes examined a representative sample of roughly 25 pages. My own cover-to-cover reading of the facsimile did not mean that the AI had seen every page equally.

Finally, I introduced an adversarial reviewer and asked that uncertainty be flagged rather than polished away. I saved the findings and caveats in a Knowledge topic, and the resulting procedure as a reusable `/voynich-panel` skill, so that the method could survive the session.

### 1. Meet the personas

The panel members were given human names and deliberately fictitious job titles. They are narrative handles for scoped prompts, not real people who participated in the research.

| Persona          | Fictitious job title             | Lens                                                      |
| ---------------- | -------------------------------- | --------------------------------------------------------- |
| Dr. Elena Voss   | Manuscript-production auditor    | Codicology: materials, layout, foldouts, and production   |
| Julien Mercier   | Ductus and correction specialist | Paleography: letterforms, hands, spacing, and corrections |
| Dr. Miriam Bell  | Visual-taxonomy curator          | Iconography and the history of science                    |
| Dr. Priya Nair   | Historical-botany reviewer       | Biology: whether the plants resemble identifiable species |
| Thomas Reed      | Liturgical-structure examiner    | Theology and religious imagery                            |
| Dr. Leila Haddad | Esoteric-tradition comparator    | Kabbalistic, occult, and Islamic contexts                 |
| Victor Kessler   | Classical-cipher analyst         | Cryptology and the behavior of the script                 |

### 2. What the panel thought it saw

**Dr. Elena Voss, manuscript-production auditor.** "The parchment looks remarkably homogeneous: cream-colored leaves, one text block per page, and a careful but economical layout. The foldouts and stitched strips are especially interesting. They suggest a designed reference apparatus rather than casual notes. Uniform dimensions and ruling discipline make the book look like a single production campaign. From the scans, I would say one workshop and one moment—although images alone cannot prove that."

**Julien Mercier, ductus and correction specialist.** "The script is the central oddity. It looks fluent, cursive, and alphabetic, with word spacing, paragraph breaks, and line wrapping at the right margin. In other words, it behaves like natural language being written at speed, not like random gibberish. Yet it matches no Latin, Greek, Hebrew, or vernacular alphabet I could place. I also saw at least two hands, Arabic-style numerals in later corner foliation (48, 53, 93) in a different hand and ink, and a one-word marginal addition that looked like a correction. Those are the habits of a working text."

**Dr. Miriam Bell, visual-taxonomy curator.** "I found five iconographic programs in our sample. Botanical pages dominate, usually showing one plant from root to flower with text wrapped around it. Circular diagrams use radial patterns and small human figures, suggesting zodiac or calendar imagery. Balneological scenes place nude figures in interconnected vessels and pools, some holding scales or containers; another band includes an arc and a serpent. Pharmaceutical pages arrange roots, plant parts, jars, and tower-like containers. Finally, dense text-only pages use star-like paragraph markers, structurally evoking a recipe collection. This is not a random doodle; it is an information architecture."

**Dr. Priya Nair, historical-botany reviewer.** "The plants borrow real botanical conventions: root systems, leaf venation, and seed pods. But I could not confidently match a single drawing in our sample to an identifiable species. Perhaps they are composites or highly stylized plants; perhaps copying errors accumulated; perhaps obscurity was deliberate. I would not build an argument for a practical herbal on plant identification alone."

**Thomas Reed, liturgical-structure examiner.** "In the pages I sampled, I saw no Christian imagery, crosses, saint attributes, or prayer layout. The diagrams seemed compatible with the astrological-medicinal mainstream of the period rather than with a specifically liturgical book. That is an absence in my sample, not proof that religious meaning is absent from the entire manuscript."

**Dr. Leila Haddad, esoteric-tradition comparator.** "I looked for seals, invocation layouts, and the kind of structure I would expect in a kabbalistic or magical grimoire. I did not find them in the sample. The obscured script keeps those possibilities open, but obscurity by itself is not evidence of occultism."

**Victor Kessler, classical-cipher analyst.** "The line wrapping, repeated word-initial marker glyphs, red emphasis, and correcting-hand behavior made the text look more like natural language written in a private or invented script than like a simple substitution cipher over Latin. But I refused to issue a verdict from images alone. That question needs computational analysis of the actual text."

Taken together, the panel converged on an **illustrated technical compendium**: perhaps a practical reference for medicine or physic, with astrological timing, therapeutic bathing, compounded remedies, and a recipe register. It resembled a physician-apothecary's luxurious working manual.

On commissioning, the evidence pulled in two directions. Parchment throughout, full-color illustration, large foldouts, and the sheer volume of labor suggested a well-funded project. Yet the sampled pages showed no heraldry, owner portrait, dedication, or ex libris. The modest page size, efficient layout, and corrections prioritized function over display. The panel's honest answer was therefore limited: the pages supported **a well-funded private commission for practical use**, but no individual or community could be named without provenance documents.

That was a coherent story. Perhaps too coherent.

### 3. The differential examiner crashes the panel

At this point I introduced **Dr. Mara Venn**, a fictitious **adversarial differential diagnostician** whose job was to attack every conclusion by reductio ad absurdum. She ordered new, targeted tests on the most diagnostic folios—the first leaves, foldout strips, and circular-diagram region—rather than another summary of the same sample.

**Mara Venn:** "Before I accept 'medical reference work', I want new evidence, not another summary of the same sample. Show me the first leaves, the foldouts, and the circular diagrams."

**Elena Voss:** "The foldouts still suggest planned consultation. But you are right: production quality tells us how the object was made, not what its text means."

**Mara Venn:** "My vision pass on scan page 02 reports a pasted bookplate: a shield with 'Lux et Veritas', the Hebrew word 'אור', 'YALE UNIVERSITY LIBRARY', 'Gift of HANS P. KRAUS', and handwritten curation notes. That gives us a modern institutional chain of custody. It says nothing about the medieval owner."

**Elena Voss:** "Agreed. A bookplate can document later custody without identifying an author or patron. The later foliation shows that subsequent handlers numbered and curated the book. One possible inference is that later owners valued it as an object or protected knowledge even if they could not read it—but that does not identify the medieval commissioner."

**Mara Venn:** "My vision pass on scan page 122 reports Latin in the diagram rings: 'primum mobile', 'decimum', and 'undecimum', with numerals 10 and 11. Scan pages 127–128 appear to contain a ship, a central goat surrounded by figures, the names 'Leo', 'Cancer', and 'Taurus', plus crosses and red and green marks. Julien, what happens when legible Latin sits beside the unknown script?"

**Miriam Bell:** "The ship, goat, and zodiac names belong squarely to my visual taxonomy. If the readings hold, I would reclassify that region as cosmological and astrological rather than simply calendrical."

**Julien Mercier:** "If those readings survive high-resolution review, they suggest selective concealment: the navigation system is readable while the payload is not. But I must flag the weakest link in your chain. These Latin transcriptions came from your vision examiner at limited resolution. They are probable, not proven."

**Victor Kessler:** "Then 'a private alphabet' is not enough. Deliberate protection of content—a cipher, or trade secrecy around medical, alchemical, or pharmaceutical knowledge—moves up my differential. It is still not proof."

**Priya Nair:** "My objection is simpler. If the book was made for use, its user had to be able to use it. I cannot identify the plants. An herbal whose plants cannot be identified is a contradiction in terms."

**Mara Venn:** "Exactly. Either the drawings are not meant to represent real plants, or the book's function is not practical reference. But corrections, line wrapping, paragraph apparatus, and foldouts make the object behave like a used working text. My parsimonious resolution is that the plant images may be coded labels rather than identifiable botany. That destroys the panel's original reason for calling it a working manual while leaving the conclusion standing."

**Thomas Reed:** "And the reported crosses and 'primum mobile' mean that you dismissed a devotional-philosophical reading too quickly."

**Leila Haddad:** "I would bring that hypothesis back into the differential. Theology-adjacent does not mean proven, but it should not be eliminated by an early vote. The same transcription caveat applies."

**Mara Venn:** "Then there is the luxury-versus-use paradox. Full parchment, color, and foldouts are expensive; heraldry, portraits, and dedications are absent. Perhaps patron, author, and user were the same person or small circle: a self-commissioned specialist rather than an anonymous wealthy patron."

**Elena Voss:** "Fewer assumptions, perhaps. Not less parchment."

**Mara Venn:** "Finally, forgery. An unreadable book sounds cheap to fake because nobody can check it. But this artifact reportedly contains correcting hands, ink bleed-through, reused and damaged leaves, consistent aging, a coherent apparatus, and planned foldouts. A forger must counterfeit the composition process, not just the object. Across hundreds of pages, that becomes more expensive than honest work. Still, images cannot eliminate a patient modern forger. Ink and parchment dating requires a laboratory."

Mara's resulting differential was deliberately provisional:

1. **An expert's private, deliberately enciphered technical corpus**, combining medicine or physic, astrological timing, and remedy preparation in a Latinate milieu—self-commissioned or made for one discreet principal.
2. **A commissioned book of protected professional knowledge**, with legible navigation and concealed content intended to keep competitors out.
3. **A devotional-philosophical work**, revived by the reported crosses and cosmological labels rather than eliminated by the panel's first pass.
4. **A modern or early-modern forgery**, ranked last because of the artifact's internal economy but not eliminated by images alone.

**Mara Venn:** "A diagnosis without a test is only a guess. Re-read the Latin ring labels at maximum resolution, examine the correcting-hand passages, and obtain ink-and-parchment dating. The first two need better images; the third needs a lab."

#### A fictional guest: the novelist who imagined a maker

After the differential, I invited one more AI persona: **Elias Marlowe**, an invented novelist with a Capote-inspired interest in character, place, and motive. He was not an eighth lens and was not asked to test the evidence. He was asked to do what the panel had refused to do—imagine a human being behind the object.

> **Fiction, not findings.** Marlowe is an original persona, not Truman Capote or any other real author; no real writer participated. The scene below is built from the panel's observations, but it is not a historical claim about the manuscript's actual creator.

**Elias Marlowe:** "Let us suppose the book began with a man who could not afford to be misunderstood.

His name, in this invention, is **Anselm Vey**: physician, apothecary, and astrologer to a minor Alpine court. His remedies work often enough to be valuable, and his theories fail often enough to be dangerous. So he does what careful people do when knowledge is both precious and portable—he writes it down.

But he does not commission a book for display. No portrait of a patron. No coat of arms. No dedication. The patron, author, and user may be the same person. The parchment is excellent because the work matters; the absence of ceremony is not humility but discretion.

He hires more than one hand. A senior scribe establishes the ductus; a younger copyist learns it and introduces small corrections. Foldouts are stitched in so a diagram can be opened beside a bed or a still. The book is not the work of one hand, but of one intention. The plants are not meant to be identified by a botanist. They are labels in a private pharmacopoeia: this leaf means the fever draught, that root means the purge. To an outsider, the herbal is unidentifiable. To its owner, it is a working index.

The circular diagrams tell him when to begin. In Anselm's design, the Latin in the rings is the navigation system; the unknown script is the payload. A competitor could steal the book and still not steal the practice.

And because Anselm knows how easily a coherent explanation can become a cage, he leaves one correction in a different ink—a small admission that even his own system changed as he used it.

'You have invented him,' Mara says.

'Of course,' says Marlowe. 'That is what novelists do. The question is whether the invention illuminates the object or merely flatters it.'

Anselm Vey explains nothing. He cannot date the parchment, name the patron, or translate a single word. He is a narrative device: a way of feeling the pressure between luxury and use, secrecy and consultation, coherence and evidence.

He does not solve the manuscript. He reminds us why we wanted to solve it."

#### Conclusions of the whole endeavor

The first conclusion is negative and important: **the manuscript remains undeciphered**. I did not identify its author or commissioner. The panel could not name one, and the differential examiner only replaced "wealthy patron" with the still-unproven possibility of a discreet principal or self-commissioned specialist.

The second conclusion concerns the method. Personas were discipline, not magic: they forced one lens per pass and prevented every observation from being blended into the same mush. The cold-read rule encouraged description before explanation. The adversarial examiner was the most useful addition because she attacked the story's load-bearing assumptions and exposed contradictions between "unidentifiable plants" and "practical herbal".

But the experiment also demonstrated the danger. Removing prior knowledge can prevent regurgitation while also removing context that a real scholar would need. AI vision can turn a vague mark into a confidently reported Latin word. The differential examiner's strongest evidence was therefore also her weakest link. Her Latin readings had to be labeled **probable, not proven**.

The human role remained essential. I framed the questions, owned and perused the facsimile, listened to the podcasts, watched the videos, solved the file problem, imposed the constraints, and decided what was worth persisting. AI did not replace scholarship; it gave me a workbench on which to arrange my own looking.

As a DevOps engineer, I see a reproducible pipeline: **frame → constrain → map → examine → attack → flag uncertainty → persist**. As a philosopher, I see an older lesson: coherence is not correspondence. A story can survive because we stopped attacking it, not because it is true.

The most intimate insight was therefore not into the manuscript's secret. It was into my own tendency to fall in love with the first coherent explanation. The next step is not more personas; it is better evidence—high-resolution verification, comparison with established provenance and scholarship, and, where possible, material analysis in a laboratory.

Until then, the Voynich manuscript keeps its secret. That is not a failure of the journey. It is the reason the journey was fun.

#### Sources and further reading

- [Voynich manuscript — Wikipedia](https://en.wikipedia.org/wiki/Voynich_manuscript): dating, physical description, provenance, and the status of decipherment claims.
- [The Beinecke Cipher (Voynich) Manuscript — Yale University Library](https://beinecke.library.yale.edu/beinecke/collections/beinecke-cipher-voynich-manuscript): sections, provenance, access, high-resolution images, and facsimile editions.
- [Cipher manuscript catalog record — Yale University Library](https://collections.library.yale.edu/catalog/2002046): Beinecke MS 408 catalog description and digitization information.

_AI generated with Mistral.AI. All persona names, fictitious job titles, and dialogue are narrative devices based on the experiment notes; no real experts participated._
