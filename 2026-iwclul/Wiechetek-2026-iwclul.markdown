

<!-- usepackage graphicx  -->

<!-- usepackage linguex  -->

# Creating a South Sámi Treebank and a rule-based dependency tool: 
 How can we identify copula drop, conjunction drop and subject infinitives?

**Authors:** Linda Wiechetek

UiT Norgga árktalaš universitehtta

Divvun

first.last@uit.no

and


Flammie A Pirinen

UiT Norgga árktalaš universitehtta

Divvun

first.last@uit.no


<!-- begin document -->




<!-- make title -->


**Abstract:**

This article contributes with a carefully constructed dependency treebank, an
improved dependency analyser for unlimited text and a converter to Universal
Dependencies for an extremely low resource Indigenous language — South
Sámi. We specifically chose a text with typical South Sámi syntax and
morphology including phenomena like copula and conjunction drop so that the
treebank can be used in teaching and for further syntactic research. Apart
from a tool for running text, we present the first UD treebank of South
Sámi.
<!-- end abstract -->

## Introduction

*Finite state morphologies* (FSM) and *Constraint Grammar* (CG)
based dependency analysis are popular toolkits with their own de facto standard
annotation scheme for many languages, especially within *Uralic* language
technology communities but also e.g. Turkic and many low resource, minority or
Indigenous languages, many of which are still missing in the *Universal
Dependencies* (UD) repository.  UD is an established standard for creating
comparable versions of syntactically annotated data for linguistic research and
computational language use, and contributing new languages and interesting
morphosyntactic structures is a valuable goal.  By converting existing resources
in FSM-CG based formats towards the UD format we are making it easier to
contribute human-verified UD treebanks.  The initial work is done in
*VISLCG3* (VISL is a name of the research group implementing the free /
open source CG compiler for the third version of CG) format which is familiar to
linguists in the field and thus the format for initial gold standard verified
and fixed by linguists.  In this article we explain by the example of South Sámi
how a conversion project can be done, go through a corpus which we work into
making into a gold corpus, and create documentation of annotation and conversion
decisions while working on it.  This creates an exemplary workflow that can be
readily adapted for future treebanking and conversions.

Our *novel contributions* are the following:


    *  we develop a generic conversion from VISLCG3  style dependency
analysis into the Universal Dependencies scheme
    *  we study VISLCG3 and UD representations of syntactic structures that
are not common in related languages or commonly researched world
languages
    *  we create a new professionally human verified gold standard dependency
treebank for an Indigenous minority language, which is the first of its
kind


The *motivation* of this work is to further increase collaboration
between the Uralic rule-based language technology community and the Universal
dependencies communities, to foster improvement in the prospective dependency
treebanking formats and empower new typological research by making systems more
comparable.

In this article, we present the workflow for starting a new UD treebank from a
legacy annotation framework background, as well as some of the interesting
findings from linguistical point of view.  We describe the status of the
treebank after initial work, but the focus of the article is in the linguistic
and software contributions.  The full documentation of all the structures in the
language is outside the scope of this article, however, the annotation guideline
released alongside the publication of the article, will eventually be a more
complete documentation.

The workflow we have used in preparing this treebank and propose as *best
current practice* is as follows:


    *  Generate partially disambiguated dependency analyses using a
rule-based analyser in a format that is closer to traditional
linguistics
    *  Go through the corpus sentence by sentence to verify and fix a gold
corpus, making new rules, annotation guidelines and conversion
strategies during the process
    *  Convert the semi-manually disambiguated gold corpus to UD standard,
semi-manually verifying each dependency tree against UD standard
validity


## Background

### Technical

The foundational technology for our morphosyntactic analysis of low resourced
and Indigenous languages is based on two key technologies:  Finite-State
Morphology [(cites: beesley2003finite)](#beesley2003finite) and Constraint
grammar [(cites: karlsson1990constraint)](#karlsson1990constraint).  We use the freely available open source
implementations of these grammatical frameworks provided by
HFST [(cites: linden2011hfst)](#linden2011hfst) and VISLCG3 [(cites: bick2015cg)](#bick2015cg).

Constraint Grammar is a rule-based formalism that can be used for various tasks.
It chooses from different possible analyses (disambiguation) and it can
distribute syntactic labels to word forms based on constraints in the same
sentence or even in other parts of the text. These constraints can be defined in
absolute distances from the targeted form, but one can also refer to something
anywhere in the sentence as long as no specific other form  shows up in between
(defined as BARRIERS). This makes the formalism extremely flexible. It can also
define particular relations between word forms, identifying something as the
parent and child (dependencies).
The basic rule structure for analysis is: 

`MAP @TAG TARGET WORDFORM IF CONTEXT`. 

For dependency analysis it is: 

`SETPARTENT WORDFORM TO (CONTEXT CHILD)`. 

We will give language-specific examples further on in the article.

We make use of a modular linguistic processing pipeline provided by the free and
open source GiellaLT
repository [(cites: pirinen2023giellalt)](#pirinen2023giellalt), (footnote: <https:/github.com/giellalt/lang-sma/>)
where language tools are composed of numerous smaller modules which handle
various aspects of text processing. They span from sentence boundary detection
and white-space processing to morphosyntactic analysis — the complete
processing system definition will be available in our github
repository (footnote: <https://github.com/divvun/giellaltconverttools>).

One of the contributions of this article is a conversion system from
VISLCG3-based dependency annotation to Universal
Dependencies [(cites: nivre-etal-2020-universal)](#nivre-etal-2020-universal).  Universal dependencies are aimed
to have comparable analysis format between all the languages and including South
Sámi into the standard is a motivation in and of itself.  Conversion system
allows us to stay close to the local standard while also contributing to the
universal standards.  The VISLCG3 annotated treebanks have to be converted and
realigned to match the universal dependencies standards and practices.  We use
the conversion approach to maintain full compatibility with original systems and
local practices to the best of our ability.  Before writing conversion scripts
we have worked on manually going through a corpus to verify correctness of the
analyses, fix issues in analysers, and write an annotation documentation to
describe the choices made.  The linguistic examples in this article follow from
the discussions during the documentation and annotation.

There are a few existing studies related to various topics in dependency syntax
and Sámi languages, e.g. for South Sámi by [(cites: wiechetek2025create)](#wiechetek2025create), and for
North Sámi [(cites: sheyanova2017annotation)](#sheyanova2017annotation).  There exists also a Skolt Sámi
treebank (footnote: <https://github.com/UniversalDependencies/UD_Skolt_Sami-Giellagas>)
and some comparative works of Uralic
dependencies [(cites: partanen2019survey,tyers2016intermediate)](#partanen2019survey,tyers2016intermediate).  These surveys
corroborate that while some features marked in existing UD treebanks are
similar, there are gaps in linguistic phenomena that this article fills,
detailed further in [(see: subsec:langauges)](#subsec:langauges) and [(see: sec:deps)](#sec:deps).

### Language<a id="subsec:langauges">(¶ subsec:langauges)</a>

South Sámi is the southernmost of the Sámi languages and within the Uralic
languages branch.  South Sámi is an official language in Norway and Sweden and
has approximately 300-600 speakers [(cites: ethnologue)](#ethnologue). South Sámi shares many
morphosyntactic features with other Sámi and Uralic languages.  However, there
are a number of features that distinguish it from other Sámi languages.  South
Sámi has an even stronger *Subject-Object-Verb* (SOV) word order than the
other Sámi languages.  South Sámi typically drops the copula in sentences
without pro-drop. [(cites: ylikoski2022south[p. 127])](#ylikoski2022south) It also has nominative plural
noun phrases in definite object position, which influences syntactic
disambiguation.  Negation is more complex than in North and Lule Sámi as South
Sámi has a specific paradigm for past tense copula negation verbs that agree
with the negation forms.

As many other minority languages that coexist with a stronger majority language,
South Sámi has few monolingual South Sámi settings where the language is used
and grammatical structures are internalized. In school schedules, South Sámi
language and grammar teaching competes with teaching in the majority language.

South Sámi is also facing many challenges in the ongoing process of creating its
language standard, both orthographically and grammatically. The traditional
grammars from Scandinavian linguists, [(cites: Bergsland1946roros)](#Bergsland1946roros),
[(cites: bergsland1982sydsamisk)](#bergsland1982sydsamisk), [(cites: Hasselbrink1981sudlappisches)](#Hasselbrink1981sudlappisches),
[(cites: Lagercrantz1926sprachlehre)](#Lagercrantz1926sprachlehre), and a
newer generation of South Sámi grammarians from [(cites: magga2012sorsamisk)](#magga2012sorsamisk) and
[(cites: Jacobsen2013don)](#Jacobsen2013don) do not cover all syntactic subject areas to the necessary
extent, so that there is a need for further linguistic research on South Sámi
syntax.

One of the South Sámi syntactic peculiarities that influence the construction of
treebanks is copula drop.  The copula *lea* is dropped in two different
constructions [(cites: ylikoski2022south)](#ylikoski2022south) – A) in periphrastic verbal
constructions with non-finite verb form (past participle, gerund) as the one in
example [(see: almetjh)](#almetjh) (the \textunderscore marks the position from where the
copula *leah* is dropped); B) in copula constructions with a subject and
subject  predicate. (footnote: All abbreviations used in the glosses are described
in the appendix.) copula is dropped in the main clause, this can mean that the only finite verb of
the sentence is not the head of the sentence as in example.

Sentence with copula drop:

**Linguistic example group:**

Almetjh gieh \textunderscore daesnie barkeminie, **leah**
tryjjes.<a id="almetjh">(¶ almetjh)</a>

people<span style='font-variant: small-caps'>.nom.pl</span> who<span style='font-variant: small-caps'>.nom.pl</span> \textunderscore here
working<span style='font-variant: small-caps'>.ger</span> be<span style='font-variant: small-caps'>.prs.3.pl</span> friendly<span style='font-variant: small-caps'>.nom.sg</span>

‘People who are working here are friendly.’





## Constructing a treebank and a dependency analyser<a id="sec:deps">(¶ sec:deps)</a>

Our goal is to make a South Sámi dependency treebank, and at the same time
create a reliable tool that is able to annotate unlimited amount of South Sámi
text.  We therefore decided to pre-annotate a small Sámi corpus of carefully
selected text by means of a dependency analyser that had been developed to
handle the Sámi languages in general (originally it started out as a dependency
parser for North Sámi), without specific focus on South Sámi structures.

The linguistic analysis is built on a *Finite State Transducers* (FST)
morphological analyser, which gives input to a language-specific syntactic
parser and disambiguator (VISLCG3) and finally to the dependency parser itself.


**Figure:**
<!-- centering -->
![pipelines.png](pipelines.png)
(Caption: Interaction between language-specific and multilingual modules in
the dependency analyser tool that generates our South Sámi treebank)
    <a id="fig:pipelines">(¶ fig:pipelines)</a>
<!-- end figure* -->

The pre-analysed South Sámi corpus includes morphological information, syntactic
labels and dependency structures and was carefully manually checked by two
linguists (one of them a South Sámi native speaker).  Many of the initial
dependency errors involved typical South Sámi structures like copula drop,
conjunction drop, infinitival subjects and subject predicates. In addition there
were errors in complex coordination or mainclause-subclause relations that
clearly showed how necessary disambiguation rules of South Sámi
conjunctions/subjunctions were not in place.  Necessary edits involved
morphological, syntactic and dependency tags, which served as a basis of
improving existing tools (morphological analyser, syntactic parser) of South
Sámi and add specific dependency rules for South Sámi constructions to the
dependency tool.

The dependency grammar (`dependency.cg3`) has 234 dependency
rules. (footnote: <https://github.com/giellalt/shared-smi/blob/main/src/cg3/dependency.cg3\#L247>)
During this project (June 2025-February 2026) we made a substantial contribution
to the South Sámi language model, we added and updated 31 dependency rules,  32
syntactic parsing rules, as well as 44 concerning disambiguation rules and a few
lexicon fixes.

In the following we will describe three syntactic issues that required further
insight and specific dependency rules for automatic analysis, these are copula
drop, coordination <span class='math'>+</span> conjunction drop, and the analysis of infinitives.


### Copula drop and auxiliary drop

As shown in Table [(see: copdropstats)](#copdropstats), our treebank displays four sentences with
*lea* ‘is’ drop, three of them are copula, ex. [(see: gueliehdrop)](#gueliehdrop),
[(see: juktiedaerpies)](#juktiedaerpies), [(see: gossedaerpies)](#gossedaerpies) and one is an auxiliary in a past
participle construction, cf. ex. [(see: auxdrop)](#auxdrop).

**Linguistic example group:**

Guelieh **lea** åejviejielege, tjoevtje \textunderscore dellie
joekoen.<a id="gueliehdrop">(¶ gueliehdrop)</a>

Fish<span style='font-variant: small-caps'>.nom.pl</span> is main.industry, whitefish \textunderscore then
especially

‘Fish **IS** the main industry, and then whitefish especially.’

**Linguistic example group:**

Juktie \textunderscore daerpies hov vuejedh, ihke vïnhtse, viermieh,
beapmoe jïh jïjjedimmiedaeverh tjoeverigan buektedh.<a id="juktiedaerpies">(¶ juktiedaerpies)</a>

Because \textunderscore necessary certainly drive<span style='font-variant: small-caps'>.inf</span>, because boat,
fishing.net<span style='font-variant: small-caps'>.nom.pl</span>, food and camping.gear<span style='font-variant: small-caps'>.nom.pl</span>
must<span style='font-variant: small-caps'>.past.3.pl</span> bring<span style='font-variant: small-caps'>.inf</span>
 fordi båt, garn, mat og overnattingsutstyr måtte de to bringe.
‘Because it **IS** certainly necessary to drive, because they needed to
bring the boat, the fishing nets, and the camping gear.’

**Linguistic example group:**

ij åadtjoeh miehtjesne mïnnedh dan tïjjen gosse \textunderscore
daerpies, saemiej vuekiej mietie.<a id="gossedaerpies">(¶ gossedaerpies)</a>

not allowed nature<span style='font-variant: small-caps'>.ine.sg</span> go<span style='font-variant: small-caps'>.inf</span> that time<span style='font-variant: small-caps'>.gen.sg</span>
when \textunderscore necessary, Sámi custom<span style='font-variant: small-caps'>.gen.pl</span> after

‘It is not allowed to go into the nature that time, when it **IS**
necessary, according to Sámi custom.’

**Linguistic example group:**

Utniejægan årrojesaemiej nuepieh miehtjiem nuhtjedh \textunderscore
barre gaertjebe jïh gaertjebe sjïdteme.<a id="auxdrop">(¶ auxdrop)</a>

think<span style='font-variant: small-caps'>.past.3.du</span> Sámi<span style='font-variant: small-caps'>.gen.pl</span> possibility<span style='font-variant: small-caps'>.nom.pl</span>
nature<span style='font-variant: small-caps'>.acc.sg</span> use<span style='font-variant: small-caps'>.inf</span> \textunderscore just
narrow<span style='font-variant: small-caps'>.comp</span> and narrow<span style='font-variant: small-caps'>.comp</span> become<span style='font-variant: small-caps'>.pprt</span>

‘They thought that the Sámis’ rights to use the nature **HAS** just become
narrower and narrower.’

We also analysed the cases where the copula/auxiliary was not dropped (26
altogether) and found negated, past tense and pro-dropped constructions. In
addition there were those with an emphatic particle combined with the copula,
such as *lea dle* and *hov lea*. In 11 of the cases, it would have
been natural to drop the copula/auxiliary, which again shows the relevance of an
adapted dependency  analysis for South Sámi.



**Table:**
<!-- small -->
<!-- centering -->


| ---- | ---- | ---- |
| **Status (Feature)**  |  **Copula**  |  **Auxiliary**|
| Dropped  |  3  |  1 |
| Not dropped (altogether)  |  11  |  15|
| <!-- hspace 1em -->**Of which:**  |   |  |
| <!-- hspace 1em -->past tense  |  1  |  1 |  <!-- hspace 1em -->negation  |  1  |  - |
| <!-- hspace 1em -->emph part (*dle, hov*)  |  2  |  1 |
| <!-- hspace 1em -->Inf subject  |  1  |  - |  <!-- hspace 1em -->coordinated subject  |  -  |  2 |
| <!-- hspace 1em -->Not dropped, but Could/should be dropped  |  6  |  5 | 

(Caption: Syntactic context and stats of copula and auxiliary drop<a id="copdropstats">(¶ copdropstats)</a>)
<!-- end table -->

Both, copula drop and auxiliary drop have an influence on the syntactic
structure because nodes that are high up in the dependency structure are not
present.

In example [(see: gueliehdrop)](#gueliehdrop), the second main clause consists of a subject, an
adverb and a subject predicate, but no copula. Due to the missing finite verb,
we match the subject to the the main verb of the previous main clause.  In this
case, since no other rule has found a parent for the subject, the following rule
in *VISLCG3 Dependency rules* takes care of it. It sets the subject to a
left-handed main verb in the case where it does not have a parent (p).  The
second rule then sets the subject predicate *joekoen* ‘especially’ to its
parent, the subject *tjoevtje* ‘whitefish’.







<!-- vspace 1em -->

<div style='font-size: small'>


```
[frame=single,label=**VISLCG3 Dependency rules**]

SETPARENT (@SUBJ&gt;) (NONE p (*)) TO
          (*-1 (&lt;mv&gt;));

SETPARENT @&lt;SPRED TO
          (*-1 @SUBJ&gt; BARRIER @V);

```


</div>


**Figure:**
<!-- centering -->
![copdrop](copdrop)
(Caption: VISLCG3 style dependency tree for *Guelieh lea
åejviejielege, tjoevtje dellie joekoen.* ‘The fish is the main industry, and
then whitefish especially.’
    <a id="fig:deptree">(¶ fig:deptree)</a>)
<!-- end figure* -->


Also syntactic labelling of subjects `@SUBJ` and subject predicates
`@SPRED&gt;` needs to be adapted to the absence of a copula. The rules below
are more specific to the closeness of the beginning of the sentence
`BOS`, an adjective in predicative form `A Sg Nom` and the absence
of a copula `NOT 0 COPULAS`.

<!-- vspace 1em -->

<div style='font-size: small'>

```
[frame=single,label=**VISLCG3 Subject predicate syntax rule**]

MAP (@SPRED&gt;) TARGET (A Sg Nom)
IF (*-1 BOS BARRIER NOT-ADV-PCLE)
(*1 SUBJ LINK NEGATE *1 A OR @&lt;SPRED
BARRIER NOT-NPMOD)(0 &lt;sma&gt;);

MAP @SUBJ TARGET Inf IF (*-1 (A Nom)
BARRIER NOT-ADV - Pcle LINK
NOT 0 Adv - DAERPIES)
(NOT 0 COPULAS) ;

```

</div>


**Linguistic example group:**

Satne \textunderscore væjkele daaroengïeleste
toelhkestidh.<a id="toelhkestidh">(¶ toelhkestidh)</a>

s/he \textunderscore good Norwegian<span style='font-variant: small-caps'>.ela.sg</span> translate<span style='font-variant: small-caps'>.inf</span>

‘S/he **IS** good at translating from Norwegian.’

<!-- vspace 1em -->

<div style='font-size: small'>

```
[frame=single,label=**VISLCG3 Syntax rules**]

MAP (@A&lt;) TARGET Inf
((*-1 A + Nom OR A + Ess BARRIER
NOT-ADV - ADVLCASE LINK *-1 BOS
BARRIER (*) - Adv - ADVLCASE) OR
(*-1 ("vihkeles") OR ("væjkeles")
OR ("aelhkies") OR ("buerie") BARRIER
NOT-ADV - ADVLCASE - Acc -
Pcle - ("badth") LINK *-1 BOS
BARRIER (*) - (Sg3 Nom))) ;

```

</div>

### Coordination and conjunction drop


Coordination is also a challenge, because coordinates are sometimes not the
closest candidates, but further away. In addition, it can be hard to distinguish
verbal from nominal coordination.

In ex. [(see: barkoem)](#barkoem) the analyser first assumes that *jïh* ‘and’
coordinates the immediate inessive noun *miehtjesne* ‘in nature’ with
*maahtoem* ‘knowledge’. However, the accusative - much more distant noun
*barkoem* ‘work’ is coordinated with *maahtoem* ‘knowledge’. Both
of them are followed by relative sentences, one of them – *mij lea
miehtjesne* – directly preceding the coordinator *jïh*.

**Linguistic example group:**

maanah aaj galkin lïeredh ovmessie barkoem mij lea miehtjesne,
**jïh** nimhtie aaj maahtoem mij daase govlesåvva.<a id="barkoem">(¶ barkoem)</a>

child<span style='font-variant: small-caps'>.nom.pl</span> also should learn different work<span style='font-variant: small-caps'>.acc.sg</span> which is
nature<span style='font-variant: small-caps'>.ine.sg</span>, and then also knowledge<span style='font-variant: small-caps'>.acc.sg</span> which
this<span style='font-variant: small-caps'>.ill.sg</span> belong<span style='font-variant: small-caps'>.3.sg</span>

‘Children should also learn different work which is (done) in nature, and then
also knowledge which belongs to it.’


The error was resolved by a new dependency rule that takes care of coordination
between noun phrases of the same case (here accusative, and in the rule
generalized by the variable `\<span class='math'>\</span>COORD`), linking them to each other,
instead of attaching them to an inessive case noun phrase in a relative clause.
It takes into account a preceding relative clause, indicated by the relative
pronoun `Rel`.

<!-- vspace 1em -->
<div style='font-size: small'>

```
[frame=single,label=**VISLCG3 Subject predicate syntax rule**]

SETPARENT:Coord <span class='math'></span>COORD TO (*-1 COMMA
OR @CNP BARRIER @V OR S-BOUNDARY
OR <span class='math'></span>COORD LINK *-1 @FS-N&lt; LINK *-1 Rel
LINK -1 <span class='math'></span>COORD + &lt;ctjHead&gt;);

```

</div>




When it comes to mapping dependencies in coordination, the decision is often
made already in the previous step of mapping syntactic label. The rule below
shows that conjunctions are split into nominal (`@CNP`) and verbal
coordinators `@CVP`) depending on the existence of finite verbs to the
right or the left of them. (`(-1 COMMA LINK *-1 VFIN)`)

<!-- vspace 1em -->

<div style='font-size: small'>

```
[frame=single,label=**VISLCG3 Syntax rules**]

MAP (@CVP) TARGET CC
(*1 ADVLCASE OR Po OR Adv BARRIER
NOT-ADV-PCLE - @&gt;P - Po LINK *1
("lea") + VFIN BARRIER S-BOUNDARY)
(-1 COMMA LINK *-1 VFIN);

```

</div>

For South Sámi identifying the correct label can be a challenge when the finite
verb is dropped. We also saw contexts where the sentence starts with a
conjunction, for example *jïh* or *juktie* as in example
[(see: juktiedaerpies)](#juktiedaerpies) where no other main clause is present in the sentence. A
number of adaptations and disambiguation of verbal and nominal coordination were
necessary to correct the dependency analysis.



### Conjunction drop

Conjunction drop is not only a thing of headlines, but a common feature in South
Sámi regular syntax. We found examples of it in nominal coordination and also in
coordination of semantically similar  verbs of South Sámi.  Example
[(see: coordinatordrop1)](#coordinatordrop1) shows that *jïh* ‘and’ is missing between two
nominal objects *åeksieh* and *doerkh*, and in example
[(see: coordinatordrop2)](#coordinatordrop2) between the two accusative nouns *jeanojde* and
*johkide*.


**Linguistic example group:**

Gosse lea moerh tjoehpestamme jïh håålesjamme, dellie galka
**åeksieh** **doerkh** tjåanghkan bïejedh. <a id="coordinatordrop1">(¶ coordinatordrop1)</a>

when has wood<span style='font-variant: small-caps'>.nom.pl</span> hog<span style='font-variant: small-caps'>.pprt</span> and
remove.branches<span style='font-variant: small-caps'>.pprt</span>, then should branch<span style='font-variant: small-caps'>.nom.pl</span>
twig<span style='font-variant: small-caps'>.nom.pl</span> together<span style='font-variant: small-caps'>.adv</span> put<span style='font-variant: small-caps'>.inf</span> 

‘When one has hogged the wood and removed the branches, then one should put the
branches **AND** twigs together’

**Linguistic example group:**

Aaj galka **jeanojde** **johkide** gïehtjedidh, luspine
joekoen<a id="coordinatordrop2">(¶ coordinatordrop2)</a>
 guktie tjaetsiem galkehte guktie guelie baahtsa voejedalledh.
Also should<span style='font-variant: small-caps'>.3.sg.prs</span> river<span style='font-variant: small-caps'>.acc.pl</span> stream<span style='font-variant: small-caps'>.acc.pl</span>
study<span style='font-variant: small-caps'>.inf</span>, estuary<span style='font-variant: small-caps'>.pl.ine</span> especially
 gjøre.mer.glissent (tynne ut skogen) og stein<span style='font-variant: small-caps'>.nom.pl</span> kaste.unna, slik
at vann få.til.renne slik at fisken slipper.til å svømme.

‘One should also study rivers **AND** streams, especially in estuaries’



### Infinitives

We had to fix a number of infinitive-readings for South Sámi especially where
they are not used as part of the verbal predicate. They behave slightly
differently than in North Sámi (the main inspiration for the dependency rules in
this module), which is why we needed specific rules for infinitives that can are
subjects as in ex. [(see: viermiehvaaksjodh)](#viermiehvaaksjodh) or subject predicates.  The VISLCG3
rule below adds the subject label to an infinitive in copula constructions.


**Linguistic example group:**

viermieh **vaaksjodh** lea biehkie sov
jieliemisnie<a id="viermiehvaaksjodh">(¶ viermiehvaaksjodh)</a>

fishing.net<span style='font-variant: small-caps'>.nom.pl</span> check<span style='font-variant: small-caps'>.inf</span> be<span style='font-variant: small-caps'>.sg3.prs</span> part
<span style='font-variant: small-caps'>pron.3.sg.gen</span> life<span style='font-variant: small-caps'>.ine.sg</span>

‘**Checking** fishing nets is a part of her life’

<!-- vspace 1em -->

<div style='font-size: small'>

```
[frame=single,label=**VISLCG3 Infinitive rule**]

MAP (@SUBJ&gt;) TARGET Inf
(1 COPULAS + VFIN)(*2 A OR (
N Sg Nom) BARRIER NOT-ADV);

```

</div>


In addition, if the subject of the sentence is an infinitive, the copula can or
cannot be dropped if the infinitive subject precedes the subject predicate as in
example [(see: infspred2)](#infspred2). However, it is typically dropped if the subject
predicate is followed by the subject as in example [(see: infspred)](#infspred).

**Linguistic examples:**


a.  *hijven lea tjoejkedh <a id="infspred">(¶ infspred)</a>

good is ski<span style='font-variant: small-caps'>.inf</span>

‘it is good to ski’
\bg. tjoejkedh lea hijven <a id="infspred2">(¶ infspred2)</a>

ski<span style='font-variant: small-caps'>.inf</span> is good





## Converting VISLCG3 dependencies to UD

The conversion is an important process for easy maintenance of annotated corpora
with very limited resources.  The human annotation should not require the double
amount of work or tedious manual work for the linguistic experts for it to stay
up-to-date and useful for all end-users.  Our aim is therefore to have
conversion that is trustworthy enough that we can eventually use it to keep UD
versions of the treebanks up to date when we update corpora, with minimal effort
from a linguist who either knows language well.  The main goal is a
human-verified gold corpus which is valid according to both standards (VISLCG3
and UD).  For UD standards we use the test
script  (footnote: <https://github.com/universaldependencies/tools>) to
validate the resulting corpus and as a help tool for human verifications, this
will also point out the parts that are difficult for conversion script to get
right to the human reviewers.

### Conversion implementation

The conversion process is implemented as a python script that parses VISLCG3
formatted text into a data structure, converts the morphosyntactic analyses from
one standard into other, and serialises that in CONLL-U format.  A large part of
conversions is based on a simple lookup table, many analyses can be simply
rewritten without context from one format into other, e.g. `"..." N Pl
Acc @OBJ&gt; \#1-&gt;2` in VISLCG3 format corresponds almost always `1 ... NOUN
+N+Pl+Acc Number=Plur|Case=Acc 2 obj` in CONLL-U.  Where there are differences
in morphological features, they can mostly be resolved with relatively
straightforward program logic looking into local context or lexical rules, e.g.
annotating copula and negation verbs as auxiliaries.  The differing dependencies
are converted by looking into context as well, e.g. selecting subjunctive
conjunction next to sentence boundary.  The full source code with the program
logic and lookup tables will be released in our github upon acceptance.

For the syntactic structures that are new to this treebank, we have looked into
existing languages for similar or relevant examples, or otherwise referred to UD
documentation; for example for drop situations we contrast our pre-existing
solution to the promotion rules for ellipses.  These are also detailed in our
technical documentations about annotation guidelines that will be released
alongside the analyser repository alongside the publication of the first
treebank version.

### Philosophical differences between UD and CG

One of the easily visible differences between the VISLCG3 analyses and UD
dependencies is that VISLCG3 is built modularly from bottom up, and using
reductionist logic, which leads into dependency labels containing for example
directional tags, that are built before the dependency disambiguation, whereas
in UD the information is only contained in the dependency relation.
Furthermore, when drawing dependency trees, in the VISLCG3 dependency trees, the
arrows point the opposite direction than UD trees.  For conversion this is all
relatively trivial to program, but can be confusing when reading documentations
and descriptions.


In coordination, the VISLCG3 annotation of coordinates all have the dependency
analysis of the coordination structure, e.g. if it is a coordination of two
subjects, both have `@SUBJ` dependency, in UD annotation the non-head
coordinates attach to the head with `conj` dependency, especially for
simple translation of core arguments this causes invalid trees which can be
easily fixed but will usually require human verification in the fixation phase.
A comparison of the two dependency trees is shown in  Figure [(see: fig:conjcoo)](#fig:conjcoo).


**Figure:**
<!-- centering -->
![conj](conj)
![conj-ud](conj-ud)
(Caption: Annotation of conjunction of two subjects in  *Æjsa jïh
Inger Anne buerkiestægan* ‘Æjsa and Inger Anne explain’ in VISLCG3 and UD
standards
    <a id="fig:conjcoo">(¶ fig:conjcoo)</a>)
<!-- end figure* -->

In VISLCG3 annotations, the  auxiliary is  the head because of subject agreement
which is essential.  Also in the subject predicate constructions the copula verb
is the root of the sentence, in UD this is converted into subject predicate
rooted dependency tree following the UD standard practices.  When we move into
auxiliary or copula dropping that is a common feature of South Sámi, we get into
the situation where we must promote the nearest parent, here we actually move
towards an annotation structure which is similar for both standard.  See for
example the linguistic example [(see: gossedaerpies)](#gossedaerpies), which comes with a dropped
copula in a side clause *gosse daerpies*, so we analyse it like so.



## Resources and Evaluation

The corpus text we chose is taken from the free collection of texts [(cites: sikor)](#sikor)
so that we can display it along with its dependency analysis. We did a careful
choice of text, keeping in mind typical South Sámi syntax. This meant that we
decided against administrative and newspaper texts as those often include
untypical constructions, translations etc. Those texts are also to a higher
degree influenced by the neighbouring majority languages Norwegian and Swedish.
Since syntax is the main topic of the article, a careful text selection was
crucial.

The original text in question contains 4,813 words and 569 sentences c.f.
Table [(see: corpora)](#corpora).  It includes error mark-up for both spelling and
grammatical errors (Table [(see: errors)](#errors)). The corrected version of the text is
used as the basis for automatic dependency analysis. This was important as for
example unrecognized case errors can falsify the syntactic structure of a
sentence.





**Table:**[h]
<!-- centering -->


| ---- | ---- | ---- |
| Version  |  **Sentences**  |  **Tokens** |
| Original  |  46  |   686 |
| Corrected  |  45  |  665 |

(Caption: <a id="corpora">(¶ corpora)</a>Corpus size in sentences and tokens based on the analysers view of sentence splitting and tokenisation respectively; includes punctuation analysis and advanced multi-word tokens.)
<!-- end table -->


**Table:**[h]
<!-- centering -->


| ---- | ---- |
| Type  |  **Corrections** |
| Grammar  |  20 |
| Spelling  |  90 |

(Caption: <a id="errors">(¶ errors)</a>Spelling and grammar errors fixed in original source text.)
<!-- end table -->

We evaluated our automated analysis pipeline based on *recall* of the
dependency annotations, instead of <span class='math'>F</span>-scores or precision, to capture the
portion of correct suggestions within the suggested morphosyntactic analyses.
The reason we are using recall here is that the result of the automated
annotation system is used as input for human verification towards the gold
standard, the recall is most relevant measure predicting the effort and
enjoyment of the human annotation process.  In Table [(see: recall)](#recall) you see the
statistics for the current gold corpus.  The rate of 20 dependencies requiring
human intervention in document of 715 annotations is moderate amount of work
based our experiences building this corpus.  The actual workload of course
varies a lot depending on circumstances; when dealing with unseen linguistic
structures, research and discussion can take up days whereas fixing attachment
issues with punctuation takes seconds.


**Table:**[]
<!-- centering -->


| ---- | ---- | ---- |
| <!-- bf -->Measurement  |  <!-- bf -->Recall %  |  <!-- bf -->Wrong |
| <!-- bf -->Dependency tags   |  98 %  |  12 |
| <!-- bf -->Dependency arrows   |  97 %  |  19 |

(Caption: Quality of the automatic analyses compared to gold standard.<a id="recall">(¶ recall)</a>)
<!-- end table -->

We have performed a test on applying the analyser to a text in another genre and
initial results of manually correcting the annotation is that there is still
room for improvement and corrections are needed before converted text can be
readily used.

## Conclusion

Our language technology contributions are threefold; 1) We have made a manually
checked treebank for South Sámi based on idiomatic South Sámi text. 2) We have
further developed an automatic dependency analyser for unlimited amounts of text
that is able to analyse syntactic structures specific in South Sámi.  3) We have
made a VISLCG3-to-UD dependency converter that can transfer automatised analyses
into UD format.  A small treebank (686 words and 46 sentences) was analysed by a
dependency tool that started out as a North Sámi analyser, and was later
generalised into all Sámi languages, and then human-checked by two linguists
(one of them a South Sámi native speaker).  The dependency tool has been
enhanced for South Sámi in three ways, 1) improving disambiguation specifically
for South Sámi 2) improving syntactic function labelling for South Sámi
structures 3) enhancing dependency relations for South Sámi structures.  It now
manages to analyse 98% of the dependencies for our South Sámi correctly and as
a next step we plan to test it on running text.  The VISLCG3-UD conversion tool
is based on a detailed analysis of differences in the theoretical approach
between the two formalisms, a list of these are given in the article and
additionally in an external documentation.  The conversion result is used in
creating a UD version of the gold standard by semi-manually verifying the
dependency trees and the initial conversion is right in most of the cases, which
makes UD proofreading relatively fast and enjoyable job.

Our linguistic contribution is the following: We have identified contexts for
copula drop and counter examples in our corpus which can serve as the basis for
further research on South Sámi syntax, in subject areas that are
under-represented in scientific research.  We furthermore gathered some new
insights into the syntactic structure and phenomena which are not present in
other Sámi languages.

We used a conversion script that creates UD compatible dependency trees for use
in UD standard.  The workflow we used can be followed by other languages with
similar resources.  In the future we would like to use the same workflow and
conversion for larger corpora and other languages using the same analysis
framework.























## Limitations

The article studies a generic conversion tool based on one example language,
while the de facto standard should suggest that the conversion is generally
usable, further experimentation is required to ensure that it works for other
languages in the system.  Overall the development of a conversion algorithm is
an iterative process with precision recall trade-offs.

## Ethical considerations

The annotation, linguistic work and programming was done by the authors and a
colleague, all of which are fully paid, no crowd-work is used in this project.
Native and non-native language competence of the languages targeted in this
article comes from the authors and  colleagues within the same research group.
We have only used hand-crafted rule-based NLP that runs on average end-user PC
in very short time-frame and uses rather negligible amount of energy and no
potable water is wasted.

## Acknowledgements

We thank Maja Lisa Kappfjell for South Sámi expertise.


# References

* <a id="beesley2003finite">**beesley2003finite**</a>:
    * author: Kenneth R Beesley and Lauri Karttunen
    * flammie: fsa
    * isbn: 978-1575864341
    * pages: 503
    * publisher: CSLI publications
    * title: Finite State Morphology
    * year: 2003
* <a id="karlsson1990constraint">**karlsson1990constraint**</a>:
    * address: Helsinki
    * author: Fred Karlsson
    * booktitle: Proceedings of the 13th International Conference of
    * editor: H. Karlgren
    * pages: 168–173
    * title: Constraint Grammar as a Framework for Parsing Unrestricted T...
    * volume: 3
    * year: 1990
* <a id="linden2011hfst">**linden2011hfst**</a>:
    * author: Lindén, Krister and Axelson, Erik and Hardwick, Sam and Piri...
    * journal: Systems and Frameworks for Computational Morphology
    * pages: 67–85
    * publisher: Springer
    * title: Hfst—framework for compiling and applying morphologies
    * year: 2011
* <a id="bick2015cg">**bick2015cg**</a>:
    * author: Eckhard Bick and Tino Didriksen
    * booktitle: Proceedings of the 20th Nordic Conference of Computational
    * issn: 1650-3740
    * pages: 31-39
    * publisher: Linköping University Electronic Press, Linköpings
    * title: CG-3 – Beyond Classical Constraint Grammar
    * year: 2015
* <a id="pirinen2023giellalt">**pirinen2023giellalt**</a>:
    * title: GiellaLT—a stable infrastructure for Nordic minority languag...
    * author: Pirinen, Flammie and Moshagen, Sjur and Hiovain-Asikainen, K...
    * booktitle: Proceedings of the 24th Nordic Conference on Computational L...
    * pages: 643–649
    * year: 2023
* <a id="nivre-etal-2020-universal">**nivre-etal-2020-universal**</a>:
    * title: Universal Dependencies v2: An Evergrowing Multilingual Treeb...
    * author: Nivre, Joakim  and
    * editor: Calzolari, Nicoletta  and
    * booktitle: Proceedings of the Twelfth Language Resources and Evaluation...
    * month: may,
    * year: 2020
    * address: Marseille, France
    * publisher: European Language Resources Association
    * url: https://aclanthology.org/2020.lrec-1.497/
    * pages: 4034–4043
    * language: eng
    * ISBN: 979-10-95546-34-4
* <a id="wiechetek2025create">**wiechetek2025create**</a>:
    * title: How to Create Treebanks without Human Annotators–An Indigen...
    * author: Wiechetek, Linda and Pirinen, Flammie A and Kappfjell, Maja ...
    * booktitle: Proceedings of the 23rd International Workshop on Treebanks ...
    * pages: 119–128
    * year: 2025
* <a id="sheyanova2017annotation">**sheyanova2017annotation**</a>:
    * author: Mariya Sheyanova and Francis M. Tyers
    * booktitle: Proceedings of the 3rd International Workshop for
    * pages: 66–75
    * title: Annotation schemes in North Sámi dependency parsing
    * year: 2017
* <a id="partanen2019survey">**partanen2019survey**</a>:
    * title: Survey of Uralic Universal Dependencies development
    * author: Partanen, Niko and Rueter, Jack
    * booktitle: Proceedings of the Third Workshop on Universal Dependencies ...
    * pages: 78–86
    * year: 2019
* <a id="tyers2016intermediate">**tyers2016intermediate**</a>:
    * title: Intermediate representation in rule-based machine translatio...
    * author: Tyers, Francis M and Pirinen, Tommi A
    * year: 2016,
    * booktitle: Proceedings of the Second Workshop on Computational Linguist...
* <a id="ethnologue">**ethnologue**</a>:
    * address: Dallas, Texas
    * edition: twenty-fifth
    * editor: Eberhard, {David M.} and Simons, {Gary F.} and {Charles D.
    * publisher: SIL International
    * title: Ethnologue: Languages of the World
    * url: http://www.ethnologue.com (Accessed 2022-05-25)
    * year: 2018
* <a id="ylikoski2022south">**ylikoski2022south**</a>:
    * title: South Sámi
    * author: Ylikoski, Jussi
    * editor: Marianne Bakró-Nagy and Johanna Laakso and Elena Skribnik
    * journal: The Oxford Guide to the Uralic Languages
    * pages: 113–129
    * year: 2022
* <a id="Bergsland1946roros">**Bergsland1946roros**</a>:
    * author: Bergsland, Knut
    * title: Røros-lappisk grammatikk: et forsøk på strukturell språkbesk...
    * address: Oslo
    * publisher: H. Aschehoug et Co. (W. Nygaard); Cambridge, Mass.: Harvard ...
    * year: 1946
* <a id="bergsland1982sydsamisk">**bergsland1982sydsamisk**</a>:
    * address: Oslo
    * author: Bergsland, Knut
    * publisher: Universitetsforlaget
    * title: Sydsamisk grammatikk
    * year: 1982
* <a id="Hasselbrink1981sudlappisches">**Hasselbrink1981sudlappisches**</a>:
    * author: Hasselbrink, Gustav
    * title: Südlappisches Wörterbuch: Band II, Fnuske-Nuöggietidh
    * publisher: Almquist 
textampersand Wiksell
    * address: Uppsala
    * year: 1981
* <a id="Lagercrantz1926sprachlehre">**Lagercrantz1926sprachlehre**</a>:
    * author: Lagercrantz, Eliel
    * title: Sprachlehre des Westlappischen nach der Mundart von Arjeplog...
    * address: Helsinki
    * year: 1926
* <a id="magga2012sorsamisk">**magga2012sorsamisk**</a>:
    * address: Karasjok
    * author: Magga, Ole Henrik and Magga, Lajla Mattsson
    * publisher: Davvi Girji
    * title: Sørsamisk grammatikk
    * year: 2012
* <a id="Jacobsen2013don">**Jacobsen2013don**</a>:
    * author: Anna Jacobsen
    * title: Don jih dan bïjre
    * address: Majavatn
    * publisher: Daasta berteme
    * year: 2013
* <a id="sikor">**sikor**</a>:
    * author: SIKOR
    * howpublished: online
    * note: Accessed: 
today?
    * title: SIKOR UiT Norgga árktalaš universitehta ja Norgga Sámedikki ...
    * url: ...
    * year: 2018


* * *

# Appendix


## Annotation standards

Here is the glossing tags we used for
Leipzig (footnote: <https://www.eva.mpg.de/lingua/pdf/Glossing-Rules.pdf>)
style glosses.



**Table:**[h!]
<!-- centering -->


| <!-- bf -->Leipzig gloss  |  <!-- bf -->Description |
| <span style='font-variant: small-caps'>nom</span>  |  nominative case |
| <span style='font-variant: small-caps'>ine</span>  |  inessive case |
| <span style='font-variant: small-caps'>gen</span>  |  genitive case |
| <span style='font-variant: small-caps'>acc</span>  |  accusative case |
| <span style='font-variant: small-caps'>ela</span>  |  elative case |
| <span style='font-variant: small-caps'>ill</span>  |  illative case |
| <span style='font-variant: small-caps'>sg</span>  |  singular |
| <span style='font-variant: small-caps'>du</span>  |  dual |
| <span style='font-variant: small-caps'>pl</span>  |  plural |
| <span style='font-variant: small-caps'>prs</span>  |  present tense |
| <span style='font-variant: small-caps'>past</span>  |  past tense |
| <span style='font-variant: small-caps'>inf</span>  |  infinitive |
| <span style='font-variant: small-caps'>pprt</span>  |  past participle |
| <span style='font-variant: small-caps'>ger</span>  |  gerund |
| <span style='font-variant: small-caps'>pron</span>  |  pronoun |
| <span style='font-variant: small-caps'>adv</span>  |  adverb |
| <span style='font-variant: small-caps'>comp</span>  |  comparative |

    <a id="tab:glosses">(¶ tab:glosses)</a>
<!-- end table -->

<!-- end document -->


* * *

<span style='font-size: 8pt'>Converted with [Flammie’s latex2markdown](https://github.com/flammie/latex2markdown) v.0.1.0</span>

