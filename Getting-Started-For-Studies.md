As a starting point for the theory fundemantals, please check the first chapters of "Introduction to Elementary Particles" book by David J. Griffits. In addition, you can read the following lecture note by skipping the mathematical details in the introduction: [https://arxiv.org/abs/1709.04533 ](https://arxiv.org/abs/1709.04533)

**_Fundamental Level:_**

After a ROOT installation (https://root.cern/), you can follow the [CERN guide](https://root.cern/download/Users_Guide_3_5.pdf), and try to understand the following tutorials and the concept of the examples:

_For Histogram:_

- Creating Histograms 
- Fixed or Variable Bin Size 
- Filling Histograms 
- Random Numbers and Histograms 

_For Graph:_

- Creating Graphs 
- Graph Draw Options 
- Bar Graphs (AB) 
- Filled Graphs (AF) 
- Marker Options 
- Superimposing Two Graphs  

Additionally, you can follow the following link/course: [https://github.com/root-project/training/tree/master/BasicCourse](https://github.com/root-project/training/tree/master/BasicCourse )

Even more examples: (https://root.cern/doc/master/group__tutorial__hist.html) 

_Histograms:_

- Read a 1-D histogram from a [ROOT](https://root.cern/doc/master/namespaceROOT.html) File and draw it:  [h1ReadAndDraw.C](https://root.cern/doc/master/hist015__TH1__read__and__draw_8C.html)
- Fill a 1-D histogram from a parametric function:  [hist001__TH1__fillrandom_8.C](https://root.cern/doc/master/hist001__TH1__fillrandom_8C.html)
- Changing the Range on the X-Axis of a Histogram: [hist008__TH1__zoom_8.C](https://root.cern/doc/master/hist008__TH1__zoom_8C.html)

_Graph:_

- Draw a simple graph:   [gr001__simple_8.C](https://root.cern/doc/master/gr001__simple_8C.html)
- Draw a graph with error bars :   [gr002__errors_8.C](https://root.cern/doc/master/gr002__errors_8C.html)
- Draw two graphs with error bars :    [gr003__errors2_8.C](https://root.cern/doc/master/gr003__errors2_8C.html)

Try to understand the examples line by line. Please attempt to change the part of the code, print them out, and try to understand the concepts.

**_Tree Structures- Exercise with Particle Physics Data:_**

After building a solid background on graph and histogram structures, you can check the Tree structures. Check how one can read a tree structure. Afterwards, you can practice what you have learned by using a ROOT file from open data, and draw histograms of the physical parameters.

In the next step, go to the following CMS Open data page, [https://opendata.cern.ch/record/12100](https://opendata.cern.ch/record/12100), and download one of the ROOT files that is small within the JetNTuple_QCD_RunII_13TeV_MC_root_file_index.json list files as an example. 

If you open the file with ROOT, you will see the physical parameters that are stored in the file. Plot parameters like JetPt, Jeteta and jetMult by looping over events.

**_A little bit advanced level:_**

Once you became familiar with the tree structures, you can work on understanding the data analysis in particle physics. For this, you can use the following exercise to calculate the invariant mass of two muons, to apply cuts, and to understand the weighting and some statistical concepts: https://github.com/cms-opendata-education/cms-jupyter-materials-english/tree/master.

**_Advanced Level:_**

For those who have obtained the solid background, and want to understand the details of an analysis, you can check the following ttbar cross section measurement tutorial: [https://ippog.org/ippog_resource_database/cms-hep-tutorial](https://ippog.org/ippog_resource_database/cms-hep-tutorial). There are documentations and explanations at the end of the page. 


**_General Resources:_**

You can find the links and installation instructions in this twiki page: [https://github.com/IUHEPandML/DataAnalysis/wiki ](https://github.com/IUHEPandML/DataAnalysis/wiki)

For those who will need extra resources: 
- [Lecture Notes in Physics: Experimental Techniques in Modern High-Energy Physics](https://library.oapen.org/bitstream/handle/20.500.12657/61321/978-4-431-56931-2.pdf?sequence=1&isAllowed=y).

- [Experimental Techniques in Particle Physics](https://w3.iihe.ac.be/~jdhondt/Jorgen-ExpTechn/Lecture1-DataAnalysis-DHondt.pdf)

_Software Tutorials:_
- Tutorial related to Pyhton:  [IRIS-HEP Python For Analysis Training](https://indico.cern.ch/event/1430633/)
- Tutorial related to Unix, GitHub and Pyhton:  [IRIS-HEP Software Basic Training](https://indico.cern.ch/event/1428522/)

_Machine Learning:_
- [https://www.coursera.org/learn/machine-learning](https://www.coursera.org/learn/machine-learning)
- The courses of Andrew NG: [https://www.coursera.org/instructor/andrewng ](https://www.coursera.org/instructor/andrewng )


_Related to Detectors:_

- [Detector Physics](https://indico.mitp.uni-mainz.de/event/65/attachments/1698/1781/Kuehn.pdf)
- [The Physics of Particle Detectors](https://www.desy.de/~garutti/LECTURES/ParticleDetectorSS12/L1_Introduction_HEPdetectors.pdf)


