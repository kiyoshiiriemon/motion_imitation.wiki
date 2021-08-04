# setup memo

tensorflow 1.15 requires python <= 3.7
```
$ sudo apt install python3.7 python3.7-dev python3.7-venv
$ python3.7 -m venv ~/myenv
$ source ~/myenv/bin/activate
$ pip install --upgrade pip
$ pip install -r requirements.txt
$ pip install filterpy
```

# build sdk and set path
```
$ cd third_party/unitree_legged_sdk/
$ cmake -Bbuild build
$ cmake --build build
$ export PYTHONPATH=~/motion_imitation/third_party/unitree_legged_sdk/build
```

# add the following lines to /etc/security/limits.conf
```
<username> soft memlock unlimited
<username> hard memlock unlimited
<username> soft nice eip
<username> hard nice eip
```

# run with real robot
Gamepad: logicool F710
```
$ python motion_imitation/examples/whole_body_controller_example.py --use_real_robot=1 --max_time_secs=100 --use_gamepad=1
```