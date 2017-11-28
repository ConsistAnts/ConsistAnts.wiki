The main class of this model is `de.hu_berlin.cchecker.models.traces.TraceDataset`. Models are parsed from files via `de.hu_berlin.cchecker.models.traces.TraceDatasetParser` using Jackson's ObjectMapper, yielding a `TraceDataset`.

If you have a transition id, you can look up the readable name of that transition like this:

    TraceDataset dataset = new TraceDatasetParser().parseTraceDatasetFromFile(new File("tracedatafile.trc"));
    String transitionName = dataset.getTransitionIdToLabel().get(transitionId);

And you can get a list of transitions in order for each trace like this:

    TraceDataset dataset = new TraceDatasetParser().parseTraceDatasetFromFile(new File("tracedatafile.trc"));
    List<Trace> traces = dataset.getTraces();
    for (Trace trace : traces) {
        List<OrderedTransition> transitions = trace.getTransitions();
    }

## TraceTestUtils

This class contains a method `getTask1TraceDataset()` which will return the traces from Task 1 directly as a TraceDataset, ready to be used.