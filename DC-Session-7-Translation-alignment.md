### Sunoikisis Digital Classics, Spring 2020
## Session 7. Translation alignment

Thursday Feb 27, 16:00 UK = 17:00 CET

Convenors: Chiara Palladino (Furman University), Tariq Yousef (Leipzig)

YouTube link: https://youtu.be/bEkxR0QUU2E

Slides: https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/raw/master/2020-Digital-Classics-slides/Spring-2020-session-7-slides.pdf

### Session outline

1. Introduction: what is text alignment? (5 mins)
1. Ugarit: a tool for text alignment (10 mins)
1. Live demo of Ugarit (10 mins)
1. Case studies: translation alignment in the classroom (10 mins)
1. Applications: automatic translation alignment, graph databases, dynamic lexicon (15 mins)
1. Presentation of the exercise: low stakes and high stakes (15 mins)

### Seminar readings

* Gregory Crane (2019), "Beyond Translation: Language Hacking and Philology." _Harvard Data Science Review_ 1.2. Available: https://doi.org/10.1162/99608f92.282ad764
* Tamara Pataridze & Bastien Kindt (2018). "Text Alignment in Ancient Greek and Georgian: A Case-Study on the First Homily of Gregory of Nazianzus." _Journal of Data Mining and Digital Humanities_. Available: https://jdmdh.episciences.org/4182/pdf

### Further reading

* Bamman, D., Babeu, A. & Crane, G. (2010). "Transferring Structural Markup Across Translations Using Multilingual Alignment and Projection." Available: http://www.perseus.tufts.edu/publications/jcdl27-bamman.pdf
* Bizzoni, Y., Boschetti, F. et al. (2014). "The making of Ancient GreekWordNet." Available: http://www.lrec-conf.org/proceedings/lrec2014/pdf/1071_Paper.pdf 
* Lucia Cocci (2009), "CAT Tools for Beginners." _Translation Journal._ Available: http://translationjournal.net/journal/50caten.htm
* Crane et al. (2019). "Confronting Complexity of Babel in a Global and Digital Age". DH2019 Book of Abstracts, https://dev.clariah.nl/files/dh2019/boa/0611.html
* Graça, João, Joana Paulo Pardal, Luísa Coheur and Diamantino Caseiro (2008). “Building a Golden Collection of Parallel Multi-Language Word Alignment.” _LREC - International Conference on Language Resources and Evaluation_. Available: https://www.aclweb.org/anthology/L08-1185/.
* Philipp Koehn (2009). _Statistical Machine Translation_, Chapter 4: "Word-Based Models." Cambridge University Press
* Rada Mihalcea & Ted Pedersen (2003). "An Evaluation Exercise for Word Alignment." _Proceedings of the HLT-NAACL 2003 Workshop on Building and Using Parallel Texts,_ 1–10. Available: http://www.aclweb.org/anthology/W03-0301
* Despoina Panou (2013). Equivalence in Translation Theories: A Critical Evaluation, Theory and Practice. Language Studies, Vol. 3, No. 1, pp. 1-6, January 2013 (http://www.academypublication.com/issues/past/tpls/vol03/01/01.pdf)
* Raquel de Pedro (1999). "The Translatability of Texts: A Historical Overview." _Meta_ XLIV, 4, 1999 (http://www3.uji.es/~aferna/EA0921/4a-Translatability.pdf)
* Véronis, Jean, ed. 2000. Parallel Text Processing: Alignment and Use of Translation Corpora. Text, Speech and Language Technology. Springer Netherlands. https://www.springer.com/la/book/9780792365464.

### Exercise

#### Option 1 (low stakes)
* Go on Ugarit and create a bilingual alignment of a parallel corpus of your choice (or feel free to use our suggestion: Bible parallel corpus in different languages: https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/tree/master/2020-Digital-Classics-slides/Translation%20Alignment/data/txt). Choose two languages that you are familiar with and focus on the differences across translation: what words align perfectly? What words align imperfectly, or not at all? What words are missing across the two texts? What is the overall percentage of matches?
* After you have completed the bilingual alignment, choose a parallel text in a third language that you do not know and perform a trilingual alignment. See how much of the third language you can align, by using the two other languages as an aid for better understanding.

#### Option 2 (high stakes)
* Look at Tariq's [Jupyter notebook](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/blob/master/2020-Digital-Classics-slides/Translation%20Alignment/Translation%20Alignment.ipynb) on doing translation alignment with NLTK/Python. Edit the notebook to compare two texts of your choice, and examine the results. Report back to your class any interesting features.
* **Update**: Tariq has very kindly added a [new Jupyter notebook](https://github.com/TariqYousef/TranslationAlignment) that should allow you to (a) visualize the automated IBM alignments from the above exercise directly in the browser; and (b) use Ugarit visualization with already aligned sentences from the NLTK Comtrans corpus. Documentation will be added shortly. Please feel free to get in touch if you have any questions about this process.