# Document
1. [Train custom agent](#1-train-custom-agent)
2. [Evaluate custom agent](#2-evaluate-custom-agent)
3. [Use custom reward function](#3-use-custom-reward-function)
4. [How to import off-road maps into recent CARLA versions?](#4-how-to-import-off-road-maps-into-recent-CARLA-versions)

## 1. Train custom agent
```python
from carla_game.carla_gamev09 import CarlaEnv

env = CarlaEnv(
    log_dir='./CarlaLog.txt', # filepath for writing server commands
    render=args.render, # if true, visualize state in first-person view
    plot=args.plot, # if true, visualize state in bird-eye view
    city_name=args.city_name, # name of city: Offroad 1~8
    weather=args.weather, # name of weather
    is_image_state=True # if true, rgb image is used as state. if false, sersor observation is used as state.
)
state = env.reset()
done = False
while not done:
    """
    Your code here
    get throttle, steering, brake from yout agent
    """
    next_state, reward, done, info = env.step([throttle, steering, brake])
```

## 2. Evaluate custom agent
modify main_benchmark.py 

you should make AgentWarpper class to use custom agent.

It should have __call__ method, and it gets four input (state, success, done, epinfos) and returns action [throttle, steering, brake]
```python
class AgentWarpper:
    def __init__(self):
        pass

    def __call__(self, state, success, done, epinfos):
        """
        Your code here
        get throttle, steering, brake from yout agent
        """
        return [throttle, steering, brake]
```
add this class [here](https://github.com/lssac7778/Off-road-Benchmark/blob/7a08adea341379ce6910e1103375cdfcc2d567ee/main_benchmark.py#L128)

and add if statement at [here](https://github.com/lssac7778/Off-road-Benchmark/blob/7a08adea341379ce6910e1103375cdfcc2d567ee/main_benchmark.py#L180)

finally, run main_benchmark.py and select your model using argument
```
python main_benchmark.py --load-dir LOADDIR # path of model weight
                         --save-dir SAVEDIR # directory that evaluation result will stored
                         --render # visualize state in first-person view
                         --plot  # visualize state in bird-eye view
                         --sensor_state # sersor observation is used as state.
                         --port # port of server
```
## 3. Use custom reward function
[get_reward_done](https://github.com/lssac7778/Off-road-Benchmark/blob/main/carla_game/carla_gamev09.py#L504) function generate reward and decide whether the state is terminal or not. 

The input of the function, epinfos (python dictionary) contains various state information which are useful to design reward function. 

keys of the epinfos are as follows:

|key|Description|Type|
|------|---|----|
|speed|speed of agent at current timestep|float (m/s)|
|prev_speed|speed of agent at previous timestep|float (m/s)|
|location|position of agnet at current timestep|tuple (x, y)|
|prev_location|position of agnet at previous timestep|tuple (x, y)|
|passed_wps|list of waypoints that agent have passed|List| 
|current_step|current step|int|
|mileage|mileage of agent in current timestep|float (m)|
|prev_mileage|mileage of agent in previous timestep|float (m)|
|track_width|The width of the track on which the agent travels, at current timestep|float|
|is_collision|true if agent collide with other objects|bool|
|nospeedtime_step|number of timestep that speed of agent is lower than certain value|int|
|current_heading|angle of agent at current timestep (degree)|float|
|paths|list of nearest k waypoints at current timestep. more than 1 path could be exist if crossroads exist|List|
|current_wp_index|index of nearest waypoint|int|
|prev_paths|path at previous timestep|List|
|distance_from_center|distance from center of track at current timestep (m)|float|
|cumulative_speed|sum of speed from first timestep to current timestep|float|
|average_speed|cumulative_speed/current_step|float|


## 4. How to import off-road maps into recent CARLA versions?
See [this](/lssac7778/Off-road-Benchmark/docs/[Add_Custom_Map_to_Carla.pdf](https://github.com/lssac7778/Off-road-Benchmark/blob/main/docs/Add_Custom_Map_to_Carla.pdf)) document.
