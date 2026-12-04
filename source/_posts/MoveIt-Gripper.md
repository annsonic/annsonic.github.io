---
title: MoveIt Gripper
date: 2026-11-22 16:45:11
tags: [MoveIt, RViz, Gazebo]
categories: simulation 筆記
---

AI 說 UR5e 機械手臂常見搭配 Robotiq 2F-85 夾爪，
Universal Robots 套件中的 UR5e 沒有安裝夾爪，
所以我們需要加工 SDF、control.yaml 和 xacro 檔案，
讓 RViz 和 Gazebo 顯示手臂裝上夾爪的樣子，
而下一篇筆記則是練習加工 MoveIt 的設定。

<!-- more -->

### 環境

- 作業系統 Ubuntu 24.04
- ROS2 Kilted
- Gazebo Ionic
- Universal Robots 驅動與模擬套件

### 資料夾規劃

```
arm_ws/src/ros2_robotiq_gripper/
├── robotiq_controllers
└── robotiq_description
    ├── config
    │   └── robotiq_controllers.yaml
    ├── launch
    │   ├── robotiq_control.launch.py
    │   └── view_gripper.launch.py
    ├── meshes
    ├── rviz
    │   └── view_urdf.rviz
    └── urdf
        ├── 2f_140.ros2_control.xacro
        ├── 2f_85.ros2_control.xacro
        ├── robotiq_2f_140_gripper.urdf.xacro
        ├── robotiq_2f_140_macro.urdf.xacro
        ├── robotiq_2f_140.xacro
        ├── robotiq_2f_85_gripper.urdf.xacro
        ├── robotiq_2f_85_macro.urdf.xacro
        └── ur_to_robotiq_adapter.urdf.xacro


arm_ws/src/ur5e_gripper_description/
├── CMakeLists.txt
├── config
│   └── ur_controllers.yaml
├── include
│   └── ur5e_gripper_description
├── launch
│   └── ur5e_gripper_sim.launch.py
├── package.xml
├── src
└── urdf
    ├── empty.sdf
    ├── ur_gz.ros2_control.xacro
    └── ur_gz.urdf.xacro
```

### 準備夾爪

- 複製夾爪專案

  官方版 `robotiq/robotiq-ros` 專案是取自 PickNik 版，不過 controllers action 型別是 `control_msgs/action/ParallelGripperCommand`，不是 ROS 官方的 `parallel_gripper_action_controller`，所以我選擇 PickNik 版專案。
  因為 xacro 內有多處 `package://robotiq_description/meshes/...` 語法來讀取夾爪的網格檔案，
  所以複製整個專案、避免破壞檔案路徑。
  
  執行 `arm_ws/src$ git clone https://github.com/PickNikRobotics/ros2_robotiq_gripper.git`

  這個專案當中的這兩個資料夾是我做模擬需要的：
  
    - robotiq_description
    - robotiq_controllers

- 下載和安裝夾爪套件

  ```
  $ cd ~/arm_ws

  arm_ws$ rosdep install --from-paths src/ros2_robotiq_gripper/robotiq_description src/ros2_robotiq_gripper/robotiq_controllers --ignore-src -r -y

  arm_ws$ colcon build --symlink-install --packages-select robotiq_description robotiq_controllers

  arm_ws$ source install/setup.bash
  ```

- 驗證夾爪套件
  - 用 joint_state_publisher_gui 拉滑桿，確認夾爪在 RViz 會開合。

    執行 `arm_ws$ ros2 launch robotiq_description view_gripper.launch.py`

    會出現 RViz 和滑桿小視窗。

    ![夾爪和滑桿小視窗](parameter.png)

  - MoveIt 可以控制夾爪（fake hardware，因為我沒有實體的夾爪）
  
    - 需要修改
      - `robotiq_description/launch/robotiq_control.launch.py`，將第 86 行 `use_fake_hardware:=false` 改成 `use_fake_hardware:=true`
      - 執行 `ros2 launch robotiq_description robotiq_control.launch.py` 遇到錯誤
        - [command interface 'robotiq_85_left_knuckle_joint/effort' is not available](https://github.com/PickNikRobotics/ros2_robotiq_gripper/issues/114) 錯誤
  
          目前的解法是註解 `robotiq_description/config/robotiq_controllers.yaml` 第 17、18 、21、22行
  
          ```
          # max_effort_interface: "robotiq_85_left_knuckle_joint/effort"
          # max_effort: 50.0   # TODO tune
          # max_velocity_interface: "robotiq_85_left_knuckle_joint/velocity"
          # max_velocity: 0.5    # TODO tune
          ```

    - 終端機 A 執行 `arm_ws$ ros2 launch robotiq_description robotiq_control.launch.py`
    - 終端機 B 執行 `arm_ws$ ros2 run rviz2 rviz2`
      - 設定 RViz
        - 左上 Global Options 的 Fixed Frame 要選 world
        - 按 Add，選上方的 By display type 分頁
        - 選 RobotModel，按 OK
        - 在左側 Displays 面板展開 RobotModel，找到 Description Source 和 Description Topic
        - 把 Description Source 設成 Topic
        - 把 Description Topic 設成 /robot_description。如果下拉選單是空的,直接手動輸入。
        - 展開 Description Topic 底下的選項，把 Durability Policy 設成 Transient Local。

        ![RViz setting](for_testing_moveit.png)

    - 終端機 C 執行
      - `arm_ws$ ros2 topic echo /joint_states --once --field position`
        - 印出夾爪的姿勢 `array('d', [0.0, 0.0, 0.0, 0.0, 0.0, 0.0])`
        - 六個值＝六個關節，主動關節只有 robotiq_85_left_knuckle_joint，其餘 5 個是被動關節
      - `arm_ws$ ros2 action send_goal /robotiq_gripper_controller/gripper_cmd control_msgs/action/ParallelGripperCommand "{command: {name: ['robotiq_85_left_knuckle_joint'], position: [0.7929]}}"` 夾爪閉合

        終端機印出
    
        ```
        Waiting for an action server to become available...
        Sending goal:
             command:
          header:
            stamp:
              sec: 0
              nanosec: 0
            frame_id: ''
          name:
          - robotiq_85_left_knuckle_joint
          position:
          - 0.7929
          velocity: []
          effort: []
        
        Goal accepted with ID: fc688d4b228e41539646939cc897bf12
        
        
        Result:
            state:
          header:
            stamp:
              sec: 0
              nanosec: 0
            frame_id: ''
          name: []
          position:
          - 0.025000000000000015
          velocity: []
          effort:
          - 0.0
        stalled: true
        reached_goal: false
        
        Goal finished with status: SUCCEEDED
        ```

        同時在 RViz 會看到夾爪閉合。
      
      - 夾爪靜止後，再次 `arm_ws$ ros2 topic echo /joint_states --once --field position` 
        - 印出夾爪的姿勢 `array('d', [-0.7929, 0.7929, 0.7929, 0.7929, -0.7929, -0.7929])`，是剛才 send_goal 目標位置
        - joint_states 等於 send_goal 目標只在 fake hardware(沒有摩擦力) 下成立，不適用於真機


### 給機械手臂接上夾爪(Xacro 端、controller 端)

- 建立專案

  我命名這個專案叫 ur5e_gripper_description

  ```
  arm_ws/src$ ros2 pkg create --build-type ament_cmake ur5e_gripper_description
  arm_ws/src$ mkdir -p ur5e_gripper_description/{urdf,config,launch}
  ```

- `CMakeLists.txt` 加上 

  `install(DIRECTORY urdf config launch DESTINATION share/${PROJECT_NAME})`

- `package.xml` 加上

  ```
  <exec_depend>ur_description</exec_depend>
  <exec_depend>robotiq_description</exec_depend>
  <exec_depend>xacro</exec_depend>
  <exec_depend>ur_simulation_gz</exec_depend>
  ```

- 寫 `urdf/ur_gz.urdf.xacro`

  - 複製 `/opt/ros/kilted/share/ur_simulation_gz/urdf/` 資料夾到 `ur5e_gripper_description/urdf`
  - 在 `<xacro:include filename="$(find ur_simulation_gz)/urdf/ur_gz.ros2_control.xacro" />` 後面新增

    ```
    <xacro:include filename="$(find robotiq_description)/urdf/robotiq_2f_85_macro.urdf.xacro"/>
    <xacro:include filename="$(find robotiq_description)/urdf/ur_to_robotiq_adapter.urdf.xacro"/>
    ```
  - 在 `</xacro:ur_robot>` 後面新增

    ```
    <xacro:ur_to_robotiq prefix="" parent="$(arg tf_prefix)tool0" child="gripper_mount"/>
    <xacro:robotiq_gripper name="RobotiqGripper" prefix="" parent="gripper_mount"
      sim_gazebo="$(arg sim_gazebo)" use_fake_hardware="$(arg use_fake_hardware)">
      <origin xyz="0 0 0" rpy="0 0 0"/>
    </xacro:robotiq_gripper>
    ```

    - xacro `ur_to_robotiq` (轉接層)是利用[夾爪端](https://github.com/PickNikRobotics/ros2_robotiq_gripper/blob/main/robotiq_description/urdf/ur_to_robotiq_adapter.urdf.xacro) 宣告的 parent 和 child 變數
      - parent 是根據[手臂端 xacro](https://github.com/UniversalRobots/Universal_Robots_ROS2_Description/blob/rolling/urdf/ur_macro.xacro) 宣告的 `tool0`
      - child 名稱 `gripper_mount`，這是我自己的命名，下一步連接夾爪要引用同一個名字 `gripper_mount`
      - `<joint name="${prefix}ur_to_robotiq_joint" type="fixed">` 這一行已經宣告用 fixed 型態關節來連接手臂
    - xacro `robotiq_gripper` 是對應[夾爪端 xacro](https://github.com/PickNikRobotics/ros2_robotiq_gripper/blob/main/robotiq_description/urdf/robotiq_2f_85_macro.urdf.xacro) 宣告的 parent 變數，`<joint name="${prefix}robotiq_85_base_joint" type="fixed">` 這一行已經宣告用 fixed 型態關節來連接夾爪

  - 檢查 xacro 語法

    ```
    arm_ws$ colcon build --packages-select ur5e_gripper_description

    arm_ws$ source install/setup.bash

    arm_ws$ xacro $(ros2 pkg prefix ur5e_gripper_description)/share/ur5e_gripper_description/urdf/ur_gz.urdf.xacro ur_type:=ur5e name:=ur > /tmp/t.urdf

    arm_ws$ check_urdf /tmp/t.urdf
    ```

- 寫 `config/ur_controllers.yaml`

  - 複製 `/opt/ros/kilted/share/ur_simulation_gz/config/ur_controllers.yaml`
  - 擷取 Robotiq 的設定，加到 `config/ur_controllers.yaml` 裡，最後的完整檔案內容：

    ```
    controller_manager:
      ros__parameters:
        update_rate: 500  # Hz

        joint_state_broadcaster:
          type: joint_state_broadcaster/JointStateBroadcaster

        io_and_status_controller:
          type: ur_controllers/GPIOController

        speed_scaling_state_broadcaster:
          type: ur_controllers/SpeedScalingStateBroadcaster

        joint_trajectory_controller:
          type: joint_trajectory_controller/JointTrajectoryController

        scaled_joint_trajectory_controller:
          type: ur_controllers/ScaledJointTrajectoryController

        forward_velocity_controller:
          type: velocity_controllers/JointGroupVelocityController

        forward_position_controller:
          type: position_controllers/JointGroupPositionController
        
        # 夾爪
        robotiq_gripper_controller:
          type: parallel_gripper_action_controller/GripperActionController


    speed_scaling_state_broadcaster:
      ros__parameters:
        state_publish_rate: 100.0

    joint_trajectory_controller:
      ros__parameters:
        joints:
          - shoulder_pan_joint
          - shoulder_lift_joint
          - elbow_joint
          - wrist_1_joint
          - wrist_2_joint
          - wrist_3_joint
        command_interfaces:
          - position
        state_interfaces:
          - position
          - velocity
        state_publish_rate: 100.0
        action_monitor_rate: 20.0
        allow_partial_joints_goal: false
        constraints:
          stopped_velocity_tolerance: 0.2
          goal_time: 0.0
          shoulder_pan_joint: { trajectory: 0.2, goal: 0.1 }
          shoulder_lift_joint: { trajectory: 0.2, goal: 0.1 }
          elbow_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_1_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_2_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_3_joint: { trajectory: 0.2, goal: 0.1 }


    scaled_joint_trajectory_controller:
      ros__parameters:
        joints:
          - shoulder_pan_joint
          - shoulder_lift_joint
          - elbow_joint
          - wrist_1_joint
          - wrist_2_joint
          - wrist_3_joint
        command_interfaces:
          - position
        state_interfaces:
          - position
          - velocity
        speed_scaling_interface_name: ""
        state_publish_rate: 100.0
        action_monitor_rate: 20.0
        allow_partial_joints_goal: false
        constraints:
          stopped_velocity_tolerance: 0.2
          goal_time: 0.0
          shoulder_pan_joint: { trajectory: 0.2, goal: 0.1 }
          shoulder_lift_joint: { trajectory: 0.2, goal: 0.1 }
          elbow_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_1_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_2_joint: { trajectory: 0.2, goal: 0.1 }
          wrist_3_joint: { trajectory: 0.2, goal: 0.1 }

    forward_velocity_controller:
      ros__parameters:
        joints:
          - shoulder_pan_joint
          - shoulder_lift_joint
          - elbow_joint
          - wrist_1_joint
          - wrist_2_joint
          - wrist_3_joint
        interface_name: velocity

    forward_position_controller:
      ros__parameters:
        joints:
          - shoulder_pan_joint
          - shoulder_lift_joint
          - elbow_joint
          - wrist_1_joint
          - wrist_2_joint
          - wrist_3_joint

    robotiq_gripper_controller:
      ros__parameters:
        joint: robotiq_85_left_knuckle_joint

        # # Enable effort control (replacement for use_effort_interface)
        # max_effort_interface: "robotiq_85_left_knuckle_joint/effort"
        # max_effort: 50.0   # TODO tune

        # # Enable velocity/speed control (replacement for use_speed_interface)
        # max_velocity_interface: "robotiq_85_left_knuckle_joint/velocity"
        # max_velocity: 0.5    # TODO tune

        # Optional (recommended)
        state_interfaces: ["position", "velocity"]
        allow_stalling: true
        stall_timeout: 0.05
        goal_tolerance: 0.02
    ```

    - 同一個 YAML 檔裡 controller_manager 只能出現一次（重複鍵會被後者覆蓋）

- 指定 Gazebo 的物理引擎

  - 解決錯誤訊息 `[error] [Physics.cc:1926] Attempting to create a mimic constraint for joint [robotiq_85_left_inner_knuckle_joint] but the chosen physics engine does not support mimic constraints, so no constraint will be created.`
    - `robotiq_85_left_inner_knuckle_joint` 關節在 URDF 裡用 `<mimic>` 跟著主關節 `robotiq_85_left_knuckle_joint` 連動
    - 用[官方 SDF（world 檔）](https://github.com/gazebosim/gz-sim/blob/main/examples/worlds/empty.sdf) 來做修改，
      找到 plugin `gz-sim-physics-system` 這一段落，指定使用 `gz-physics-bullet-featherstone-plugin` 物理引擎
      
      ```
      <plugin
        filename="gz-sim-physics-system"
        name="gz::sim::systems::Physics">
        <engine>
          <filename>gz-physics-bullet-featherstone-plugin</filename>
        </engine>
      </plugin>
      ```

- 寫 `ur5e_gripper_sim.launch.py`，來開啟 Rviz 和 Gazebo 來觀看 UR5e 手臂接上夾爪的模樣

  ```
  import os

  from ament_index_python.packages import get_package_prefix
  from launch import LaunchDescription
  from launch.actions import IncludeLaunchDescription, SetEnvironmentVariable
  from launch.launch_description_sources import PythonLaunchDescriptionSource
  from launch.substitutions import PathJoinSubstitution
  from launch_ros.actions import Node
  from launch_ros.substitutions import FindPackageShare


  def generate_launch_description():
      pkg = FindPackageShare("ur5e_gripper_description")

      # Let the gazebo can find the mesh of the gripper
      robotiq_share = os.path.join(get_package_prefix("robotiq_description"), "share")
      ur_share = os.path.join(get_package_prefix("ur_description"), "share")
      set_gz_path = SetEnvironmentVariable(
          "GZ_SIM_RESOURCE_PATH",
          robotiq_share
          + ":"
          + ur_share
          + ":"
          + os.environ.get("GZ_SIM_RESOURCE_PATH", ""),
      )

      sim = IncludeLaunchDescription(
          PythonLaunchDescriptionSource(
              PathJoinSubstitution(
                  [
                      FindPackageShare("ur_simulation_gz"),
                      "launch",
                      "ur_sim_control.launch.py",
                  ]
              )
          ),
          launch_arguments={
              "ur_type": "ur5e",
              "description_file": PathJoinSubstitution([pkg, "urdf", "ur_gz.urdf.xacro"]),
              "controllers_file": PathJoinSubstitution(
                  [pkg, "config", "ur_controllers.yaml"]
              ),
              "launch_rviz": "true",
              "world_file": PathJoinSubstitution([pkg, "urdf", "empty.sdf"]),
          }.items(),
      )

      gripper_spawner = Node(
          package="controller_manager",
          executable="spawner",
          arguments=[
              "robotiq_gripper_controller",
              "--controller-manager",
              "/controller_manager",
          ],
      )

      return LaunchDescription([set_gz_path, sim, gripper_spawner])

  ```

  - 夾爪URDF 裡的 mesh 路徑是 `model://robotiq_description/meshes/...`，Gazebo 靠 `GZ_SIM_RESOURCE_PATH` 去找 `model://` 實際路徑
    - 將 `robotiq_description` 與 `ur_description` 各自的 share 目錄加入 `GZ_SIM_RESOURCE_PATH`，讓 `model://<套件名>/meshes/...` 能解析到 `<share>/<套件名>/meshes/...` 路徑
    - 注意 set_gz_path 要放在 sim 前面
      - 設定環境變數之後啟動的所有 action／process 程序都會繼承此環境變數
    - Linux 上，路徑清單用冒號分隔
  - 我引用 `ur_simulation_gz` 的 `ur_sim_control.launch.py`，並用它宣告好的 `description_file`、`controllers_file`、`world_file` 三個參數，換成我的 xacro、yaml、sdf
  - UR 官方 launch 只 spawn 它自己認得的：joint_state_broadcaster、手臂 controller 等，不認識我加入的夾爪 controller `robotiq_gripper_controller`
    - 所以需要建立 `gripper_spawner`
    - 不然 `/robotiq_gripper_controller/gripper_cmd` action server 不存在

- 編譯

  ```
  arm_ws$ colcon build --packages-select ur5e_gripper_description
  arm_ws$ source install/setup.bash
  arm_ws$ ros2 launch ur5e_gripper_description ur5e_gripper_sim.launch.py
  ```

  會看到 RViz 和 Gazebo 啟動，兩個視窗都呈現裝上夾爪的機械手臂。

  ![UR5e with Robotiq 2F-85](arm_with_gripper.png)

下回待續：給機械手臂接上夾爪(MoveIt 端)的設定。
