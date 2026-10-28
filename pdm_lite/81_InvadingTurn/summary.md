# Bench2Drive route 81 (id 3564): InvadingTurn (Town13)

- status: Failed - Agent got blocked
- driving score 9.81, route completion 51.0 %, infraction penalty 0.19
- simulated 302.3 s in 790 s wall time, route length 102 m
- speed: mean 0.6 km/h, max 39.3 km/h

## Infractions

- **collisions_layout**: Agent collided against object with type=static.prop.mesh and id=4822 at (x=6315.252, y=4998.168, z=172.664)
- **collisions_layout**: Agent collided against object with type=static.prop.mesh and id=4966 at (x=6315.228, y=5003.221, z=172.662)
- **collisions_layout**: Agent collided against object with type=static.prop.mesh and id=4821 at (x=6316.043, y=5011.131, z=172.63)
- **scenario_timeouts**: Agent timed out a scenario
- **vehicle_blocked**: Agent got blocked at (x=6316.033, y=5011.241, z=172.634)
- min_speed_infractions: 8 checks (132.23%; 119.81%; 115.9%; 121.15%; 128.19%; 122.73%; 110.89%; 8.56% of the surrounding traffic's average speed)

## What the autopilot reacted to

- a vehicle: 0.9 s in all, first at t = 13.6 s
- a red light: 182.6 s in all, first at t = 8.9 s
- route shifted to pass an obstacle: 296.8 s in all, first at t = 5.6 s

## Files

- `map.png`: the route map
- `video.mp4`: chase camera, 4 frames/s at real time
- `steps.csv`: each tick (20 Hz)
- `result.json`: the leaderboard's result
- `leaderboard.log`: the leaderboard's output
