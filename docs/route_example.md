# Why the same path can cost more

The [routing function](../code_samples/backend/graph_engine.py#L38-L48) scores a segment using its distance, slope and surface friction. Lower scores are preferred. The weights belong to the prototype and the scores have no physical unit.

Take a flat 20 m segment with a friction input of 0.5. Using the default profile, the distance term is 20 and the friction term is 5 / 0.5 = 10. That gives a score of **30**.

Change only the friction input to 0.25. The friction term doubles to 20. The same segment now scores **40**. A 25 m detour with the original surface scores **35**, so the longer segment wins in this simplified example.

This calculation illustrates one edge at a time. The [Unity experiment](../README.md#route-comparison) compares whole routes and records exposure separately.
