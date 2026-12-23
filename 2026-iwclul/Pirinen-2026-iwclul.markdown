


# Rule-based methods for pre-processing text for Uralic text-to-speech

**Authors:** Flammie A Pirinen 

UiT Norgga árktalaš universitehtta 

Divvun 

Tromsø, Norway 

  `first.last@uit.no` 

  

<!-- begin document -->

<!-- make title -->


**Abstract:**
The main components of text-to-speech pipelines are composed of largely
data-driven tools.  However, there are some corner cases in running text,
which data-driven systems do not handle correctly, that can be fixed with
pre-processing.  This concerns for example abbreviations, acronyms, arabic
and roman numerals and other codes that need to be read out in a way that is
unexpected and may depend on context.  Especially with Uralic languages
these expressions can have unmarked inflections determined by e.g.
agreement only, or they can hide in dynamically created compounds in a way
that makes it hard for pure data-driven approach to tackle.  We describe
here a rule-based system that is used as a part of our end-user ready TTS
applications.
<!-- end abstract -->


## Introduction

Text-preprocessing can be a crucial part of consumer-ready end user
text-to-speech product.  Raw text can contain many types of expressions that are
pronounced in unexpected ways, such as arabic and roman numbers, abbreviations
and acronyms and all kinds of code expressions like URLs.  In many of the Uralic
languages reading of these expressions cn be highly dependent on the context.
What a pre-processing system does is it writes out these expressions in a format
that can be readily read out as normal text, for example turning “8” to
*eight* and “e.g”. into *for example* in an English text-to-speech
system (footnote: We use some invented English examples throughout the article to
illustrate the problem space but we have not implemented an English TTS, the
examples are merely meant to help the reader who may not have prior knowledge of
our target languages.).


There are several problems with expressions that require preprocessing.  On one
hand, a subset of them are dynamic and productive and boundless, such as
numerals, URLs and the like, so it is unlikely that all of them have been found
in training material.  On the other hand they are also varying on context, for
example numbers are read differently when they are a part of time expression,
like “28. 2. 1984”, ideally *twenty-eighth of February
nineteen-eighty-four*, than otherwise (e.g. *twenty-eighth second*).  On
top of that, in Uralic languages expressions need to be read differently based
on syntactic context, with no change in the notation, for example in Finnish:
“8 autoa” *kahdeksan autoa* (8 cars) vs. “8 autolle”
*kahdeksalle autolle* (for 8 cars), the case of the whole phrase is
applied on the numeral in agreement.

To summarise the problem we are solving in this article, we have included few
example inputs and expected outputs in the figure [(see: fig:io-examples)](#fig:io-examples).  The
examples are taken from the automated tests we used in the development and are
detailed later in the article.  An important aspect of the problem shown in
these examples is that the numbers here have a context-specific reading: the
dates have specific style and the numerals in phrases agree with the case and
number of the phrase without explicit case marking on the arabic digits.


**Figure:**

Hänen roindupäivy on **24.9.** <span class='math'>⇒</span>
hänen roindupäivy on **kahteskymmenes nelläs yheksätty** 

Häi rodiihes **30.3.1993.** <span class='math'>⇒</span>
häi rodiihes **kolmaskymmenes kolmattu tuhat yheksäsadua yheksäkymmen
kolme** 

Niilöin miäry kazvoi **2 073 741 000** yksilössäh. <span class='math'>⇒</span>
niilöin miäry kazvoi **kahtehmiljardah seiččemehkymmenehkolmehmiljonah
seiččemehsadahnellähkymmenehyhtehtuhandeh** yksilössäh 

Budžiettu kazvoi **156 900** eurol. <span class='math'>⇒</span>
nbudžiettu kazvoi **sualviijelkymmenelkuvveltuhandel yheksälsual**
eurol
(Caption: Example sentences in Livvi Karelian (olo) demonstrating the problem
we aim to solve in this article.<a id="fig:io-examples">(¶ fig:io-examples)</a>)
<!-- end figure -->

Our *novel contribution* in this article is a rule-based system for
pre-processing texts, and the system has been used in context of several Uralic
languages for purpose of text-to-speech.  There are initial implementations for
following languages: Livvi Karelian (olo) (footnote: we use the ISO 639 language
codes in the article to refer to languages and we use the name given in the ISO
standards for the name of the language), North Sámi (sme), South Sámi (sma) and
Lule Sámi (smj).  The systems are based on existing framework of rule-based
language technologies in GiellaLT infrastructure [(cites: moshagen2023giellalt)](#moshagen2023giellalt),
that have been extended for TTS pre-processing.  Our implementation detailed in
this article is the language-agnostic part and the integration to language
modules.  The underlying rules written in the language-specific parts under
these projects are not the focus of this article, but we use them provide
linguistic insights and examples.

Our *motivation* for this work was to finalise and improve existing
text-to-speech systems for Uralic languages.  We aim to create improved and more
predictable readings for certain ambiguous expressions using linguistic rules.
We also make the use of rule-based components in this context more systematic
and document the overarching principle.


## Background

There are several pre-existing resources in the fields of Uralic TTS on the one
hand and Uralic rule-based NLP on the other hand.  In this article we highlight
an intersection of these technologies from a point of view of the rule-based
text pre-processing for TTS systems in Uralic languages, that has not been
documented before to our knowledge.  For text-to-speech technologies within
minority and Indigenous Uralic langauges,
e.g. [(cites: hiovain2023developing,hiovain2025world)](#hiovain2023developing,hiovain2025world) have created text-to-speech
systems for several Sámi languages, that can use the pre-processing modules.  In
this article we do not study the quality of the sound synthesis, but only
concentrate on the text-to-text pre-processing part.

For the rule-based NLP we base our work on the GiellaLT infrastrucuture,
c.f. [(cites: moshagen2023giellalt)](#moshagen2023giellalt) for an overview of rule-based natural language
processing systems for Uralic languages in tradition of finite-state automata
and constraint grammars.  The rule-based systems in this infrastructure already
contained full-fledged morphological analysers for the languages, but also basic
transcription expressions used for example in the context of computer aided
language learning (CALL).  The main technological contribution in this article
is thus the description of how these are combined together and what adaptations
were necessary, as well as the technological implementation of the tools
performing the normalisation and pre-processing itself.  These are the parts
that have not been previously systematically studied and documented.

There is ample pre-existing research on the role of pre-processing in the TTS
systems, for an overview see e.g. [(cites: sproat1996multilingual)](#sproat1996multilingual).  In this
article we describe the combination of rule-based pre-processing built into
traditional finite state morphologies and how it applies for Uralic language
technologies.

## Methods

In this article we use the rule-based language processing of Uralic languages
from GiellaLT infrastructure.  The rule-based systems for language processing of
Uralic languages is based on two key technologies: *Finite State
Morphology* [(cites: beesley2003finite)](#beesley2003finite) with free/open source implenetation by
HFST [(cites: linden2013hfst)](#linden2013hfst) and *Constraint
Grammar* [(cites: karlsson1990constraint)](#karlsson1990constraint) with free/open source implementation by
VISL CG 3 [(cites: bick2015cg)](#bick2015cg).

The GiellaLT language infrastructure is composed of tool-based pipelines, so,
for TTS we have created a custom pipeline.  Pipeline is built of blocks that
roughly correspond to a single command-line too invocation per step, that
typically utilise one or more finite-state automata and/or one or more
constraint grammar rulesets.  Some parts of pipeline may also contain more
specialised processing or program logci beyond that encoded in a finite state
automaton or VISL CG 3 ruleset.  The pipelines can vary a bit from language to
language, but the overall shape of all pipelines consists of:


    *  tokenising, using finite-state automata and `hfst-tokenise`,
    *  white-space processing, using finite-state automata and
        `divvun-runtime`,
    *  multiword processing, using VISL CG 3 rules,
    *  morphological disambiguation, using VISL CG 3 rules,
    *  syntactic function analysis, using VISL CG 3 rules,
    *  dependency analysis and disambiguation, using VISL CG 3 rules,
    *  *TTS-specific disambiguation and rewriting*, using VISL CG 3
rules,
    *  **text normalisation**, using finite-state automata and a new
tool,
    *  *normalisation disambiguation and cleanup*, using VISL CG 3
rules, and
    *  **phonemisation and further normalisation**, using finite-state
automata and a new tool.


The *italicised* steps are TTS-specific and optional, and
**bold-face** steps are the main processing steps for TTS, the rest of the
steps are shared with general analysis pipelines (while we haven’t detailed
those steps here, writing TTS system will sometimes involve updating and
improving the general parts of the system as well; these have been thoroughly
documented in e.g. [(cites: moshagen2023giellalt,beesley2003finite)](#moshagen2023giellalt,beesley2003finite)).

The **text normalisation** phase is implemented as a new bespoke tool that
processes morpho-syntactically annotated texts looking for specific analyses and
uses finite-state transducers to map the analysed forms to their normalised,
read-out versions.  The typical analyses we have used to normalise in GiellaLT
tag
format (footnote: <https://giellalt.github.io/lang/common/MorphologicalTags.html>)
are: `+Sem/Date` and `+Sem/Year` for normalising arabic digits in
date expression, `+Sem/Time-clock` for arabic digits in clock time
expressions, and `+Arab` for all the rest arabic digit expressions;
`+Roman` for roman numerals, `+ACR` for acronyms and
`+ABBR` for abbreviations; `+Symbol` for specific symbols that
need reading out except for emojis which have their own analysis
`+Emoji`.  The FST’s that map analysed forms into normalised forms are
similar to morphological analyser generator automata in Finite State Morphology,
they are usually implemented in `lexc`, a description language for
morphological lexicons and morphotactics (a part of *Finite State
Morphology* described thoroughly in [(cites: beesley2003finite)](#beesley2003finite)).  For
abbreviations, acronyms, symbols and emojis the automaton is typically a simple
lookup list, e.g. “e.g”. maps to *for example* with a simple lexc
line \verb|e.g.:forlookup tables since there is an infinite amount of numerals.  When building a
TTS pre-processor on top of a pre-existing natural langauge analyser in FST
format, it is likely that the morphological analyser already carries an
implementation of the internal morphotactics of the numerals, this can be
readily re-used in transcription as well.  See an example of relevant lexc codes
in figure [(see: fig:transcriptor)](#fig:transcriptor)


**Figure:**
“abbreviations2text.lexc”:

```

LEXICON Root
A:ampera # ;
abstr.:abstrákta # ;
adv.:advokáhtta # ;

```

“date2text.lexc”:

```

LEXICON Root
@U.M.1@:ođđajagemánu@U.M.2@:guovvamánuLEXICON 31DAYS
31:golbmalogivuosttaš B      ;
30DAYS ;
LEXICON 30DAYS
329DAYS ;
LEXICON 29DAYS
1:vuosttaš              B ;
...
LEXICON B
...

```

(Caption: Lexc codes for transcribing North Sámi texts (simplified for
dates)<a id="fig:transcriptor">(¶ fig:transcriptor)</a>)
<!-- end figure -->

The normalisation process operates in multiple steps, firstly, the input is
morphosyntactic analysis from VISL CG 3 process, the surface form of the matched
analysis tags listed above is looked up from the transcribing transducer.
Transcribing transducers’ output can be a full expression, word-form or lemma.
If it is a lemma the normaliser will try transferring the morphological analysis
from the original CG output into new lemma and re-generate it.  If it doesn’t
look like a lemma or doesn’t match the part-of-speech of the source analysis the
transcription is taken as is, otherwise the regeneration process will result
into one or more inflected readouts.  This complicated processing is needed, to
ensure that underspecified numerals and abbreviations can be read out in the
morphosyntactic form, that has been determined by the morphosyntactic analysis,
for example agreement in some Uralic languages can determine the case of
numerals and abbreviations without it being explicitly marked.  It is also there
to carry over the explicitly marked inflection of acronyms if the lookup list
only generates a lemma.

The **phonemisation** part of the pipeline is also a new tool, that
performs further normalisation to the texts, including lowercasing and
normalising or phonemising foreign characters in the text.  This is made to have
the text match the data found in the TTS synthesis training data, otherwise
non-existent characters will either be silent or otherwise lead the synthesiser
language models astray.  The phonemisation can also normalise and read out the
parts of the text that did not get resolved in normalisation steps.  If an
acronym isn’t in the lookup list, for example if there is no standard way to
read out *SQL*, the normaliser can fall-back to read it as “ess cue
ell” (this is often preferred in end user products over trying to read out an
English phrase “structured query language” in the target language).  Same
mechanism can be used to read leftover numeric expressions digit by digit.  The
phonemisations are currently mostly implemented with a simple regular
expressions instead of a lexc grammars, an example snippet of this is in
Figure [(see: fig:phonem)](#fig:phonem).


**Figure:**
<!-- small -->

```

A -&gt; a a " ",
Á -&gt; á á " ",
E -&gt; e e " ",
B -&gt; b e e " ",
C -&gt; c e e " ",
Č -&gt; č e e " ",
  ...

```

(Caption: Regular expression (part of it) for phonemising acronyms in North
Sámi<a id="fig:phonem">(¶ fig:phonem)</a>)
<!-- end figure -->


The *TTS-specific disambiguation and rewriting* as well as
*normalisation disambiguation and cleanup* are implemented as VISL CG 3
rulesets.  Some examples of these rules can be found from
Figure [(see: fig:cg-rules)](#fig:cg-rules).  The TTS-specific disambiguation and rewriting is
used for selecting the readings that are easiest to process by further
normalisation steps, for example we select a dynamic compound reading for
ambiguous compounds, such as CD-player or music-CD, to have easier access to
acronym reading of CD. This uses the sub-reading mechanism of modern VISL CG 3
so the subtoken ‘CD’ gets processesd as if it was just the token ‘CD’ outside
the compound.  Other uses of this ruleset include making some readings more
systematic, e.g. ensuring arabic numbers get systematic and distinct analyses
from other numerals.  The normalisation disambiguation is used for further
disambiguating ambiguous normalisation, for example selecting the month-name
reading in specific contexts or selecting country-specific way of reading out
numerals (e.g. type fifteen-hundred in Norway but thousand-five-hundred in
Finland).


**Figure:**
<!-- small -->

```

# dynamic compound fixing
SUBSTITUTE SUB:1 (Cmp) (*)
TARGET (Cmp) ;
# number agreement coercion:
REMOVE (Num Arab Sg Nom)
    (0 (Num Arab))
        (NEGATE 0 Sem/Date) ;
SUBSTITUTE (Num Arab) (Num Arab Card Sg Ade)
TARGET (Num Arab)
IF (1 (Sg Ade))
        (NEGATE 0 NUM)
        (NEGATE 0 CASE)
        (NEGATE 0 Sem/Date OR Sem/Time-clock) ;

```

(Caption: Constraint grammar rules for TTS specific handling of syntactic
phenomena<a id="fig:cg-rules">(¶ fig:cg-rules)</a>.)
<!-- end figure -->

In the TTS projects we have done so far, we have implemented the
text-preprocessing component following a software engineering practice named
*test-driven development* (TDD).  This means that in early phases of the
project the infrastructure engineers work together with language engineers to
create a test suite of examples which the resulting TTS system must be able to
read in a specific manner.  The system is modelled from the realistic data,
e.g. if we work together with a news broadcaster to create TTS for reading out
news, the aim of the test set is to have example phrases and sentences that are
likely to appear in news materials, e.g. dates and figures that appear in
reporting like expressions of money, percentages and party name abbreviations.
An example of such test suite is in [(see: fig:io-examples)](#fig:io-examples).

## Conclusion

We have implemented a TTS preprocessing pipeline for rule-based pre-processing
of texts in a TTS system.  We showed that leveraging existing rule-based
morphological analysers, it is possible to output wanted textual expressions for
the given abbreviations, numeral expressions and other codified expressions,
using the linguistic analyses as a source of information for selecting the
correct readings.  The work has been implemented in several Uralic languages and
has been taken in use in publically available end-user systems.


## Limitations

In this article we studied a handful of Uralic languages and their
implementation of the text pre-processing.  Further studies and development is
needed to ensure that the methodology presented applies for languages beyond
Uralic languages.

This article concentrates on the technological implementation and the underlying
programming of the text pre-processing system.  In our future work we will study
further the language specific parts of developing the pre-processing system,
including work-flows and the human resources required to implement language
specific parts of the pre-processing, as this is commonly cited as a bottleneck
for rule-based approaches.

## Ethical Issues

The pre-processing systems have been implemented by fully paid colleagues and
crowd-sourcing or underpaid annotators have been employed.  The pre-processing
pipelines are developed and experimented with locally on an average end-user
computers, without excessive waste of energy and drinking water such as it is
used by large language models or artificial intelligence.

# References

* <a id="moshagen2023giellalt">**moshagen2023giellalt**</a>:
    * author: Sjur Nørstebø Moshagen and Flammie Pirinen and Lene
    * date-added: 2023-04-18 09:24:27 +0200
    * date-modified: 2023-04-18 09:27:51 +0200
    * keywords: rule-based language technology, giellalt, Infrastructure
    * pages: 70-94
    * series: NEALT Monograph Series
    * title: The GiellaLT infrastructure: A multilingual infrastructure
    * volume: 2
    * year: 2023
    * publisher: NEALT
* <a id="hiovain2023developing">**hiovain2023developing**</a>:
    * title: Developing TTS and ASR for Lule and North Sámi languages
    * author: Hiovain-Asikainen, Katri and De la Rosa, Javier
    * booktitle: Proceedings of the 2nd Annual Meeting of the ELRA/ISCA SIG o...
    * pages: 48–52
    * year: 2023
* <a id="hiovain2025world">**hiovain2025world**</a>:
    * title: The world’s first South Sámi TTS–a revitalisation effort of...
    * author: Hiovain-Asikainen, Katri and Kjærstad, Thomas B and Kappfjel...
    * booktitle: Proceedings of the 10th International Workshop on Computatio...
    * pages: 12–21
    * year: 2025
* <a id="sproat1996multilingual">**sproat1996multilingual**</a>:
    * title: Multilingual text analysis for text-to-speech synthesis
    * author: Sproat, Richard
    * journal: Natural Language Engineering
    * volume: 2
    * number: 4
    * pages: 369–380
    * year: 1996
    * publisher: Cambridge University Press
* <a id="beesley2003finite">**beesley2003finite**</a>:
    * author: Kenneth R Beesley and Lauri Karttunen
    * flammie: fsa
    * isbn: 978-1575864341
    * pages: 503
    * publisher: CSLI publications
    * title: Finite State Morphology
    * year: 2003
* <a id="linden2013hfst">**linden2013hfst**</a>:
    * author: Lindén, Krister and Axelson, Erik and Drobac, Senka and
    * booktitle: International workshop on systems and frameworks for
    * organization: Springer
    * pages: 53–71
    * title: Hfst—a system for creating nlp tools
    * year: 2013
* <a id="karlsson1990constraint">**karlsson1990constraint**</a>:
    * address: Helsinki
    * author: Fred Karlsson
    * booktitle: Proceedings of the 13th International Conference of
    * editor: H. Karlgren
    * pages: 168–173
    * title: Constraint Grammar as a Framework for Parsing Unrestricted T...
    * volume: 3
    * year: 1990
* <a id="bick2015cg">**bick2015cg**</a>:
    * author: Eckhard Bick and Tino Didriksen
    * booktitle: Proceedings of the 20th Nordic Conference of Computational
    * issn: 1650-3740
    * pages: 31-39
    * publisher: Linköping University Electronic Press, Linköpings
    * title: CG-3 – Beyond Classical Constraint Grammar
    * year: 2015


* * *

# Appendix



<!-- end document -->

* * *

<span style='font-size: 8pt'>Converted with [Flammie’s latex2markdown](https://github.com/flammie/latex2markdown) v.0.1.0</span>

