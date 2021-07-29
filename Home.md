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

# run with real robot
Gamepad: logicool F710
```
$ python motion_imitation/examples/whole_body_controller_example.py --use_real_robot=1 --max_time_secs=100 --use_gamepad=1
```