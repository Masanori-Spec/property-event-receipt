# PropertyEventReceipt

[配布ZIPをダウンロード](./PropertyEventReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline compatibility and minimum-edit receipt tool for bounded synchronous JavaBeans PropertyChangeSupport histories. Repeated registrations can cause repeated notifications; removing a global listener is different from removing a listener for one property. Two value references can be equal and suppress an event, while null/null can deliver. The absence of notifications can also mean no listener was registered. This tool compares registration, routing, observed event details and delivery multiplicity.

## Start

Linux, Python 3.12 standard library, OpenJDK **21.0.13.1** (java.desktop module for java.beans; no graphical UI). The bundled fixed Java source runs in source-file mode. No dependencies, arbitrary callbacks or code, UI, network, account or application data. Untested environment returns HOLD.

    python3 -B property_event.py plan examples/01-duplicate-registration-preserved.json --out receipt.json --export replay
    python3 -B property_event.py check examples/01-duplicate-registration-preserved.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-check

New paths only. Successful plans export the fixed Java probe, standalone replay driver, recipe, trace, observations and final canonical state bytes/evidence. Check recomputes the canonical receipt; not a signature. Exit 0 match/repair (replay: native/model agreement), 2 input/output/receipt rejected, 3 HOLD.

## Bounded input

61 synthetic examples. Version 1 contract: 1–12 steps, each old operation plus 1–5 allowed choices (first is baseline); 1–4 fixtures; 1–60 hard/soft observation views (at least one hard old/candidate constraint). A fixture {"registrations":[[0,0,1],[1,2,1],[2,2,3]]} uses at most eight initial registrations, ordered triples [kind, property ID, listener ID]. Kinds 0 global (property 0), 1 named, 2 proxy via global overload. Properties 0=null, 1="", 2="a", 3="b", 4="A". Four fixed recording listeners 1..4; 0=null. Stable synthetic source objects and values only. Values 0=null, 1/2 separate String("same") references, 3 String("different"), 4 Integer(-1), 5 Integer(0), 6 Integer(1), 7 Boolean.FALSE, 8 Boolean.TRUE.

Every policy has {"op":"add_named","property":2,"listener":1,"proxy_property":0,"old":0,"new":0,"index":0}. Unused coordinates must be 0.
- add_global/remove_global for all properties; add_named/remove_named for specific name; add_proxy/remove_proxy via the single-listener overload with PropertyChangeListenerProxy; add_named_proxy/remove_named_proxy via outer named overload with a one-level proxy (proxy_property is the inner property). Null inputs and duplicates are allowed as documented/observed.
- has/list_named/list_all call actual hasListeners/getPropertyChangeListeners APIs. reset re-creates registration seed but retains workbench cumulative delivery counts; noop does not alter state.
- fire_object/fire_int/fire_bool call firePropertyChange overloads (typed fixed old/new IDs; ints 4–6, booleans 7–8). fire_index_object/fire_index_int/fire_index_bool call fireIndexedPropertyChange, signed int index including negative/min/max. fire_event and fire_index_event explicitly construct a PropertyChangeEvent/IndexedPropertyChangeEvent with the alternate synthetic source, set a fixed propagation ID, then call firePropertyChange(event). No mutable event manipulation beyond this construction. Listeners only record and never throw, register, reenter or mutate event state.

## Native observations and planner

Each stage records global registrations and property-specific registration groups from getPropertyChangeListeners(), distinguishing real listener versus returned PropertyChangeListenerProxy. Groups are normalized by fixed property ID across named buckets: no hash-map bucket/overall named enumeration order claimed. Within-bucket order, actual delivery sequence, count per listener, cumulative observed count, event property, old/new reference ID, optional index, source object category, propagation ID presence and same-event reference are observed. Independent named calls and has checks for all five property IDs are compared. Property 0's named query is empty, has(null) checks global-only. The declared eligible list and suppression_expected are derived from prior validated registrations and known value equality; they do not claim to observe internal allocation when no callback is executed.

Production bucket-list model and independent flat registration ledger reproduce the actual native results. All candidate vectors are evaluated independently in optimizer tests. Planner minimizes candidate changes, then number of changed listed observations (soft included), then lexicographic choice indices. Whole same-depth proof required; max 10,000 candidate vectors. Unsupported runtime, model/native discrepancy, cap or infeasible constraints → HOLD without selected export. No arbitrary callback execution or code rewriting. Pinned-runtime order observations may be constrained, but do not establish cross-version ordering guarantees.

## Primary sources and limits

[Java SE 21 PropertyChangeSupport](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/beans/PropertyChangeSupport.html), [PropertyChangeListenerProxy](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/beans/PropertyChangeListenerProxy.html), [PropertyChangeEvent](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/beans/PropertyChangeEvent.html), [IndexedPropertyChangeEvent](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/beans/IndexedPropertyChangeEvent.html). The contracts describe duplicate listener notifications, one-at-a-time removal, null registration no-ops, all/named lookup, non-null equal-value suppression, indexed events. Exact dispatch order, outer-name proxy unwrapping, raw object/reference identity and cumulative sequence results are tested on the pinned runtime, not blanket portable guarantees. Fixed synchronous recording listeners only; excludes callback failures, reentrancy, threads, asynchronous/UI/Swing event delivery, Java serialization, arbitrary property names/classes, real model state or general program correctness.

Different from MapUpdateReceipt (map functions), PredicateShortCircuitReceipt (boolean call sequence), FutureOutcomeReceipt (future outcome) and IdentityMapReceipt (reference map semantics): this tool focuses on JavaBeans notification registration/dispatch scope, multiplicity, value suppression and indexed event metadata. No universal novelty/demand claim.

## Reproduce

    python3 -B tests/oracle.py
    mkdir verification-local
    for s in 0 1 2 3; do python3 -B tests/matrix.py --shard "$s" > verification-local/matrix-"$s".json; done
    python3 -B tests/matrix_merge.py verification-local
    python3 -B tests/release.py

Compare with verification and VALIDATION.md. MIT, inherited framework notices retained.
