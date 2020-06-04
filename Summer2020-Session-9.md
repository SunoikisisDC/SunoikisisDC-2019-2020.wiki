### Sunoikisis Digital Classics, Summer 2020
## Session 9. Making CTS and its application with Greek, Portuguese, and English alignments on Ducat (Daughter of Ugarit Citation Alignment Tool)

Thursday June 4, 17:00-18:15 CEST

Convenors: Christopher W. Blackwell (Furman University) and Anise d'Orange Ferreira (UNESP, Araraquara)

YouTube link:

Slides: tba.

### Session outline

- Overview (Anise)
- [Introduction to CTS with examples from the Furman/UNESP project](https://furman-editions-in-progress.github.io/UNESP_FU/)
- [The CITE App for browsing and searching texts with canonical citation.](https://furman-editions-in-progress.github.io/UNESP_FU/cite-1.16.0.html)
- [Translation Alignment Demo for Sunoikisis](https://furman-editions-in-progress.github.io/UNESP_FU/Alignment_Files/ducat_odyssey_demo.html?urn=urn:cts:greekLit:tlg0012.tlg002.cwb.token:&urn=urn:cts:greekLit:tlg0012.tlg002.murray.token:&urn=urn:cts:greekLit:tlg0012.tlg002.werner.token:&urn=)
- A brief introduction to the exercises (below).


   

This session will focus on the CITE architecture through specific applications designed for translation alignment and n-gram search, also considering other possibilities in digital editions and classroom activities.

1. Overview: The Project, Artemidorus, Aesop, Greek + Portuguese.
1. CTS concepts. CTS is for identification and retrieval of passages of text using canonical citation. Only. But you can get a lot done with that, or by wrapping other tools around that.
1. Exercise 1: Ducat alignment of the Iliad (Greek and Pope, by line).
1. Exercise 2: Ducat alignment of the Odyssey: Greek, English, Portuguese, translation alignment.
1. How to save, share, and return to your Ducat work.
1. Bigger picture. Integrated, open-ended views of HMT data. What CEX looks like. Future plans.


### Reference materials
*  An overview of the CTS URN notation- http://cite-architecture.org/ctsurn/overview/
*  [Cite-app with default UNESP-FU data.](https://furman-editions-in-progress.github.io/UNESP_FU/cite-1.16.0.html)
*  DUCAT https://github.com/Eumaeus/ducat
*  [A Video Tutorial on Ducat](https://www.dropbox.com/s/9o6dmcgu7qsr4tf/Ducat_Tutorial_1_hd.m4v?dl=0)
*  Cite-app, and translation alignments: Greek-Portuguese files - https://furman-editions-in-progress.github.io/UNESP_FU/
*  Liddell-Scott Lexicon in the CITE Architecture <!--https://eumaeus.github.io/2018/10/30/lsj.html-->
http://folio2.furman.edu/lsj/?urn=urn:cite2:hmt:lsj


### Seminar readings

* Blackwell, Christopher W.and Smith, Neel. 2019. The CITE Architecture: a Conceptual and Practical Overview.In Monica Berti (Ed.) _Digital Classical Philology. Ancient Greek and Latin in the Digital Revolution_. (pp.73-93) Berlin/Boston: De Gruyter. https://doi.org/10.1515/9783110599572

### Further reading 

* Tiepmar, J. and Heyer, G. 2019. The Canonical Text Services in Classics and Beyond. In Monica Berti (Ed.), _Digital Classical Philology: Ancient Greek and Latin in the Digital Revolution_ (pp. 95–114). Berlin, Boston: De Gruyter
* Smith, N. 2009. “Citation in Classical Studies”, Digital Humanities Quarterly Winter 2009 Volume 3 Number 1. http://digitalhumanities.org/dhq/vol/3/1/000028/000028.htm

### Links to some HMT Examples

These links aim to demonstrate that a single data-source (saved as a plain-text file in the CITE Architecture's CEX format) can serve many different kinds of services and applications.

- [HMT Data Release `hmt-2020i`](https://github.com/homermultitext/hmt-archive/tree/master/releases-cex)
- [The data-release in raw CEX\* form](https://raw.githubusercontent.com/homermultitext/hmt-archive/master/releases-cex/hmt-2020i.cex)
- [An integrated web-view of one manuscript folio and its contents](https://www.homermultitext.org/facsimiles/venetus-a-2020/pages/urn_cite2_hmt_msA-v1_126r.html)
- [A “region of interest” identifying *Iliad* 10.1 on an image](http://www.homermultitext.org/ict2/index.html?urn=urn:cite2:hmt:vaimg.2017a:VA126RN_0298@0.1451,0.1833,0.4474,0.0654)
- [*Iliad* 10.1 in an online app, with tools for exploring the larget dataset](http://www.homermultitext.org/hmt-digital/index.html?urn=urn:cts:greekLit:tlg0012.tlg001.msA:10.1)
- [A request to a *microservice* that returns *Iliad* 10.1, data locating it on a manuscript image, and any ancient commentaries that comment on it](http://beta.hpcc.uh.edu/scs/texts/urn:cts:greekLit:tlg0012.tlg001.msA:10.1?dse=true&commentary=true)
- [The opening of *Iliad* 10 with Greek aligned to English, and links to manuscript images](http://www.homermultitext.org/iliad10/pages/urn_cts_greekLit_tlg0012_tlg001_10_1_10_50.html)

### Links to Non-HMT CITE Architecture Things

- [Reader pages](https://furman-university-editions.github.io/Readers/)
- [*LSJ* Lexicon](http://folio2.furman.edu/lsj/)
- [*Lewis & Short* Dictionary](http://folio2.furman.edu/lewis-short/index.html)
- [*Oedipus Tyrannos*](http://folio2.furman.edu/ot/pages/index.html)

### Exercises

<!--

This looks great!

To make things easier, let's not bother with them downloading their own CEX files. I'll set up a Cite-app and two Ducats so they can just click a link and get down to it. -->

### Exercise 1. Browsing and Analysis with CTS
 
1. Open [CITE-app](https://furman-editions-in-progress.github.io/UNESP_FU/cite-1.16.0.html), preconfigured with two versions of the *Odyssey*.
1. Go to a passage by URN
1. Choose a range of passages by editing a URN
1. Get all versions of a text by editing a URN
1. N-gram searching in either or both languages
1. Explore the frequencies and patterns in your results
1. [You might find Google translate helpful, if your Portuguese is rusty.](https://translate.google.com/#view=home&op=translate&sl=pt&tl=en)

### Exercise 2. Alignment with CTS

1. Do a *passage* alignment of the beginning of the *Iliad*.
1. Do a *translation* alignment of the beginning of the *Odyssey*.
1. Describe the differences and problems you can find through translations.
