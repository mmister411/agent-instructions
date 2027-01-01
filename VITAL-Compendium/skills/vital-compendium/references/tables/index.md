# VITAL Reference Tables

| Table | Contents and use |
| --- | --- |
| [POTHOLE Patching Table](POTHOLE-Patching-Table.csv) | Context-sensitive lexical inspections grouped by word family, term, and semiotic target, with possible patches. Consult it with [POTHOLE](../harness/pothole.md) to assess what an expression conveys in a specific passage. |
| [STORY](STORY.opml) | An outline of recurring habits, errors, and ordinary developments that can make the room around truth stuffy. Its five branches are Shuffle, Timeline, Organization, Ruffle, and Yokes. Consult the notes and linked examples when investigating such phenomena, particularly for UNSTUFF. STORY is a reference, not a governing instruction set. |
| [VITAL Research Communities — Source Registry (2026)](vital_research_communities_source_registry_2026.csv) | A directory of 170 public sources, including discussion communities, testimony archives, publications, documentary repositories, and biblical and theological text and reference libraries. Each entry gives its ID, platform, source or community name, URL, and what it can yield. Use it to find firsthand perspectives, arguments, questions, testimonies, historical or scholarly documents, Scripture texts, and exegetical resources. |
| [Heresies](Heresies.csv) | 105 entries with doctrinal descriptions, assigned levels, theological and logical classifications, and historical details where recorded. Consult [Levels of Heresy](LevelsOfHeresy.csv) for the scale and the [Heresy entry in the Substrate Corpus](../substrate/substrate-statement-corpus.md#heresy) for VITAL’s definition. |
| [Levels of Heresy](LevelsOfHeresy.csv) | Eight levels describing kinds of doctrinal damage or disruption. Each row gives the level, its description, and its short label. |
| [Bible Books Table (reduced)](BibleBooksTable_reduced.csv) | 66 books and 25 fields covering book names, authorship, audience, genre, themes, passages, cross-references, Christological content, chapter outlines, and Mister’s devotional introductions. |
| [Parables of Jesus](parablesjesus.csv) | 40 Synoptic parable entries and five separately labeled parabolic figures from John, with references by Gospel and a combined citation field. |
| [Gospel and Acts Locations](gospelactslocations.csv) | 73 places and regions with passage references, historical and cultural notes, and geometry where supplied. Read the identification notes when using coordinates. |
| [Verse Order and Paragraph Markers](rownum.csv) | 31,102 verse references in canonical order, with sequential row numbers and paragraph markers from Green’s Literal. Use for verse lookup, ordering, and edition-specific paragraph grouping. |
| [Philosophy of Logic](logical_stuff.csv) | 765 records across categorical syllogistic logic (265), logical fallacies (371), formal logic (59), and informal logic (70). Select the relevant `Root` and subordinate categories when applying SLATE. |
| [Gospel Harmony](GospelHarmony-1.csv) | 125 event and scene rows across seven Incarnation arcs, plus 10 era headings for the broader harmony. Use it to find the passages the table associates with a narrative event or scene. |

## Using the logic table

`Root` distinguishes `Categorical Syllogistic Logic` from the other classifications. Exclude that root when consulting ordinary formal logic, probability, statistics, sampling, or causal reasoning unless categorical inference is pertinent. Categorical syllogistic logic is itself a form of formal logic; its distinct root is a reference-selection convention. Its subordinate classifications retain the distinction between inference and fallacy records. The 256 categorical mood-and-figure forms are classified as 15 unconditionally valid in modern predicate logic, nine valid only with the stated existence premise, and 232 invalid even assuming all three terms are nonempty. Each invalid mood-and-figure row identifies a real applicable syllogistic rule violation; other rule violations may also apply. In the symbolic field, M is the middle term, P the major term, and S the minor term; ∴ separates the premises from the proposed conclusion. A and E use universal quantification with implication, whereas I and O use existential quantification with conjunction. The nine existentially dependent forms include an explicit existence premise. The Some Are/Some Are Not record concerns invalid inference between particular affirmative and particular negative propositions. Statement of Conversion concerns claims of changed belief and remains outside categorical logic. The formal logic root contains 59 records, including 57 expressions checked across their classical propositional truth assignments. Exclusive disjunction is stated explicitly where required. The probability, statistics, sampling and causal reasoning entries distinguish unsupported inferences from the mere existence of a statistical pattern or causal possibility.

In the original CSV, all 177 TRUE/FALSE values in `Minor_Specific_Def_Form` exactly matched the equality comparison of `Branch_Name` and `Major_Form_General_Cat`: 154 TRUE for identical labels and 23 FALSE for different labels. The redundant marks were replaced by definitions; they were not validity indicators. Eight duplicate records were consolidated; distinct source classifications and variants remain where they carry different information. The original source is available in the repository history.

The catalogue includes inference methods, fallacious forms, reasoning weaknesses, cognitive biases, evidentiary errors, and rhetorical tactics. Do not equate those kinds of phenomena, or declare a proposition false simply because one argument for it is defective. A label is a prompt to inspect the actual reasoning, not a verdict. Consider context, relevant evidence, the scope of the proposition, and the type of inference. Probability/statistics entries focus on inference errors rather than providing a complete statistical-methods curriculum.

Reference checks: [Stanford Encyclopedia of Philosophy: Fallacies](https://plato.stanford.edu/entries/fallacies/), [The Fallacy Files taxonomy](https://www.fallacyfiles.org/taxonnew.htm), [Logically Fallacious](https://www.logicallyfallacious.com/fallacies), and [A List of Fallacious Arguments by Don Lindsay (archived)](https://jamesrmeyer.com/topics/don-lindsay-fallacious-arguments). These help identify conventional forms and legacy terminology; the table uses independently composed explanations and does not adopt any source's entire taxonomy.

## Using the Research Communities registry

Use the question to choose sources by what they can yield. Search those sites, open relevant public threads, pages, documents, or recordings, and examine the material itself. Cite the specific results used in the answer. Apply the Harness and Substrative Commitments when assessing claims and evidence.

Keep the directory limited to sources that yield readable public material. Preserve the IDs of retained sources when updating the directory.

## Reading testimonies

Testimonies may be spontaneous (personally initiated), elicited (developed through questioning), curated (selected or edited for publication), reconstructed (represented through dramatization or historical narration), or investigated (examined against supplementary evidence). These properties can coexist. Distinguish what the witness reports, what an editor or narrator presents, what supplementary evidence establishes, and what interpretation follows. Protect sensitive personal details.


## Using the Gospel Harmony

Read Era, Arc, Event, and Scene in that order. A repeated event can contain several distinct scenes. In those rows, the individual Gospel columns can identify a scene while Gospel Verses gives the wider event references. In many event rows, Gospel Verses is the only reference field. It can also contain references outside the four Gospels, including Acts and 1 Corinthians. Keep each reference attached to the scope the row gives it.

Preserve overlapping passages and the order of the source. A shared row records how the harmony groups passages and leaves the exact relationship between accounts to examination. Read the individual and combined Old Testament fields as recorded associations. Check the passage before classifying an association as quotation, prophecy, or thematic overlap.

The event titled “The Ascension to Heaven on a Mountain in Galilee” gives “Mount of Olives, near Bethany” as its location. The title and location conflict. Check the cited passages when using that row to discuss the setting.

## Workbook provenance

Heresies, Levels of Heresy, and the Bible Books Table were extracted from `MyDoctrine2025 copy.xlsx` in Believer Tools/BibleData. In Heresies, `Other` preserves earlier wording for selected revised descriptions, and `Page-Source` records source details where supplied. Perseverance of the Saints and Once Saved Always Saved have separate entries and both carry Level 2. Preserve the assigned levels and recorded descriptions when consulting the tables. Flag discrepancies for review.

The parables, locations, verse order, and philosophy of logic tables come from the CSVs in Believer Tools/BibleData.

The Gospel Harmony comes from `GospelHarmony-1.csv` in Believer Tools/Misc. Five Luke references were moved from Matthew to Luke, retaining the existing Luke entry where the same reference appeared twice.
