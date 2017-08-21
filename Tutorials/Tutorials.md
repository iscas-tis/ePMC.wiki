## Running EPMC in Command Line
###  Help

In order to get the usage information of EPMC, one can start EPMC by following command:

```
java -jar epmc.jar help
```

The command should output following message:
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
where EPMC revision may change sometimes. The command in the usage specify the task
you want to complete, currently we support 7 types of commands, namely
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
## Adding a Plugin in EPMC
### How Plugin System Works
A plugin consists of following components:
 - a **resource** directory under src/main where you can put your messages resources;
 - a **message** class (optional) in which you can load your messages from the resource files during runtime;
 - an **option** class (optional) in which you can create your options for the plugin and one can choose the options via command line,
 - your implementation of something you need;
 - **BeforeOptionsCreation** by which the main program can load the plugin during the execution of the model checker;
 - a class (required) implements the interface **AfterOptionsCreation** and it tells the main program how to load this plugin and calls the **process** function defined in AfterOptionsCreation interface;
 - **MANIFEST** file to specify its dependencies on other plugins.

### Create Your First Plugin for ePMC
The easiest way to create your first plugin under the directory **plugins** is to
copy one plugin, say propertysolver-pctl and make following changes. Suppose the name of your plugin is propertysolver-reachability, you should then make
the following changes:
- In **pom.xml**, you should replace propertysolver-pctl with propertysolver-reachability;
- In **MANIFEST.mf** under resource folder, you should change the plugin name and plugin dependencies accordingly;
- In **.project**, you should change project name accordingly.

Once you have done above changes, you are ready to implement your own plugin.
Now you are going to implement your first model checker which can only handles formula P=? [F p] over DTMCS. Every new probabilistic model checker is required to implement the **PropertySolver** interface.

```java
public final class PropertySolverExplicitReachability implements PropertySolver {
    /**
    	give the identifier for your property solver, in ePMC
    	we recommend you to first give the solver name and then engine name
    */

    public final static String IDENTIFIER = "reachability-explicit";

	/**
    	give the identifier for your property solver, in ePMC
    	we recommend you to first give the solver name and then engine name
    */
    @Override
    public String getIdentifier() {
        return IDENTIFIER;
    }

	/** setModelchecker will be called by the main program
	    to establish the procedure for model checking */
    @Override
    public void setModelChecker(ModelChecker modelChecker) {
        assert modelChecker != null;
        this.modelChecker = modelChecker;
        if (modelChecker.getEngine() instanceof EngineExplicit) {
        	this.graph = modelChecker.getLowLevel();
        }
        // no need to use contextExpression
        //this.contextExpression = modelChecker.getContextExpression();
        this.contextValue = modelChecker.getModel().getContextValue();
    }

	@Override
	public void setProperty(Expression property) {
		this.property = property;
	}

	// initial states
	@Override
	public void setForStates(StateSet forStates) {
		this.forStates = forStates;
	}

	/**
	 * main program will call this function to solve the model checking problem
	 * */
    @Override
    public StateMap solve() throws EPMCException {
        assert property != null;
        assert forStates != null;
        assert property instanceof ExpressionQuantifier;
        StateSetExplicit forStatesExplicit = (StateSetExplicit) forStates;
        graph.explore(forStatesExplicit.getStatesExplicit());
        ExpressionQuantifier propertyQuantifier = (ExpressionQuantifier) property;
        // remove P=? part, get F a
        Expression quantifiedProp = propertyQuantifier.getQuantified();
        // doSolve does the model checking
        StateMap result = doSolve(quantifiedProp, forStates);
        //StateMap stores the reachability probabilities for every state in the graph
        return result;
    }

    /** collect the states which satisfy a */
    private StateMap doSolve(Expression property, StateSet states)
            throws EPMCException {
        // set states we are interested in
    	this.computeForStates = (StateSetExplicit) states;

    	// use propertysolver propositional to check the innners
        StateSet allStates = UtilGraph.computeAllStatesExplicit(modelChecker.getLowLevel());
        Set<Expression> inners = UtilReachability.collectReachabilityInner(property);
        for (Expression inner : inners) {
            StateMapExplicit innerResult = (StateMapExplicit) modelChecker.check(inner, allStates);
            UtilGraph.registerResult(graph, inner, innerResult);
        }
        allStates.close();

        BitSet oneStates = UtilBitSet.newBitSetUnbounded();        
        // collect all states which satisfied the propositional formula property
        Expression[] expressions = inners.toArray(new Expression[0]);
        Value[] evalValues = new Value[expressions.length];
        for (int varNr = 0; varNr < expressions.length; varNr++) {
            evalValues[varNr] = expressions[varNr].getType(modelChecker.getLowLevel()).newValue();
        }

        ExpressionTemporal propertyTemporal = (ExpressionTemporal)property;
        // evaluator for propositional formula a out of F a
        EvaluatorExplicitBoolean evaluator = UtilEvaluatorExplicit.newEvaluatorBoolean(
        		propertyTemporal.getOperand1(), graph, expressions);

        for (int node = 0; node < graph.getNumNodes(); node ++) {
            graph.queryNode(node);
            // collect the truth value of all atomic propositions in this state
            for (int exprNr = 0; exprNr < expressions.length; exprNr++) {
                evalValues[exprNr] = graph.getNodeProperty(expressions[exprNr]).get();
            }

            // check whether current state satisfies a out of F a
            // under the satisfaction values of inners
            boolean sat = evaluator.evaluateBoolean(evalValues);

            if (sat)  oneStates.set(node);

        }
        Log log = graph.getOptions().get(OptionsMessages.LOG);
        log.send(MessagesReachability.REACHABILITY_NUM_ONE_STATES, graph.getNumNodes(), oneStates.cardinality());
        // compute the reachability probabilities for every state in the model
        ValueArrayAlgebra results = UtilReachability.computeReachabilityProbability(graph, oneStates);
        return prepareStateMap(results);
    }



    /** get results for states we are interested in */
    private StateMap prepareStateMap(ValueArrayAlgebra values) {
    	TypeArray typeArray = TypeWeight.get(contextValue).getTypeArray();
    	ValueArray resultValues = UtilValue.newArray(typeArray, computeForStates.size());
    	TypeAlgebra typeWeight = TypeWeight.get(contextValue);
        Value val = typeWeight.newValue();
        for (int i = 0; i < computeForStates.size(); i++) {
            values.get(val, i);
            resultValues.set(val, i);
        }

        return UtilGraph.newStateMap(computeForStates.clone(), resultValues);
    }

    /**
     * this function determine whether the propertysolver can handle the model checking task
     * */
    @Override
    public boolean canHandle() throws EPMCException {
        assert property != null;
        if (!(modelChecker.getEngine() instanceof EngineExplicit)) {
            return false;
        }

        Semantics semantics = modelChecker.getModel().getSemantics();
        // only allow DTMC
        if (! SemanticsDTMC.isDTMC(semantics)) {
        	return false;
        }
        // has P=? quantifier
        if (!(property instanceof ExpressionQuantifier)) {
            return false;
        }

        ExpressionQuantifier propertyQuantifier = (ExpressionQuantifier) property;
        // only allow F a
        if (!UtilReachability.isReachability(propertyQuantifier.getQuantified())) {
            return false;
        }

        // check whether atomic propositions can be handled by propertysolver-propositional (if exists)
        Set<Expression> inners = UtilReachability.collectReachabilityInner(propertyQuantifier.getQuantified());
        StateSet allStates = UtilGraph.computeAllStatesExplicit(modelChecker.getLowLevel());
        for (Expression inner : inners) {
            modelChecker.ensureCanHandle(inner, allStates);
        }
        if (allStates != null) {
        	allStates.close();
        }
        return true;
    }


    // ---------------- some functions which are used for building the model graph
	@Override
    public Set<Object> getRequiredGraphProperties() throws EPMCException {
    	Set<Object> required = new LinkedHashSet<>();
    	// semantics for the graph (MDP, MC and etc.)
    	required.add(CommonProperties.SEMANTICS);
    	return required;
    }

    @Override
    public Set<Object> getRequiredNodeProperties() throws EPMCException {
    	// for node properties
    	Set<Object> required = new LinkedHashSet<>();
    	// STATE and PLAYER properties are required for all models
    	// will be used in compute SCCs
    	required.add(CommonProperties.STATE);
    	required.add(CommonProperties.PLAYER);

    	ExpressionQuantifier propertyQuantifier = (ExpressionQuantifier) property;
    	// collect atomic propositions in the formula
        Set<Expression> inners = UtilReachability.collectReachabilityInner(propertyQuantifier.getQuantified());
        // get the state set in graph
        StateSet allStates = UtilGraph.computeAllStatesExplicit(modelChecker.getLowLevel());
        // evaluate the satisfaction for all atomic propositions in the states
        for (Expression inner : inners) {
        	required.addAll(modelChecker.getRequiredNodeProperties(inner, allStates));
        }
    	return required;
    }

    @Override
    public Set<Object> getRequiredEdgeProperties() throws EPMCException {
    	Set<Object> required = new LinkedHashSet<>();
    	// require the edges of constructed graph being labelled by weights (probabilities)
    	required.add(CommonProperties.WEIGHT);
    	return required;
    }
}
```
