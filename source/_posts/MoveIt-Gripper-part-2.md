---
title: MoveIt Gripper part 2
tags: [MoveIt, RViz]
categories: simulation 筆記
---

繼續 UR5e 機械手臂加裝 Robotiq 2F-85 夾爪的專案，來練習加工 MoveIt 的設定。

<!-- more -->

### 環境

- 作業系統 Ubuntu 24.04
- ROS2 Kilted
- Gazebo Ionic
- Universal Robots 驅動與模擬套件

### 背景知識

- SRDF 檔跟 Gazebo 的 SDF 檔不一樣
  - SRDF 是由 MoveIt 所提出的格式
  - 透過 MoveIt Setup Assistant 來產生 SRDF檔
- 為什麼 MoveIt 需要 SRDF
  - 相鄰連桿的碰撞幾何網格常有重疊，若不排除，碰撞檢查會一直回報碰撞，規劃會失敗。SRDF 事先停用某些碰撞檢查的 link 配對
  - 規劃動作前，MoveIt 必須先知道「這次要動哪幾個關節」以及「要讓哪個點到達目標」
  - 要讓哪個點到達目標？ 這個點就是鏈的 `tip_link`（末端連桿）
    - RViz 的 interactive marker 會出現在當前 group 的 `tip_link` 上
    - 手臂 group 的 `tip_link` 是 `tool0`，若以夾爪指尖做 `tip_link`，同一個目標點會讓手臂停在不同位置，差距約等於 `tool0` 到指尖的距離，也就是十幾公分

### 給機械手臂接上夾爪(Xacro 端、controller 端)

請見上一篇[筆記](https://annsonic.github.io/2026/11/22/MoveIt-Gripper/)

### 給機械手臂接上夾爪(MoveIt 端)

我命名這個專案叫 `ur5e_gripper_moveit`

- 建立專案
  - 不需要手動建立專案，等一下要操作 MoveIt Setup Assistant，它最後會產生 ROS 2 專案


- 搜尋並列出 xacro 檔案裡的 xacro 參數

  `arm_ws$ grep -nH '<xacro:arg' $(ros2 pkg prefix --share ur5e_gripper_description)/urdf/ur_gz.urdf.xacro`

  - `ur5e_gripper_description` 是在前一篇筆記製作的套件
  - 以我的例子，重要的 xacro 參數是 name=ur、ur_type=ur5e

- 啟動 MoveIt Setup Assistant

  - 我遇到 Setup Assistant 無法開啟視窗內嵌的 Rviz 的問題
    - Ubuntu 24.04 預設 Wayland 桌面，RViz 的 OGRE 渲染依賴 GLX（X11），ROS2 有設定用 X11，而 Setup Assistant(Qt) 預設跑在 Wayland，造成內嵌 RViz 視窗失敗
    - 解法：強制 Qt 使用 X11
    - 執行 `arm_ws$ QT_QPA_PLATFORM=xcb ros2 launch moveit_setup_assistant setup_assistant.launch.py`
  - 有沒有辦法啟動 Setup Assistant 時用命令列指定好 xacro 檔和 xacro 參數？我嘗試過 ROS2 remap 的方式，
  但是 remap 並不適用在這個情況
    - `arm_ws$ ros2 run moveit_setup_assistant moveit_setup_assistant --urdf $(ros2 pkg prefix --share ur5e_gripper_description)/urdf/ur_gz.urdf.xacro --ros-args --remap name:=ur --remap ur_type:=ur5e`
    - xacro 參數是 xacro 解析時的 mappings，不是 remap 所操作的 ROS 2參數

- [Setup Assistant 官方操作範例](https://moveit.picknik.ai/main/doc/examples/setup_assistant/setup_assistant_tutorial.html)

1. 選 Create New MoveIt Configuration Package，選 `ur_gz.urdf.xacro` 檔案路徑，輸入 xacro 參數 `name:=ur ur_type:=ur5e`，點擊 Load Files，等進度條 100%

  ![Select the Robot Model](01_load_urdf.png)

2. 視窗左側點選 Self-Collisions，中間視窗採預設值，點擊「Generate Collision Matrix」按鈕
  
  - 核取清單中被核取的項目是不計算碰撞
  - 保留程式配對的結果即可
     - 不過若 URDF 的 collision mesh 形狀太粗糙的話，才可能導致配對結果不準確

  ![Self-collision checking](02_collision_pairs.png)

3. 略過視窗左側的 Add Virtual Joints

  - Virtual Joints 用來描述「機器人底座相對世界怎麼放置」，通常 Parent Frame Name 是 `world`
  - 如果加了，需確認 `world` 這個 frame 在你的場景中存在；RViz 的 fixed frame 要設成 `world`，否則 RViz 會出現 TF 錯誤
  - UR5e 的 URDF 預設只有 `base_link`，沒有 `world` link，所以跟著不加

4. 視窗左側點選 Add Planning Groups

  - 按 Add Group，(Group Name: `ur_manipulator`, Kinematic Solver: `kdl_kinematics_plugin/KDLKinematicsPlugin`, Group Default Planner 留空, 按 Add Kinematic Chain，選 Base Link: `base_link`, Tip Link: `tool0`)
    - 沿用 UR5e 套件的 `ur_manipulator` 名稱
    - 手臂的末端是 `tool0`，不需要考慮手臂和夾爪的轉接層 `gripper_mount`
      - Planning group 的重點是「可動的自由度」。`tool0` 是手臂運動鏈末端;group 只需包含到 `tool0`，`tool0` 之後（`gripper_mount`）是固定轉接，不增加自由度
    - 手臂是線性連接，所以選 Add Kinematic Chain 來加入 link
  - 按 Add Group，(Group Name: `gripper`, Kinematic Solver: None, Group Default Planner 留空，按 Add Joints，選 `robotiq_85_left_knuckle_joint`)
    - 夾爪不需要計算反向運動學
    - 只放主動關節 `robotiq_85_left_knuckle_joint`
    - 夾爪是平行連桿機構（有分支與閉環），所以選 Add Joints

    ![設定 ur_manipulator 群組](04_setup_arm_group.png)
    ![Planning groups 設定完畢](04_setup_planning_groups.png)

5. 視窗左側點選 Add Robot Poses

  - 替 `ur_manipulator` 群組建立 3 個姿態，亦即照著 UR5e 套件(`ur_moveit_config/srdf/ur_macro.srdf.xacro`)既有的姿態
  - 替 `gripper` 群組建立 2 個姿態, `open` (`robotiq_85_left_knuckle_joint` = 0.0) 與 `close`  (`robotiq_85_left_knuckle_joint` = 0.8)
    - 依 URDF 的 joint limit = 0.8
    - 我遇到 Setup Assistant 介面滑桿面板的列高被壓縮的問題，似乎無解

    ![set ur_manipulator poses](05_arm_poses.png)
    ![set a gripper pose](05_gripper_pose.png)

6. 點選視窗左側的 Label End Effectors

  - Name `robotiq_gripper`，Group 選 `gripper`，Parent Link 選 `tool0`，Parent Group 選 `ur_manipulator`
    - 目的：
      - 讓 MoveIt 知道夾爪是附屬在手臂上的工具，而不是獨立機器人
      - 抓取物體時，決定「物體附著在哪個 link」
    - Name 是自訂識別名稱
    - parent link 選實體手臂的末端會比較方便計算座標系，所以不選手臂和夾爪的轉接層 `gripper_mount`

    ![set robotiq_gripper](06_label_end_effectors.png)

7. 略過視窗左側的 Add Passive Joints

8. 略過視窗左側的 ros2_control URDF Modification

9. 點選視窗左側的 ROS 2 Controllers

  - 按 Add Controller，Name: `scaled_joint_trajectory_controller`，Type: `joint_trajectory_controller/JointTrajectoryController`，按 Add Planning Group Joints，選 `ur_manipulator`
  - 按 Add Controller，Name: `robotiq_gripper_controller`，類型，Type: `parallel_gripper_action_controller/GripperActionController`，按 Add Planning Group Joints，選 `gripper`
  - 與上一篇[筆記](https://annsonic.github.io/2026/11/22/MoveIt-Gripper/)製作的 yaml 檔做比較
    - 上一篇筆記 `ur_controllers.yaml`（在 ur5e_gripper_description）：給 Gazebo 外掛的 ros2_control 用
    - Setup Assistant 產生 `config/ros2_controllers.yaml`，預設給 MoveIt 套件自己的 demo／fake hardware 用，註：也可供實機 ros2_control 使用

  - 註：MoveIt 教學文件的夾爪 `position_controllers/GripperActionController`，但是按照 [原版 ros2_robotiq_gripper 的 controller.yaml](https://github.com/PickNikRobotics/ros2_robotiq_gripper/blob/main/robotiq_description/config/robotiq_controllers.yaml)，ROS 2 Jazzy 版本之後，夾爪用的 controller 是 `parallel_gripper_action_controller/GripperActionController`


10. 點選視窗左側的 MoveIt Controllers

  - 目的
    - 產生 `config/moveit_controllers.yaml`，告訴 `move_group` 要把軌跡送到哪個 Gazebo 或實體機器的 controller／action
    - 注意：controller 名稱要跟 Step 9 填入的名稱對齊
  - 按 Add Controller，Name: `scaled_joint_trajectory_controller`，Type: `FollowJointTrajectory`，按 Add Planning Group Joints，選 `ur_manipulator`
  - 按 Add Controller，Name: `robotiq_gripper_controller`，類型，Type: `GripperCommand`，按 Add Planning Group Joints，選 `gripper`

  ![Setup controller for move_group](10_MoveIt_controllers.png)

11. 略過視窗左側的 Perception

  - 現在的學習階段沒有要模擬相機

12. 點選視窗左側的 Launch Files

  - 按照預設的，全選

    ![Generate launch files](12_launch_file_lists.png)

13. 點選視窗左側的 Add Author Information

  - 填入姓名和 email，一定要填寫，不然會導致 package.xml 缺少 maintainer 資訊，不可進行 colcon build

14. 點選視窗左側的 Generate Configuration Files

  - 選擇資料夾：在 ROS 2 workspace 的 src 資料夾，新增資料夾 (我命名為 ur5e_gripper_moveit)，點擊 open
  - 點擊 Generate Package，產生以下檔案

    ```
    ur5e_gripper_moveit
    ├── CMakeLists.txt
    ├── config
    │   ├── joint_limits.yaml
    │   ├── kinematics.yaml
    │   ├── moveit_controllers.yaml
    │   ├── moveit.rviz
    │   ├── pilz_cartesian_limits.yaml
    │   ├── ros2_controllers.yaml
    │   └── ur.srdf
    ├── launch
    │   ├── demo.launch.py
    │   ├── move_group.launch.py
    │   ├── moveit_rviz.launch.py
    │   ├── rsp.launch.py
    │   ├── setup_assistant.launch.py
    │   ├── spawn_controllers.launch.py
    │   ├── static_virtual_joint_tfs.launch.py
    │   └── warehouse_db.launch.py
    └── package.xml
    ```

    - 重要檔案：
      - `config/ur.srdf` planning group、姿態、碰撞矩陣，名稱 ur 是取自輸入的 xacro 檔的機器人名稱
      - `config/kinematics.yaml` IK
      - `config/joint_limits.yaml` 
      - `config/moveit_controllers.yaml` 讓 move_group 知道要把軌跡送到哪個 controller
      - `launch/move_group.launch.py` 啟動 move_group
      - `launch/moveit_rviz.launch.py` 啟動 RViz 的 MotionPlanning 介面

    ![generate the package](14_output_files.png)


- 編譯

  ```
  arm_ws$ colcon build --packages-select ur5e_gripper_moveit
  arm_ws$ source install/setup.bash
  ```

- 驗證

  執行 `arm_ws$ ros2 launch ur5e_gripper_moveit demo.launch.py`

  `demo.launch.py` 啟動 RViz(但不連接 Gazebo)，在 MotionPlanning 視窗可以切換 Planning Group，分別控制手臂和夾爪的關節移動。


下回待續：自行寫 launch 啟動 move_group + moveit_rviz 和 Gazebo。
