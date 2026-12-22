# F1TENTH 시뮬레이터

ROS 2 Humble용 F1TENTH 시뮬레이터. 차량 동역학, 2D 라이다, 충돌 판정이 C++ 코어에서 돌아가고 RViz로 화면 확인.
기본 맵은 levine.

![RViz 화면](f1tenth_gym_ros/f1tenth_gym_ros.png)

## 준비물

- Ubuntu 22.04 + ROS 2 Humble
- C++ 컴파일러, pip: `sudo apt install build-essential python3-pip`
- rosdep (처음 한 번만): `sudo rosdep init && rosdep update`

## 설치

```bash
cd ~
git clone https://github.com/sinbeomkim/f1tenth_sim.git
cd f1tenth_sim
./install.sh
```

`install.sh`가 하는 일:

1. `pip3 install -e ./gym`: 시뮬레이터 파이썬 패키지(f110_gym) 설치, C++ 코어 컴파일
2. `rosdep install`: ROS 의존 패키지 설치 (sudo 비밀번호를 물어볼 수 있음)
3. `colcon build`: ROS 2 브리지(f1tenth_gym_ros) 빌드

## 실행

쓰는 셸에 맞는 쪽 사용 (`echo $SHELL`로 확인).

**bash** (Ubuntu 기본)

```bash
source /opt/ros/humble/setup.bash
source ~/f1tenth_sim/install/setup.bash
ros2 pkg prefix f1tenth_gym_ros   # ~/f1tenth_sim/install/f1tenth_gym_ros 경로가 나오면 정상
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

**zsh**

```zsh
source /opt/ros/humble/setup.zsh
source ~/f1tenth_sim/install/setup.zsh
ros2 pkg prefix f1tenth_gym_ros   # ~/f1tenth_sim/install/f1tenth_gym_ros 경로가 나오면 정상
ros2 launch f1tenth_gym_ros gym_bridge_launch.py
```

RViz가 뜨고 levine 맵 위에 차량 한 대가 놓임. 새 터미널마다 `source` 두 줄 먼저 실행 (`./install.sh`는 처음 한 번만).
`ros2 pkg prefix`에 다른 경로가 나오면 다른 시뮬레이터 워크스페이스가 먼저 잡힌 상태이므로 `~/.bashrc`(`~/.zshrc`)의 `source` 줄 확인.

키보드로 움직여 보기 (다른 터미널):

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

RViz 상단의 **2D Pose Estimate**로 차량 위치 재설정.

## 토픽

| 토픽 | 타입 | 방향 | 내용 |
|---|---|---|---|
| `/drive` | `ackermann_msgs/AckermannDriveStamped` | 구독 | 조향각 [rad], 속도 [m/s] 명령 |
| `/scan` | `sensor_msgs/LaserScan` | 발행 | 라이다 (1080개 빔, 시야각 4.7 rad) |
| `/ego_racecar/odom` | `nav_msgs/Odometry` | 발행 | 차량 위치, 속도 |
| `/initialpose` | `geometry_msgs/PoseWithCovarianceStamped` | 구독 | 차량 위치 재설정 |
| `/cmd_vel` | `geometry_msgs/Twist` | 구독 | 키보드 조종 (`kb_teleop: True`일 때) |

자기 주행 노드는 `/scan`, `/ego_racecar/odom`을 받아서 `/drive`로 명령을 보내는 구조.

## 설정

설정 파일은 `f1tenth_gym_ros/config/sim.yaml` 하나. `--symlink-install`로 빌드했으므로 고친 뒤 재빌드 없이 다시 launch만 하면 반영.

- `map_path`: 맵. 아래 [맵 바꾸기](#맵-바꾸기) 참고
- `sx`, `sy`, `stheta`: 시작 위치 [m, m, rad]
- `scan_fov`, `scan_beams`: 라이다 시야각, 빔 개수
- `num_agent`: 차량 수 (2로 두면 상대 차량 추가. 토픽은 `/opp_drive`, `/opp_scan`, `/opp_racecar/odom`)
- `vehicle.*`: 차량 동역학 파라미터. 각 값의 의미는 [vehicle_parameters.md](f1tenth_gym_ros/config/vehicle_parameters.md) 참고

### 맵 바꾸기

1. 맵 이미지와 맵 yaml을 `f1tenth_gym_ros/maps/`에 넣음. 두 파일 이름(확장자 제외)이 같아야 함 (예: `my_track.png`, `my_track.yaml`)
2. `sim.yaml`에서 `map_path` 끝의 맵 이름만 바꿈. 확장자는 빼고, 이미지가 `.pgm`이면 `map_img_ext`도 같이 바꿈

```yaml
    map_path: '~/f1tenth_sim/f1tenth_gym_ros/maps/my_track'
    map_img_ext: '.png'
```

3. 다시 launch. 빌드 안 해도 반영되고, `colcon build`를 해도 상관없음

`~`는 홈 폴더. 저장소를 홈이 아닌 곳에 clone했거나 다른 폴더의 맵을 쓸 때는 그 경로로 바꿈.

### 다시 빌드

`sim.yaml`, 맵 말고 런치, RViz 설정, 브리지 코드를 고쳤다면 저장소 폴더에서 `colcon build`.

```bash
cd ~/f1tenth_sim
colcon build
```

`gym/f110_gym/cpp_backend.cpp`(C++ 코어)를 고쳤다면 저장소 폴더에서 `pip3 install -e ./gym`.

## 출처, 라이선스

[f1tenth/f1tenth_gym](https://github.com/f1tenth/f1tenth_gym), [f1tenth/f1tenth_gym_ros](https://github.com/f1tenth/f1tenth_gym_ros)의 물리, 라이다, 충돌 계산을 C++로 옮긴 [PARKasd/f1sim_C](https://github.com/PARKasd/f1sim_C)에서 기본 시뮬레이터 부분만 추린 버전. MIT 라이선스 ([LICENSE](LICENSE)).

```bibtex
@inproceedings{okelly2020f1tenth,
  title={F1TENTH: An Open-source Evaluation Environment for Continuous Control and Reinforcement Learning},
  author={O'Kelly, Matthew and Zheng, Hongrui and Karthik, Dhruv and Mangharam, Rahul},
  booktitle={NeurIPS 2019 Competition and Demonstration Track},
  pages={77--89},
  year={2020},
  organization={PMLR}
}
```
