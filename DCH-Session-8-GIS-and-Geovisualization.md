### Sunoikisis Digital Cultural Heritage, Fall 2019
## Session 8. GIS and Geovisualization

Thursday Nov 21, 16:00 UK = 17:00 CET

Convenors: Chiara Palladino (Furman University), Rebecca Seifried (University of Massachusetts Amherst)

YouTube link: https://youtu.be/tnToBmv4WIw

Slides: tba

### Session outline

This session will feature: 

**1. Introduction to GIS**
* History and development
* Methods, particularly with regard to Cultural Heritage
* Spatial data formats and encodings
 
**2. Applications of GIS in Cultural Heritage**
* Ancient and premodern contexts

**3. Case studies**
* Site discovery
* Tracking damage to cultural heritage sites
* Phenomenological approaches to studying cultural/archaeological landscapes

**4. Overview of the Exercise**


### Preparatory reading and reference

* "A Gentle Introduction to GIS", QGIS.org. Available: https://docs.qgis.org/3.4/en/docs/gentle_gis_introduction/index.html (In particular: "Introducing GIS", "Vector Data", "Raster Data", and "Coordinate Reference Systems")
* "Getting Started with QGIS", QGIS.org. Available: https://docs.qgis.org/3.4/en/docs/user_manual/introduction/getting_started.html

### Seminar readings

* Donati, J. C. 2015. “Cities and Satellites: Discovering Ancient Urban Landscapes Through Remote Sensing Applications.” In: _Best Practices of GeoInformatic Technologies for the Mapping of Archaeolandscapes_, edited by A. Sarris, 127–136. Oxford: Archaeopress. Available: https://www.archaeopress.com/ArchaeopressShop/Public/displayProductDetail.asp?id={423BA2A6-E642-4BC3-B57C-9E899EE1DAAD}
* Murrieta-Flores, P., C. Donaldson and I. Gregory. 2017. “GIS and Literary History: Advancing Digital Humanities research through the Spatial Analysis of historical travel writing and topographical literature.” _Digital Humanities Quarterly_ 11. Available: http://www.digitalhumanities.org/dhq/vol/11/1/000283/000283.html

### Further reading

* Bodenhamer, D.J., J. Corrigan, and T.M. Harris (eds.). 2010. _The Spatial Humanities: GIS and the Future of Humanities Scholarship_. Indiana University Press. [not open access]
* Donaldson, C., I.N. Gregory, and J.E. Taylor. 2017. "Locating the beautiful, picturesque, sublime and majestic: spatially analysing the application of aesthetic terminology in descriptions of the English Lake District." _Journal of Historical Geography_56:43-60. Available: https://www.sciencedirect.com/science/article/pii/S0305748817300178
* Knippers, R. 2009. "Introduction: Geometric Aspects of Mapping". Available: https://kartoweb.itc.nl/geometrics/Introduction/introduction.html
* Poluschny, A.G. 2010. "Over the Hills and Far Away? Cost Surface Based Models of Prehistoric Settlement Hinterlands." In: Frischer, B., J. Webb Crawford and D. Koller (eds.) _Making History Interactive. Computer Applications and Quantitative Methods in Archaeology (CAA). Proceedings of the 37th International Conference, Williamsburg, Virginia, United States of America, March 22-26 2009_. Archaeopress, Oxford, pp. 313-319. Available: http://proceedings.caaconference.org/files/2009/38_Posluschny_CAA2009.pdf
* Rayne, L., J. Bradbury, D. Mattingly, G. Philip, R. Bewley, and A. Wilson. 2017. "From Above and on the Ground: Geospatial Methods for Recording Endangered Archaeology in the Middle East and North Africa." _Geosciences_ 7(4):100. Available: https://doi.org/10.3390/geosciences7040100
* Seifried, R.M. and C.A.M. Gardner. 2019. "Reconstructing historical journeys with least-cost analysis: Colonel William Leake in the Mani Peninsula, Greece." _Journal of Archaeological Science: Reports_ 24:391-411. Available: https://www.sciencedirect.com/science/article/pii/S2352409X18305893 [not open access]
* Weiss, C. 2010. "Determining Function of Pompeian Sidewalk Features through GIS Analysis." In: Frischer, B., J. Webb Crawford and D. Koller (eds.) _Making History Interactive. Computer Applications and Quantitative Methods in Archaeology (CAA). Proceedings of the 37th International Conference, Williamsburg, Virginia, United States of America, March 22-26 2009_. Archaeopress, Oxford, pp. 363-372. Available: http://proceedings.caaconference.org/files/2009/43_Weiss_CAA2009.pdf

### Essay title

* tba

### Exercise

"Using QGIS to Model and Visualize Movement Between Cultural Heritage Sites"

In this exercise, you will use QGIS to model potential overland routes between sites in a gazetteer. First read these brief instructions to get ready for the exercise, then follow the specific steps outlined in the video. Specifically, we will be using the GRASS 7 r.walk and r.drain functions in QGIS 3.4 to calculate the least-cost paths between select points, (Franceschetti et al. 2018; Miller et al. 2018), then we will experiment with different visualization options.

**Software**

Download and install QGIS version 3.4 (long-term release) from https://qgis.org/en/site/forusers/download.html. Next, install the QuickMapServices plugin (see video tutorial for instructions on installing the plugin).

**Data**

You will need three datasets for this exercise: (1) a point shapefile containing at least three places you will calculate the routes between, (2) an elevation raster that covers the same extent as your shapefile, and (3) a hillshade computed from the elevation raster.
* Option 1: Download the example dataset here: https://umass.box.com/s/75ka0q8b0z5cdr82c92yxd4ijw2vvxha. The example dataset is a list of places that Colonel William Leake visited in the southern Peloponnese in 1805, which is used in the paper by Seifried and Gardner 2019. If you need an application to unzip a compressed file, you can download the free 7-zip tool (https://www.7-zip.org).
* Option 2: For students who have taken the previous seminar on "[Digital Gazetteers](https://github.com/SunoikisisDC/SunoikisisDC-2019-2020/wiki/DCH-Session-5-Gazetteers)", you are welcome to use the data produced from the related exercise or project. You will need to export your annotated places as a GeoJSON file, then import the file into QGIS and save it as a shapefile. You will also need to download an elevation raster for the area where you will calculate overland travel, then compute the hillshade from this dataset. One free source is 30-meter resolution SRTM data, which you can search for using the USGS Earth Explorer Tool (https://earthexplorer.usgs.gov/).

**References**

* Franceschetti, S., Sorrentino, D., Mussi, F., Pasolli, M., Fontanari, S., Napolitano, M., Flor,
R., 2018. R.walk. Grass GIS 7.4 Reference Manual. https://grass.osgeo.org/grass74/manuals/r.walk.html, Accessed date: 16 December 2018.
* Miller, R.S., Franchi, M., Flor, R., 2018. R.drain. Grass GIS 7.4 Reference Manual. https://grass.osgeo.org/grass74/manuals/r.drain.html, Accessed date: 16 December 2018.
