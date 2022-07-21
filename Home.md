# Document
1. [How to train custom agent](#1.-How-to-train-custom-agent)
2. [How to test custom agent](#2.-How-to-test-custom-agent)

## 1. How to train custom agent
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

## 2. How to evaluate custom agent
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


