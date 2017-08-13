### ePMC - (An Extendible Probabilistic Model Checker, previously known as IscasMC)

ePMC is a successor of the model checker IscasMC which only focuses on PLTL model checking over MDP. While the main characteristics of EPMC are the high modularity of the tool, the possibility to extend EPMC with plugins to add new functionalities, and its availability on multiple platforms.

ePMC achieves its flexibility by an infrastructure that consists of a minimal core part and multiple plugins that is very convenient to develop a new model checker based on the core parts of ePMC.

ePMC includes support for PCTL, PLTL, and their extension to PCTL*. In addition, it can also be used to analyse 2.5-player games. ePMC is mainly developed in Java, but accesses a few libraries written in C/C++ to increase performance or to access well established legacy code. Its graphical user interface (GUI) is a single static webpage hosted in a JavaFX webview control. The GUI communicates with the backend, where core functions (like model checking) and high-privilege operations (like file I/O) are realised.