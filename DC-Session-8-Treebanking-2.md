### Sunoikisis Digital Classics, Spring 2020
## Session 8. Treebanking 2: querying treebanks

Recorded Monday, February 24, 16:00 UK = 17:00 CET (nominally Thursday March 5)

Convenors: Francesco Mambrini (UCSC Milan), Toon Van Hal (KU Leuven)

YouTube link: https://youtu.be/FiYnT-nnHd8

Slides: tba

### Session outline

This sessoion will give an introduction to the use of treebanked/morphosyntactically annotated texts, following on from the introduction to treebanking give two weeks ago. We will begin with an overview of query and other research applications for treebanked text. We will then give a demonstration of the use of treebanks to train machine-learning algorithms to automatically add morphosyntactic annotations to Greek and Latin text. We will then show a case study involving querying treebanked texts using the [Iliados](http://www.iliados.com/) tool. Finally, an exercise involving the correction of automated treebanks will be demonstrated.

### Seminar readings

* Mambrini, Francesco, and Marco Passarotti. "Subject-Verb Agreement with Coordinated Subjects in Ancient Greek", *Journal of Greek Linguistics* 16, 1: 87-116, doi: [https://doi.org/10.1163/15699846-01601003](https://doi.org/10.1163/15699846-01601003)

### Further reading

* Gorman, Robert J. (2019). “Author Identification of Short Texts Using Dependency Treebanks without Vocabulary.”  _Digital Scholarship in the Humanities_. Available: https://doi.org/10.1093/llc/fqz070
* Gorman, Vanessa B. & Robert J. Gorman (2016). “Approaching Questions of Text Reuse in Ancient Greek Using Computational Syntactic Stylometry.” _Open Linguistics_ 2, 500-510. Available: https://doi.org/10.1515/opli-2016-0026
* Haug, Dag. 2015. “Treebanks in historical linguistic research.” In Carlotta Viti (ed.), _Perspectives on Historical Syntax_, Benjamins, pp. 188-202. http://folk.uio.no/daghaug/historical-treebanks.pdf
* Alek Keersmaekers et al. (2019). “Creating, Enriching and Valorising Treebanks of Ancient Greek: the ongoing Pedalion-project.” Paris. Available at: https://syntaxfest.github.io/syntaxfest19/proceedings/papers/paper_68.pdf
* Mambrini, Francesco, 2019. “Nominal vs Copular Clauses in a Diachronic Corpus of Ancient Greek Historians.” _Journal of Greek Linguistics_ 19, 90-113. Available: https://doi.org/10.1163/15699846-01901003
* Mambrini, F. and Passarotti, M. (2016). "Subject-Verb Agreement with Coordinated Subjects in Ancient Greek. A Treebank-Based Study." _Journal of Greek Linguistics_ 16 (2016:1), 87–116. Available: http://booksandjournals.brillonline.com/content/journals/10.1163/15699846-01601003
* Passarotti, Marco (2019). "The Project of the Index Thomisticus Treebank." In Monica Berti (ed), _Digital Classical Philology: Ancient Greek and Latin in the Digital Revolution_. De Gruyter. Pp. 299–320. Available: https://doi.org/10.1515/9783110599572-017

### Exercise

1. We know that in Ancient Greek, neuter plural subjects trigger either plural or singular agreement with the verb. This is supposed to be a relic of an old Indo-European collective number. How frequently does this happen in Homer? And in Aeschylus? Which agreement pattern is more frequent? Try to use the [Iliados](http://www.iliados.com/) web app that was shown in class to answer these questions. Remember to:
   * formulate the problem as clearly as possible
   * define the features of the TB tokens that you want to consider (number, gender, syntactic relation...)
   * find out how to build a query that selects these features using the syntax of the query language implemented by Iliados