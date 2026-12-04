---
title: MoveIt Gripper part 2
tags:
---


### 給機械手臂接上夾爪(MoveIt 端)

MoveIt 需要 SRDF
  - URDF 裡相鄰連桿（例如指節和底座）的網格本來就會重疊。碰撞檢查會一直回報碰撞，規劃會失敗。SRDF 用事先計算好的碰撞對（通常由 Setup Assistant 產生）排除這些情況。
  - IK 需要知道「要讓哪個連桿到達目標姿態」。是 tool0？還是夾爪指尖？這會讓目標位置差上十幾公分。group 宣告時用 tip_link 指定，例如 tool0 或 gripper_mount
    - 手臂是 base_link 到 tool0 這條鏈，夾爪另外是一個 group
    - GUI：切換 group，interactive marker 會跳到那個 group 的 tip link
    - MoveIt 只會移動 group 裡的關節，其他保持不動
我命名這個專案叫 ur5e_gripper_moveit_config

- 建立專案

```
arm_ws/src$ ros2 pkg create --build-type ament_cmake ur5e_gripper_moveit_config
arm_ws/src$ mkdir -p ur5e_gripper_moveit_config/{config,srdf,launch}
```

- 複製 `/opt/ros/kilted/share/ur_moveit_config/srdf` 資料夾

- 複製 `/opt/ros/kilted/share/ur_moveit_config/config` 資料夾

- 編輯 SRDF
  - 在 ur_macro.srdf.xacro 的 macro 呼叫之後加入

```
<group name="gripper">
  <joint name="robotiq_85_left_knuckle_joint"/>
</group>
<group_state name="open" group="gripper">
  <joint name="robotiq_85_left_knuckle_joint" value="0.0"/>
</group_state>
<group_state name="close" group="gripper">
  <joint name="robotiq_85_left_knuckle_joint" value="0.7929"/>
</group_state>
<end_effector name="gripper_ee" parent_link="tool0" group="gripper" parent_group="ur_manipulator"/>

<!-- 夾爪內部及相鄰 link 的碰撞禁用 -->
<disable_collisions link1="wrist_3_link" link2="ur_to_robotiq_link" reason="Adjacent"/>
<disable_collisions link1="robotiq_85_base_link" link2="ur_to_robotiq_link" reason="Adjacent"/>
<!-- 另外把 base、knuckle、inner_knuckle、finger_tip 之間互相 Never/Adjacent 的組合補齊 -->
```

碰撞矩陣最省事的做法是用 MoveIt Setup Assistant 載入你的 URDF，自動產生後只取夾爪那部分貼進去。若直接用手寫，漏掉的 pair 會讓規劃一直報自碰撞。

moveit_controllers.yaml：在 moveit_simple_controller_manager 加入 robotiq_gripper_controller（type: GripperCommand，joints: robotiq_85_left_knuckle_joint）。

ur_moveit.launch.py 同樣可用 --show-args 檢查，通常有 moveit_config_package 和 moveit_config_file，可指向你的套件與 SRDF。若參數不足，就複製這個 launch 檔到你的套件再改。

[終端機 A]
ros2 launch ur_simulation_gz ur_sim_control.launch.py ...

[終端機 B]
ros2 launch ur5e_gripper_moveit_config ur5e_gripper_moveit.launch.py use_sim_time:=true

測試夾爪：
ros2 action send_goal /robotiq_gripper_controller/gripper_cmd control_msgs/action/ParallelGripperCommand ...


夾爪 controller 不會被 UR 的 launch 自動載入，需手動：ros2 run controller_manager spawner robotiq_gripper_controller，或寫自己的 launch 檔，用 include 載入 UR 的 launch，再加 Node(controller_manager spawner)。

