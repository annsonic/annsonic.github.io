---
title: MoveIt Gripper part 3
date: 2026-12-20 16:35:13
tags: [MoveIt, RViz, Gazebo]
categories: simulation 筆記
---

繼續 UR5e 手臂加裝夾爪的練習，這篇筆記目標是寫一個整合的 launch.py。

<!-- more -->

### 環境

- 作業系統 Ubuntu 24.04
- ROS2 Kilted
- Gazebo Ionic
- Universal Robots 驅動與模擬套件

### 架構

三層 launch.py

- ur5e_gripper_bringup/bringup.launch.py >> 整合
  - 啟動 move_group 節點
  - 啟動 RViz 節點（含 MotionPlanning 介面）
  - ur5e_gripper_description/ur5e_gripper_sim.launch.py  >> 啟動 Gazebo (UR5e + gripper)
    - ur_simulation_gz 套件的 ur_sim_control.launch.py  >> 啟動 Gazebo (UR5e)


資料夾結構(重點檔案)

```
arm_ws/src/ros2_robotiq_gripper/
└── robotiq_description
    └── urdf
        ├── 2f_85.ros2_control.xacro
        ├── robotiq_2f_85_gripper.urdf.xacro
        ├── robotiq_2f_85_macro.urdf.xacro
        └── ur_to_robotiq_adapter.urdf.xacro

arm_ws/src/ur5e_gripper_description/
├── launch
│   └── ur5e_gripper_sim.launch.py
└── urdf
    ├── empty.sdf
    ├── ur_gz.ros2_control.xacro
    └── ur_gz.urdf.xacro


arm_ws/src/ur5e_gripper_moveit
└── config
    ├── initial_positions.yaml
    ├── moveit_controllers.yaml
    ├── ros2_controllers.yaml
    ├── ur.ros2_control.xacro
    ├── ur.srdf
    └── ur.urdf.xacro

arm_ws/src/ur5e_gripper_bringup
└── launch
    └── bringup.launch.py
```



### 給機械手臂接上夾爪(整合 Gazebo 和 MoveIt 的 launch.py)

- 關閉 `ur5e_gripper_description/ur5e_gripper_sim.launch.py` 的 RViz 視窗

  因為 MoveIt 端的 launch.py 才有做 RViz 的 MoveIt 外掛，而 Gazebo 端(`ur5e_gripper_description`) launch.py 開啟的 RViz 沒有 MoveIt 外掛，所以給它加上參數設定開關 RViz。

  - `ur5e_gripper_description/ur5e_gripper_sim.launch.py` 底層呼叫的 `/ur_simulation_gz/launch/ur_sim_control.launch.py`[官方檔案](https://github.com/UniversalRobots/Universal_Robots_ROS2_GZ_Simulation/blob/ros2/ur_simulation_gz/launch/ur_sim_control.launch.py) 已經提供 `launch_rviz = LaunchConfiguration("launch_rviz")` 變數
  - 修改 `ur5e_gripper_description/ur5e_gripper_sim.launch.py` 內改成 "launch_rviz": "false"

    加上

    ```
        launch_rviz = DeclareLaunchArgument(
            "launch_rviz", default_value="true", description="Launch UR's default RViz"
        )
    ```

    擴充 `launch_arguments`

    ```
            launch_arguments={
                "ur_type": "ur5e",
                "description_file": PathJoinSubstitution([pkg, "urdf", "ur_gz.urdf.xacro"]),
                "controllers_file": PathJoinSubstitution(
                    [pkg, "config", "ur_controllers.yaml"]
                ),
                "launch_rviz": LaunchConfiguration("launch_rviz"),
                "world_file": PathJoinSubstitution([pkg, "urdf", "empty.sdf"]),
            }.items(),
    ```

    最後 `return LaunchDescription([launch_rviz, set_gz_path, sim, gripper_spawner])`

  - 編譯

    ```
    arm_ws$ colcon build --packages-select ur5e_gripper_description
    arm_ws$ source install/setup.bash
    ```

  - 檢查

    `arm_ws$ ros2 launch ur5e_gripper_description ur5e_gripper_sim.launch.py`

    會看到 RViz 和 Gazebo 啟動，兩個視窗都呈現裝上夾爪的機械手臂。

- 補上 MoveIt AddTimeOptimalParameterization（TOTG）需要的關節限制設定
  - 編輯 `ur5e_gripper_moveit/config/joint_limits.yaml`

    - 把每個關節的 `has_acceleration_limits: false` 改成 `has_acceleration_limits: true`
    - UR5e 的關節按照[官方](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver/blob/main/ur_moveit_config/config/joint_limits.yaml) 設定為 `max_acceleration: 5.0`
    - Robotiq 2F-85 夾爪沒有公開 max_acceleration 值，我就自己決定囉，`robotiq_85_left_knuckle_joint` 的 `max_acceleration: 0.25`
  
  - 編譯

    ```
    arm_ws$ colcon build --packages-select ur5e_gripper_moveit
    arm_ws$ source install/setup.bash
    ```

- 訂正 MoveIt 端的夾爪 controller，採用 ParallelGripperCommand
  - 編輯 `ur5e_gripper_moveit/config/moveit_controllers.yaml`

    ```
      robotiq_gripper_controller:
        type: ParallelGripperCommand
        joints:
          - robotiq_85_left_knuckle_joint
        action_ns: gripper_cmd
        default: true
    ```

    印象中當時 MoveIt Setup Assistant 的 Step 10. MoveIt Controllers 選項是照著教學文件選了 GripperCommand，但是實測才發現原來要對應 `ur5e_gripper_description/config/ur_controllers.yaml` (亦即原作 `robotiq_description/config/robotiq_controllers.yaml`) 設定的 

    ```
      robotiq_gripper_controller:
        type: parallel_gripper_action_controller/GripperActionController
    ```

  - 編譯

    ```
    arm_ws$ colcon build --packages-select ur5e_gripper_moveit
    arm_ws$ source install/setup.bash
    ```

- 建立專案

  我命名這個專案叫 `ur5e_gripper_bringup`

  ```
  arm_ws/src$ ros2 pkg create --build-type ament_cmake ur5e_gripper_bringup
  arm_ws/src$ mkdir -p ur5e_gripper_bringup/launch
  ```

- 撰寫 `ur5e_gripper_bringup/launch/bringup.launch.py`

```
import os

from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription, TimerAction
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare
from moveit_configs_utils import MoveItConfigsBuilder


def generate_launch_description():
    desc = FindPackageShare("ur5e_gripper_description").find("ur5e_gripper_description")
    cfg = (
        MoveItConfigsBuilder("ur", package_name="ur5e_gripper_moveit")
        .robot_description(
            file_path=os.path.join(desc, "urdf", "ur_gz.urdf.xacro"),
            mappings={"ur_type": "ur5e", "name": "ur"},
        )
        .to_moveit_configs()
    )

    sim_time = {"use_sim_time": True}

    move_group = Node(
        package="moveit_ros_move_group",
        executable="move_group",
        output="screen",
        parameters=[cfg.to_dict(), sim_time],
    )

    rviz = Node(
        package="rviz2",
        executable="rviz2",
        arguments=[
            "-d",
            os.path.join(
                FindPackageShare("ur5e_gripper_moveit").find("ur5e_gripper_moveit"),
                "config",
                "moveit.rviz",
            ),
        ],
        output="log",
        parameters=[
            cfg.robot_description,
            cfg.robot_description_semantic,
            cfg.robot_description_kinematics,
            cfg.planning_pipelines,
            cfg.joint_limits,
            sim_time,
        ],
    )

    sim = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(desc, "launch", "ur5e_gripper_sim.launch.py")
        ),
        launch_arguments={"launch_rviz": "false"}.items(),
    )

    return LaunchDescription(
        [
            sim,
            TimerAction(period=10.0, actions=[move_group, rviz]),
        ]
    )
```

  - `TimerAction` 用來在經過指定秒數後延遲執行一組 launch action，避免模型還沒生成、控制器還沒就緒，move_group 卻已經啟動而報錯
    - 10 秒鐘是個經驗值
  - move_group 預設用系統時間，需要設定 `use_sim_time=True` 來採用 Gazebo 的時鐘、才能同步模擬
    - MoveIt Setup Assistant 提供的 `generate_move_group_launch` 和 `generate_moveit_rviz_launch` 不接受額外參數，我採取的做法是自己建立節點，設定 parameters

- 修改 `ur5e_gripper_bringup/package.xml`

  ```
    <exec_depend>ur5e_gripper_description</exec_depend>
    <exec_depend>ur5e_gripper_moveit</exec_depend>
  ```

  只需要填寫直接引入的套件，不需要填寫這些套件的相依套件。

- 修改 `ur5e_gripper_bringup/CMakeLists.txt`

  加入

  ```
  install(
    DIRECTORY launch 
    DESTINATION share/${PROJECT_NAME}
  )
  ```

- 編譯

  ```
  arm_ws$ colcon build --packages-select ur5e_gripper_bringup
  arm_ws$ source install/setup.bash
  arm_ws$ ros2 launch ur5e_gripper_bringup bringup.launch.py
  ```

- 測試

  在 RViz 的 MotionPlanning 面板選 Planning 分頁，切換 group，分別指定起始和終點姿勢，然後點擊 Plan 和 Execute，確認手臂和夾爪的路徑都可以被規劃，看到 Gazebo 和 MoveIt 裡的模型同步動作。

  ![Sync path planning](planning.png "gripper path can be planned")

### 探討錯誤訊息

了解一下這些錯誤訊息的原因，嘗試訂正。

1. 錯誤訊息：`move_group segfaults on SIGINT`

    觸發問題的動作：執行[我做的 ur5e_gripper_moveit](https://annsonic.github.io/2026/12/04/MoveIt-Gripper-part-2/) 的 demo.launch.py，然後 ctrl + C 停止 launch.py 會報錯，看來要等 MoveIt 官方修訂程式，在我做這篇練習的時候(2026 年 12 月)的 ROS 2 Kilted 版本尚未修正問題[PR](https://github.com/moveit/moveit2/pull/3996)

2. 錯誤訊息：`at least one joint is out of limits`

    觸發問題的動作：執行 `bringup.launch.py`，Gazebo 啟動時會看到類似以下這樣的 `at least one joint is out of limits` 錯誤，但是不是特定關節發生此問題，有點像隨機挑幾個關節來發作

    ```
    [gazebo-5] [ERROR] [1797759433.950107201] [gz_ros_control]: Command of at least one joint is out of limits (throttled log). Joint: 'wrist_1_joint', (actual: [Joint: 'wrist_1_joint', position: -1.623433, velocity: 2.970103, effort: -1.108300], command: [Joint: 'wrist_1_joint', position: -1.570000], limited: [Joint: 'wrist_1_joint', position: -1.592017]) with desired period : 0.010000 sec.
    ```

    原因：

      - 初始 pose/角度不一致 ，造成 Controller 剛啟動（activate）那一刻的「假跳動」
      -  Gazebo 裡的手臂在 spawn 後、在控制器啟動前，沒有任何控制器穩住手臂，關節因重力或夾爪重量拉動而飄移

    - 關節初始角度的設定

      原來官方 xacro 有宣告，例如：

      - `ur_simulation_gz/urdf/ur_gz.ros2_control.xacro`

        `initial_positions:=${dict(shoulder_pan_joint=0.0,shoulder_lift_joint=-1.57,elbow_joint=0.0,wrist_1_joint=-1.57,wrist_2_joint=0.0,wrist_3_joint=0.0)}`

      - `ur_description/urdf/inc/ur_joint_control.xacro`

        `initial_positions:=${dict(shoulder_pan_joint=0.0,shoulder_lift_joint=-1.57,elbow_joint=0.0,wrist_1_joint=-1.57,wrist_2_joint=0.0,wrist_3_joint=0.0)}`

      - MoveIt Setup Assistant 產生的 `ur5e_gripper_moveit` 套件也有 `config/initial_positions.yaml`，專門給 `ur5e_gripper_moveit` 的 `demo.launch.py` 使用

        ```
        initial_positions:
          elbow_joint: 0
          robotiq_85_left_knuckle_joint: 0
          shoulder_lift_joint: 0
          shoulder_pan_joint: 0
          wrist_1_joint: 0
          wrist_2_joint: 0
          wrist_3_joint: 0
        ```

      給 `ur5e_gripper_bringup` 專案設定關節的初始值

      - 方案一：啟動 ros_gz 節點時，用 `-J` 參數傳入關節的初始角度，例如

        ```
        arguments=[
            '-name', 'ur',
            '-topic', 'robot_description',
            '-J', 'shoulder_lift_joint', '-1.4',
            '-J', 'elbow_joint', '2.2',
            '-J', 'wrist_1_joint', '-2.37',
            '-J', 'wrist_2_joint', '-1.57',
        ],
        ```

        但是這是舊版 Gazebo Classic ros_gz_sim create 的語法，我是用 Gazebo Ionic 版本所以不可行。

      - 方案二：URDF 的 `<ros2_control>` 標籤內指定初始值
        - 新增 `ur5e_gripper_description/config/initial_positions.yaml` 檔案

          ```
            elbow_joint: 0
            shoulder_lift_joint: -1.57
            shoulder_pan_joint: 0
            wrist_1_joint: -1.57
            wrist_2_joint: 0
            wrist_3_joint: 0
          ```

        - 編輯 `ur5e_gripper_description/urdf/ur_gz.urdf.xacro`

          加上新的變數

          ```
          <xacro:arg name="ur_initial_positions_file" default="$(find ur5e_gripper_description)/config/initial_positions.yaml"/>
          <xacro:arg name="gripper_initial_position" default="0.7929"/>
          ```

          擴充 `xacro:robotiq_gripper` 的設定

          ```
          <xacro:robotiq_gripper name="RobotiqGripper" prefix="" parent="gripper_mount"
  sim_gazebo="true" use_fake_hardware="false" gripper_closed_position="$(arg gripper_initial_position)">
          ```

          以及擴充 `ur_ros2_control` 的設定

          ```
            <xacro:ur_ros2_control
              name="$(arg name)"
              tf_prefix="$(arg tf_prefix)"
              transmission_hw_interface="$(arg transmission_hw_interface)"
              initial_positions="${xacro.load_yaml('$(arg ur_initial_positions_file)')}"
            />
          ```

          - `arg name="ur_initial_positions_file"` 是刻意跟 `ur5e_gripper_moveit/config/ur.urdf.xacro` 的 `<xacro:ur_ros2_control name="FakeSystem" initial_positions_file="$(arg initial_positions_file)"/>` 變數 `initial_positions_file` 不同名稱，避免兩者衝突
        
          - robotiq_85_left_knuckle_joint 因為在 `robotiq_description/urdf/2f_85.ros2_control.xacro` 是寫死的，所以不列入 `initial_positions.yaml` 檔案裡，借用既有的 `gripper_closed_position` 變數來設定初始值

        - 擴充 `ur5e_gripper_bringup/launch/bringup.launch.py` 的 mapping

          `mappings={"ur_type": "ur5e", "name": "ur", "gripper_initial_position": "0.0"},`

        - 編譯
        
          ```
          arm_ws$ colcon build --packages-select ur5e_gripper_description ur5e_gripper_bringup
          arm_ws$ source install/setup.bash
          ```
        
        - 檢查 xacro 有成功讀取 `ur5e_gripper_description/config/initial_positions.yaml` 檔案

        `arm_ws$ xacro $(ros2 pkg prefix --share ur5e_gripper_description)/urdf/ur_gz.urdf.xacro ur_type:=ur5e name:=ur | grep -B2 -A2 initial_value`

        每個關節的 `<param name="initial_value">` 應該要等於 yaml 的值。


    我嘗試過用幾組組初始值，但是不能解決問題，所以推測是在 controller 啟動前受到夾爪重量拉動而飄移，如果之後的 log 沒有重複出現此問題，就忽略這個訊息囉。

3. 錯誤訊息 `Invalid Trajectory: start point deviates from current`

    完整錯誤訊息

    ```
    [rviz2-9] [INFO] [1798271997.976793646] [moveit_3119688099.moveit.ros.move_group_interface]: Execute request accepted [move_group-8] [ERROR] [1798271997.993450488] [move_group.moveit.moveit.ros.trajectory_execution_manager]: Invalid Trajectory: start point deviates from current robot state more than 0.01 at joint 'robotiq_85_left_knuckle_joint'. [move_group-8] Enable DEBUG for detailed state info. [move_group-8] [INFO] [1798271997.993804533] [move_group.moveit.moveit.ros.move_group.clear_octomap_service]: Execution completed: ABORTED
    ```

    因為指定的起點姿勢和實際位置兩者差超過 0.01 rad（allowed_start_tolerance 預設值）。MoveIt 為了安全拒絕執行。

    解法：Start State 設成 `<current>`、而非指定的姿勢

4. 錯誤訊息：`at least one joint is out of limits` 發生在夾爪動作的過程中

    完整訊息：

    ```
    [gazebo-5] [INFO] [1798273452.352740485] [robotiq_gripper_controller]: Received & accepted new action goal [gazebo-5] [ERROR] [1798273452.384144724] [gz_ros_control]: Command of at least one joint is out of limits (throttled log). Joint: 'robotiq_85_left_knuckle_joint', (actual: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.169855, velocity: -0.000006], command: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.799906], limited: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.174854]) with desired period : 0.010000 sec. [gazebo-5] [ERROR] [1798273453.407347799] [gz_ros_control]: Command of at least one joint is out of limits (throttled log). Joint: 'robotiq_85_left_knuckle_joint', (actual: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.265683, velocity: 0.358085], command: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.799906], limited: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.339854]) with desired period : 0.010000 sec. [gazebo-5] [ERROR] [1798273454.415721668] [gz_ros_control]: Command of at least one joint is out of limits (throttled log). Joint: 'robotiq_85_left_knuckle_joint', (actual: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.383724, velocity: 0.357069], command: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.799906], limited: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.504854]) with desired period : 0.010000 sec. [gazebo-5] [ERROR] [1798273455.427402834] [gz_ros_control]: Command of at least one joint is out of limits (throttled log). Joint: 'robotiq_85_left_knuckle_joint', (actual: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.501199, velocity: 0.354713], command: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.799906], limited: [Joint: 'robotiq_85_left_knuckle_joint', position: 0.669854]) with desired period : 0.010000 sec. [move_group-8] [INFO] [1798273457.911987994] [move_group.moveit.moveit.ros.trajectory_execution_manager]: Completed trajectory execution with status SUCCEEDED ...
    ```

    - `robotiq_gripper_controller` 是 action 型 controller，不像手臂有軌跡，它直接把目標 command: 0.799906 當成位置指令一次送出，相當於一秒要從 0 移動到 0.799906 rad，因此超出 URDF 宣告的關節速度限制
    - 不用處理此問題，夾爪最後 SUCCEEDED
