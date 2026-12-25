# Code samples

Start with [the worked example](../docs/route_example.md) and the [Python scoring function](backend/graph_engine.py#L38-L48). The function can be read in isolation. Importing the module also initializes the route engine, which expects a site database.

In Unity, [RouteFollower](unity/RouteFollower.cs) controls movement, [DigitalCane](unity/DigitalCane.cs) senses nearby obstacles and [HazardZone](unity/HazardZone.cs) represents a region of interest. These scripts belong to a larger Unity scene.
