# System architecture

The [guide design](VOICE_PHOTO_INTERACTION.md) matches a request to a place. A request for directions goes to the [routing service](../code_samples/backend/graph_engine.py), which scores edges in a street graph and computes turn instructions. A question about a landmark uses location and heritage information.

The Unity scene tests movement separately. The [route follower](../code_samples/unity/RouteFollower.cs) moves through waypoints, while the [digital cane](../code_samples/unity/DigitalCane.cs) checks for obstacles. The [evaluation notes](ROUTING_AND_VALIDATION_METRICS.md) explain the measures.

[Visitor scenarios](visitor_scenarios.md) · [Worked example](route_example.md)
