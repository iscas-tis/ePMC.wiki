Basically, there are four kinds of plugins in ePMC:

- **Stable plugins** which are ready to release,

- **Experimental plugins** which still need more tests,

- **Plugins under construction** which are under development,

- **Internal plugins** which are only visible by our group members.

In the following, we introduce the plugins in different categories.

## Stable plugins

1. Algorithm group
    - **algorithm**. This plugin provides classical algorithms which are often used in model checking procedures. The algorithms currently provided are:
        * *FoxGlynn* which computes Poisson probabilities for CTMCs. The implementation follows the paper<sup>[url](https://pms.cs.ru.nl/iris-diglib/src/getContent.php?id=2011-Jansen-UnderstandingFoxGlynn)</sup> by David N. Jansen.
        * *Tarjan* which is a well-known SCC decomposition algorithm by Robert Tarjan<sup>[url](https://en.wikipedia.org/wiki/Tarjan%27s_strongly_connected_components_algorithm)</sup>. It can only be used for explicit data structure.
        * *Bloem* and *Chatterjee* algorithms compute the SCCs using BDDs. They were proposed by Roderick Bloem et al. and Krishnendu Chatterjee et al., respectively.

2. Automata group  
    - **automata**. This plugin provides an uniform interface for automata such as Buechi and Rabin automata.
    - **automata-determinisation**. This plugin provides the algorithms proposed by Sven Schewe to determinize nondeterministic Buechi automata to deterministic Rabin automata and deterministic Parity automata.
    - **automata-generalize-rabin**. This plugin provides the algorithms to transform an LTL formula to a generalized deterministic Rabin automaton. This is a reimplementation of Rabinizer 3<sup>[url](https://www7.in.tum.de/~kretinsk/rabinizer3.html)</sup>.

3. Command group
    - **command-check**. This plugin calls the model checker to do the model checking task.
    - **command-explore**. This plugin explores the state space of input probabilistic models.
    - **command-expression2automaton**. This plugin calls an external tool, say SPOT<sup>[url](https://spot.lrde.epita.fr/)</sup>, to transform an LTL formula to an automaton.
    - **command-help**. This plugin prints out the usage messages.
    - **command-lump**. This plugin takes as input a probabilistic model and outputs a new model which is bisimilar to the original model.
    - **command-server**. This plugin serves as a server to handle the model checking request.

4. Constraint solver group
    - **constraintsolver**. This plugin provides an uniform interface to use a constraint solver.
    - **constraintsolver-isat3**. This plugin implements the constraintsolver interface and calls the external solver iSAT3<sup>[url](https://projects.informatik.uni-freiburg.de/projects/isat3/)</sup> to find a feasible solution. The constraints can be linear and non-linear. However, it requires to specify the location of the corresponding tool executable via command line.
    - **constraintsolver-lp-solve**. This plugin implements the constraintsolver interface and calls the tool lpsolve<sup>[url](https://sourceforge.net/projects/lpsolve/)</sup> to find a feasible solution. The tool only allows linear constraints.
    - **constraintsolver-smt-lib**. This plugin implements the constraintsolver interface and calls an external solver which takes as input an SMT-LIB format file. The constraints can be linear and non-linear. However, it requires to specify the location of the corresponding tool executable via command line.

    Note that, if **constraintsolver** is used, then at least one of the concrete implementations has to be included as well.

5. BDD group
    - **dd**. This plugin provides an uniform interface to use a Binary Decision Diagrams (BDDs) library.
    - **dd-beedeedee**. This plugin implements the dd interface by using the Java library
   BeeDeeDee<sup>[url](https://github.com/JuliaSoft/BeeDeeDee)</sup>, which is a library for multithreaded binary decision diagrams.
    - **dd-buddy**. This plugin implements the dd interface by using the C library
   BuDDy<sup>[url](https://sourceforge.net/projects/buddy/)</sup>, which is a small and an efficient BDD library.
    - **dd-cacdd**. This plugin implements the dd interface by using the C++ library
   CacBDD<sup>[url](http://kailesu.net/CacBDD/)</sup>, which implements a dynamic cache management algorithm.
    - **dd-cudd**. This plugin implements the dd interface by using the C library
   CUDD<sup>[url](http://vlsi.colorado.edu/~fabio/)</sup>. CUDD is the most well-known BDD library, which is the default BDD library in PRISM model checker.
    - **dd-cudd-mtbdd**. This plugin implements the dd interface by using the multi-terminal binary decision diagrams (MTBDDs) in CUDD.
    - **dd-jdd**. This plugin implements the dd interface by using the library JDD<sup>[url](https://bitbucket.org/vahidi/jdd/wiki/Home)</sup>, which is a Java implementation of binary decision diagrams inspired by BuDDy.
    - **dd-sylvan**. This plugin implements the dd interface by using the library Sylvan<sup>[url](https://github.com/utwente-fmt/sylvan)</sup>, which is a parallel (multi-core) BDD library written in C.
    - **dd-sylvan-mtbdd**. This plugin implements the dd interface by using the multi-terminal binary decision diagrams (MTBDDs) in Sylvan.

    Note that, if **dd** is used, then at least one of the concrete implementations has to be included as well.

6. Expression group
    - **expression-basic** (used to be expression-standard). This plugin is designed to provide an uniform interface as well as the corresponding data structures to handle formulas such as PCTL and PLTL.

7. Expression format in isat3
    - **sexpression**.(should be moved to isat3). This plugin provides a parser as well as the data structure for S-expression<sup>[url](https://en.wikipedia.org/wiki/S-expression)</sup>.
      Currently it is only used to parse the input file for iSAT3 solver.

8. Graph group
    - **graph**.  This plugin provides an uniform interface as well as the data structures to store various models as a graph. The model can be a Markov chain, a Markov decision process, an automaton and any models which could be interpreted as a labeled graph. It also provides the interfaces to access the properties in the nodes or the properties on the edges. For instance, you can collect all atomic propositions which hold in a state via evaluating the properties of that state node.

9. Graph solver group
    - **graphsolver**. This plugin provides an uniform interface to solve linear programming problems on a graph.
    - **graphsolver-iterative**. This plugin implements the graphsolver interface to solve the given linear programming problem by value iteration. It provides *Jacobi* method and *Gauss-Seidel* method to do the iteration.
    - **graphsolver-lp**. This plugin implements the graphsolver interface to solve the given linear programming problem by tool lpsolve.

    Note that, if **graphsolver** is used, then at least one of the concrete implementations has to be included as well.

10. Jani format group
    - **jani-exporter**. This plugin allows you to export the models and properties in JANI format.
    - **jani-interaction**. This plugin implements the communication architecture between the client and the server using JANI format.
    - **jani-model**. This plugin provides a parser to transform an input JANI model to a graph or an MTBDD. It is also able to parse the input JANI formula.
11. Lumping algorithms
    - **lumper-explicit-signature**. This plugin implements a signature based lumping algorithm for probabilistic systems.
    - **lumper-dd** (used to be lumping-dd). This plugin implements a lumping algorithm for probabilistic systems by using MTBDDs.
12. Prism format group
    - **prism-format** (used to be prism). This plugin provides a parser to transform a given PRISM model description to an explicit graph or an MTBDD. It also provides a parser for the input formula.

13. Property solvers group
  In order to build a model checker, one has to implement the interface propertysolver. The property solvers contained in ePMC are listed as follows.
    - **propertysolver-coalition**. This plugin provides a solution to solve a probabilistic Parity game against linear temporal properties.
    - **propertysolver-filter**. This plugin provides a way to handle the *filter* operation in the given PRISM formula.
    - **propertysolver-ltl-fairness**. This plugin implements an efficient method to handle fairness properties specified in LTL formuas which contain only F and G modalities.
    - **propertysolver-ltl-lazy**. This plugin implements an efficient method to model check the LTL over the probabilistic systems which is published at CONCUR 2015<sup>[url](http://drops.dagstuhl.de/opus/volltexte/2015/5391/)</sup>.
    - **propertysolver-multiobjective**. This plugin implements a multi-objective model checking algorithm for probabilistic systems.
    - **propertysolver-operator**. This plugin provides a way to handle all operators occurred in the given formula.
    - **propertysolver-pctl**. This plugin implements the PCTL model checking algorithm over probabilistic systems.
    - **propertysolver-propositional**. This plugin provides a way to identify all states which satisfy the given propositional formula.
    - **propertysolver-reward**. This plugin implements a model checking algorithm to
   handle the probabilistic systems with rewards.

14. Value group
    - **value-basic** (used to be value-standard). This plugin contains an unifom interface to use all kinds of variables occurred in ePMC.

## Experimental Plugins
1. Interval MDP
    - **imdp**.  This plugin implements a parser as well as a lumping algorithm for interval Markov decision processes.
2. Parametric Models
    - **param**.  This plugin implements a parser for parametric Markov models. It also provides the interfaces to handle rational functions.
3. Parametric Markov chains
    - **param-ltl-unambiguous**. This plugin implements a synthesis algorithm for parametric Markov chains against PLTL formula by obtaining an unambiguous Buechi automaton from the given LTL formula.

## Plugins under construction
1. BDD group
    - **dd-meddly**. This plugin intends to implement the dd interface by using the MEDDLY, which stands for Multi-terminal and Edge-valued Decision Diagram LibrarY.

2. Arbitrary precision number group

   Following libraries are used for arbitrary-precision model checking.
    - **wrapper-gmp** (used to be gmp). This plugin intends to provide a wrapper to use GMP<sup>[url](https://gmplib.org/)</sup>, which is a library for arbitrary precision arithmetic, operating on signed integers, rational numbers, and floating-point numbers.
   - **wrapper-mpfr** (used to be mpfr). This plugin intends to provide a wrapper to use MPFR<sup>[url](http://www.mpfr.org/)</sup>, which is a C library for multiple-precision floating-point computations with correct rounding.

3. IC3 group
    - **ic3**. This plugin intends to do probabilistic model checking by using IC3 algorithm to over approximate the state space.

4. Predicate transformation
    - **predtransform**. This plugin intends to do probabilistic model checking by using predicate abstraction to over approximate the state space.

5. Property solver
    - **propertysolver-ltl-fg**. This plugin intends to do probabilistic model checking against LTL formula with only F and G modalities by the fairness model checking algorithm.
    - **propertysolver-uct**. This plugin intends to do probabilistic model checking by learning algorithm UCT, which is basically a Monte-Carlo tree search algorithm.

6. RDDL format
    - **rddl-format** (used to be rddl). This plugin provides a parser as well as the data structures for RDDL format.


## Internal plugins
1. Quantum Markov chains
    - **qmc**. This plugin implements a model checking algorithm for quantum Markov chains.
2. Special quantum Markov chains
    - **specialise-qmc**. This plugin implements a adapted model checking algorithm for quantum Markov chains.
3. Stochastic Markov games
    - **specialise-smg**. This plugin implements an algorithm for stochastic Markov games.
4. Timed automata
    - **timedautomata**. This plugin provides various automata augmented with time, such as probabilistic timed automata, stochastic timed automata and timed automata.