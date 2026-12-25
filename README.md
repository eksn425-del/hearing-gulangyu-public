# Hearing Gulangyu · 听见鼓浪屿

On Gulangyu, an island in Xiamen, a short walk can include a steep climb or a stretch of slippery paving. We built a guide that lets a visitor weigh those obstacles against the length of a detour.

I led the team, developed the app prototype and Python routing service, and built the Unity scene for testing routes.

[Worked route example](docs/route_example.md) · [Obstacle sensing](code_samples/unity/DigitalCane.cs) · [Voice and photo interactions](docs/VOICE_PHOTO_INTERACTION.md)

## Route comparison

In **10 paired Unity simulations**, the route weighted for slope and surface conditions added about **80 m** and **41 seconds**. The share of simulated agents exposed to a modeled hazard fell from **41.0% to 13.5%**.

![Unity results for two routes. The weighted route had lower hazard exposure, a longer path and a longer completion time.](assets/figures/paper_ab_summary.png)

For someone who tires easily, the extra distance could matter as much as the paving. I would show both options with the difference in walking time and a short explanation of the detour.

## How the prototype works

1. **Score each path segment.** The [Python routing service](code_samples/backend/graph_engine.py) combines distance, squared slope and surface friction. Each mobility profile gives those factors different weights.
2. **Follow the route.** A [Unity component](code_samples/unity/RouteFollower.cs) moves a simulated walker between waypoints. A [virtual cane](code_samples/unity/DigitalCane.cs) uses raycasts to detect obstacles and trigger audio cues.
3. **Explain the next turn.** The [guide design](docs/VOICE_PHOTO_INTERACTION.md) uses the visitor’s location to resolve a question like “Is this road steep?” If several streets match, it asks which one the visitor means.

[Study maps](assets/figures/gulangyu_map.jpg) · [Visitor needs in Chinese](docs/USER_RESEARCH_SUMMARY_CN.md) · [Evaluation notes](docs/ROUTING_AND_VALIDATION_METRICS.md)

The [code samples](code_samples/) cover routing and sensing. Running the full walk requires the site database and Unity scene.

## 中文简介

在鼓浪屿，多走一段路能避开哪些坡道和湿滑路面？我带队开发了导览原型，负责应用、后端路径计算和 Unity 模拟。我们把绕行距离、耗时和模拟风险暴露放在一起比较，方便不同出行需求的人判断这段绕行是否值得。
