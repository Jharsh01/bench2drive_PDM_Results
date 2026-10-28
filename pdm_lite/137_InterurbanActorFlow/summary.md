# Bench2Drive route 137 (id 23910): InterurbanActorFlow (Town12)

- status: Failed - Agent got blocked
- driving score 17.68, route completion 27.2 %, infraction penalty 0.65
- simulated 64.7 s in 171 s wall time, route length 107 m
- speed: mean 1.7 km/h, max 40.2 km/h

## Infractions

- **collisions_layout**: Agent collided against object with type=static.guardrail and id=0 at (x=4042.326, y=3998.819, z=368.986)
- **vehicle_blocked**: Agent got blocked at (x=4041.034, y=4000.904, z=368.978)
- min_speed_infractions: 4 checks (284.51%; 230.57%; 160.74%; 232.08% of the surrounding traffic's average speed)

## What the autopilot reacted to

- a vehicle: 0.7 s in all, first at t = 1.9 s

## Files

- `map.png`: the route map
- `video.mp4`: chase camera, 4 frames/s at real time
- `steps.csv`: each tick (20 Hz)
- `result.json`: the leaderboard's result
- `leaderboard.log`: the leaderboard's output
