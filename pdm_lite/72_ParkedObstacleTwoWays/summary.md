# Bench2Drive route 72 (id 3457): ParkedObstacleTwoWays (Town13)

- status: Completed
- driving score 66.56, route completion 100.0 %, infraction penalty 0.67
- simulated 251.9 s in 893 s wall time, route length 132 m
- speed: mean 1.8 km/h, max 37.9 km/h

## Infractions

- **outside_route_lanes**: Agent went outside its route lanes for about 6.0 meters (4.92% of the completed route)
- **scenario_timeouts**: Agent timed out a scenario
- min_speed_infractions: 15 checks (131.8%; 122.41%; 280.17%; 167.73%; 139.09%; 9.46%; 430.46%; 254.05%; 167.1%; 173.93%; 163.14%; 140.75%; 131.61%; 128.91%; 124.63% of the surrounding traffic's average speed)

## What the autopilot reacted to

- a vehicle: 26.7 s in all, first at t = 7.9 s
- a red light: 174.8 s in all, first at t = 0.1 s
- route shifted to pass an obstacle: 1.5 s in all, first at t = 243.8 s

## Files

- `map.png`: the route map
- `video.mp4`: chase camera, 4 frames/s at real time
- `steps.csv`: each tick (20 Hz)
- `result.json`: the leaderboard's result
- `leaderboard.log`: the leaderboard's output
