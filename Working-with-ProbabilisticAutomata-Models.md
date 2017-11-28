The implementation of this model was realized using Xcore (a concrete syntax for EMF Modelling, [see here](https://wiki.eclipse.org/Xcore))

The main xcore file that defines the model can be found in `de.hu_berlin.cchecker.core.models.pdfa`.

If you want to have a look, hit Ctrl - Shift - R in the Java Perspective and search for the file `ProbabilisticAutomata.xcore`. (Make sure to open the one with the path `de.hu_berlin.cchecker.core/..` and not `consistenty-checking-dev-project/...`)

All the classes you will directly be dealing with are generated and can be found in the `src-gen` directory of the core project. Specifically, the package `de.hu_berlin.cchecker.core.models.pdfa` contains all the generated model interfaces.

See the following sample code snippets for exemplary use of the models:

### Breadth-first traversal of a PA
```
// We use the alergia result from task1 as example data
ProbabilisticAutomata automata = ProbabilisticAutomataTestUtils.createTask1AlergiaResult();

Deque<ProbabilisticState> stateStack = new ArrayDeque<>();
stateStack.push(automata.getStartState());
Set<ProbabilisticState> visitedStates = new HashSet<>();

while (!stateStack.isEmpty()) {
    ProbabilisticState s = stateStack.removeLast();
    System.out.println(s.getStateId() + "[" + s.getTerminatingProbability() + "]\n");
    visitedStates.add(s);
    
    for (ProbabilisticTransition transition : s.getOutgoingTransitions()) {
        ProbabilisticState target = transition.getTarget();
        
        // Only add to stack if unvisited
        if (!visitedStates.contains(target)) {
            stateStack.push(target);
        }
    }
}
```

### Create a simple automata

The following code creates the automata model for this simple probabilistic automata:

![a](http://i.imgur.com/gYwLL3k.png)

```
ProbabilisticAutomata a = PdfaFactory.eINSTANCE.createProbabilisticAutomata();

// Set label mappings
a.getTransitionLabels().put(0, "try");
a.getTransitionLabels().put(1, "win");

ProbabilisticState state1 = PdfaFactory.eINSTANCE.createProbabilisticState();
state1.setStateId(0);
ProbabilisticState state2 = PdfaFactory.eINSTANCE.createProbabilisticState();
state2.setStateId(1);
// State 2 is a terminating state
state2.setTerminating(true);
// State 2 has a termination probability of 0.2
state2.setTerminatingProbability(0.2);

// Create a transition from state1 to state1 with label "try"
// and transition probability 0.5
ProbabilisticTransition s1_s1 = PdfaFactory.eINSTANCE.createProbabilisticTransition();
s1_s1.setSource(state1);
s1_s1.setTarget(state1);
s1_s1.setTransitionId(0); // Set label(transitionId) to 0 --> "try"
s1_s1.setProbability(0.5); // Set probability
state1.getOutgoingTransitions().add(s1_s1);

// Create a transition from state1 to state1 with label "win"
// and transition probability 0.5
ProbabilisticTransition s1_s2 = PdfaFactory.eINSTANCE.createProbabilisticTransition();
s1_s2.setSource(state1);
s1_s2.setTarget(state2);
s1_s2.setTransitionId(1); // Set label(transitionId) to 0 --> "win"
s1_s2.setProbability(0.5); // Set probability
state1.getOutgoingTransitions().add(s1_s2);

// Create a transition from state2 to state2 with label "win"
// and transition probability 0.8
ProbabilisticTransition s2_s2 = PdfaFactory.eINSTANCE.createProbabilisticTransition();
s2_s2.setSource(state2);
s2_s2.setTarget(state2);
s2_s2.setTransitionId(1); // Set label(transitionId) to 1 --> "win"
s2_s2.setProbability(0.8); // Set probability
state2.getOutgoingTransitions().add(s2_s2);

// Make state1 the start state
a.setStartState(state1);

// Add all our states to the automata
a.getStates().add(state1);
a.getStates().add(state2);

System.out.println(ProbabilisticAutomataTestUtils.toTextualRepresentation(a));
```

The final method will print a textual representation of our automata that looks like this:

```
0[0.0]
	-try[0.5]-> 0
	-win[0.5]-> 1
1[0.2]
	-win[0.8]-> 1

```

This can be useful for debugging or testing purposes. The method can be found in the `ProbabilisticAutomataTestUtils` class.

### ProbabilisticAutomataTestUtils
This class provides some utility methods to make dealing with PA-Models easier. It also provides an easy method to retrieve the PA model of the alergia output in task 1. 
Test code for PA-Models (See `ProbabilisticAutomataTests` in the test project) can also be insightful when learning about the usage of PA-Models.