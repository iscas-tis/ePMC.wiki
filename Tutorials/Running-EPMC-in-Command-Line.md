## Running EPMC in Command Line

### Commands and Options

EPMC is designed to support various types of plugins. Consequently, the packaged binaries are labelled as different distributions, according to the different included plugins. Different distributions may support different commands and options.
In order to get the usage information of a EPMC binary jar-package, one can start EPMC by following command:

```
java -jar epmc.jar help
```

The command should print the following message (here we use the standard distribution as an example)
```
EPMC: Extensible Probabilistic Model Checker

Running EPMC revision c87fd044fea3038efc0ab3a343830f319803165a
Usage: <epmc> <command> [program-options]

Available commands:
  check ................. Analyse given model and property
  explore ............... Explore state space of given model
  expression2automaton .. Translate expression to automaton
  help .................. Show program usage description
  lump .................. Lump given model given property
  jani-export ........... Export JANI model
  prism-export .......... Export PRISM model

Available program options:
...
```
where EPMC revision may change sometimes. 

`<command>` in the usage specify the task
you want to complete. Currently we support 7 types of commands, namely
* **check**. This command takes as input a model and properties to verify whether the input model satisfies all input properties.
* **explore**. This command takes as input a model and build the explicit state space for the input model.
* **expression2automaton**. This command takes as input PLTL formulae and call the spot tool to build the corresponding automata.
* **help**. This command is used to print out the usage information for EPMC.
* **lump**. This command takes as input a model and use bisimulation algorithm to reduce the state space of the input model.
* **jani-export**. This command will export the input model in JANI format.
* **prism-export**. This command will export the input model in PRISM format.

The program options specify detailed options for EPMC to complete the input task, such as the data structure, the SCC decomposition algorithm and other useful self-controlled options to be used in the task. We will go to those options in the following.

### Specify input models and properties
To use EPMC to complete a model checking task, the easiest way is to use check command and to only provide the input model and the properties. In EPMC, we support two kinds of model formats, namely PRISM and JANI. Therefore you have to first specify which kind of format you provide using following option.
```
--model-input-type prism
```
or 
```
--model-input-type jani
```
Afterwards, you can specify the input model file and the input property file as follows.
```
--model-input-files dice.prism --property-input-files dice.prop
```
Thus, we can use the following command to verify whether the algorithm in [Getting Started](../wiki/Getting-Started) is correct.
```
java -jar epmc-standard.jar check --model-input-type prism --model-input-files dice.prism --property-input-files dice.prop
```  
The output of the EPMC will be the following:
```
Running EPMC revision c87fd044fea3038efc0ab3a343830f319803165a
Assertions are disabled. In case of incorrect results or otherwise strange behaviour, please run the JVM with "-ea" parameter.
Starting model checking...
Analysing property P=1/6 [F (s=7&d=1)] & P=1/6 [F (s=7&d=2)] & P=1/6 [F (s=7&d=3)] & P=1/6 [F (s=7&d=4)] & P=1/6 [F (s=7&d=5)] & P=1/6 [F (s=7&d=6)]
Starting to build model...
Building model done. 13 states. Time for model exploration: 0 seconds.
Starting iteration...
...
Done. Did 0 iterations in 0 seconds.
Finished model checking. Time required: 1 seconds
P=1/6 [F (s=7&d=1)] & P=1/6 [F (s=7&d=2)] & P=1/6 [F (s=7&d=3)] & P=1/6 [F (s=7&d=4)] & P=1/6 [F (s=7&d=5)] & P=1/6 [F (s=7&d=6)]: true
```
### Other useful options
There are many useful options we might be happy to use in the following:
* **Model Checking Engine**
```
--engine <explicit|explorer|dd> 
       default: explicit
```
Similar as PRISM model checker, we also can use **Sparse Matrix**, i.e., explicit engine, or **(Multi-Terminal) Binary Decision Diagram**, i.e., dd engine, to store the model and to verify the properties. Note that explorer engine only explores the state space of the input model and reports statistics of the model like the number of states and transitions.

* **Decision Diagram packages**
```
--dd-binary-engine
        DD engine to use for binary decision diagrams
        type: <cudd>
        default: cudd
--dd-multi-engine
        DD engine to use for multi-terminal decision diagrams
        type: <cudd-mtbdd>
        default: cudd-mtbdd
```
If you use dd engine, you can also specify which decision diagrams you want to use. By default, we use **cudd** as the backend package to support (multi-terminal) decision diagrams. But we also support other dd packages like 
**buddy**, **cacbdd**, **jdd** and **sylvan**. For more information on decision diagrams, please read our [Plugins in EPMC](../wiki/Plugins-in-ePMC) page.

* **Symbolic SCC decomposition**
```
 --dd-scc-algorithm <chatterjee|bloem>
       default: bloem
```
Our SCC decomposition is the well-konwn **tarjan** algorithm when we use explicit engine. As for dd engine, by default we use **bloem** algorithm to compute SCCs, but we can also use **chatterjee** algorithm with above option.

* **Iteration solver**
```
--graphsolver-iterative-method <jacobi|gauss-seidel>
       default: gauss-seidel
```
In probabilistic model checking, we have to compute the reachability probability which is reduced to solve an linear equation system. In practice, we use iteration method like **Jacobi** and **Gauss-Seidel** to solve the equation system. With this method, you can specify the iteration method you want to use in the model checking procedure.

For other information on options, please refer to the **help** output messages and our [Plugins in EPMC](../wiki/Plugins-in-ePMC) page. 