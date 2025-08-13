`bt_navigator` 是 ROS 2 Nav2（导航2）框架中的核心组件之一，它的作用就是：

> **执行行为树（Behavior Tree, BT）来完成导航任务（如导航到某个点或通过多个路径点）**

---

### 🚦 关系总结：

| 项目                  | 作用说明                                                                             |
| ------------------- | -------------------------------------------------------------------------------- |
| **bt_navigator**    | Nav2 的行为树运行器，负责载入 BT XML 文件，并根据树的逻辑执行导航动作。                                       |
| **行为树 (BT)**        | 一种决策逻辑框架，描述导航任务的步骤，如规划路径、跟踪路径、检测是否卡住、执行恢复行为等。                                    |
| **BT XML 文件**       | 行为树的结构定义文件，决定了机器人完成任务的执行逻辑流程。比如：`navigate_to_pose_w_replanning_and_recovery.xml` |
| **BT 插件（BT nodes）** | 行为树中每个节点的功能实现，比如“规划路径”、“检测目标是否到达”、“执行恢复”等，都通过插件实现，bt_navigator 会加载这些插件           |


|   |   |
|---|---|
|`bt_navigator`|行为树运行器，负责 tick 执行行为树|

|   |   |
|---|---|
|`行为树`|定义导航逻辑（顺序、条件、并行等）|

|   |   |
|---|---|
|`BT XML 文件`|描述行为树结构的 XML 文件|

|   |   |
|---|---|
|`插件`|行为树中每个节点的实现，实际执行功能|




|   |   |
|---|---|
|`nav2_compute_path_to_pose_action_bt_node`|计算从当前位置到单个目标点的路径。|

|   |   |
|---|---|
|`nav2_compute_path_through_poses_action_bt_node`|计算经过多个目标点的路径。|

|   |   |
|---|---|
|`nav2_follow_path_action_bt_node`|按规划路径跟踪执行。|

|   |   |
|---|---|
|`nav2_spin_action_bt_node`|控制机器人旋转朝向某个方向。|

|   |   |
|---|---|
|`nav2_wait_action_bt_node`|等待行为，常用于暂停等待。|

|   |   |
|---|---|
|`nav2_back_up_action_bt_node`|后退动作，通常用于解除卡住等异常。|

|   |   |
|---|---|
|`nav2_is_stuck_condition_bt_node`|判断机器人是否卡住。|

|   |   |
|---|---|
|`nav2_goal_reached_condition_bt_node`|判断目标是否到达。|

|   |   |
|---|---|
|`nav2_recovery_node_bt_node`|执行恢复行为，比如清理地图、重定位。|

|   |   |
|---|---|
|`nav2_planner_selector_bt_node`|选择规划器。|

|   |   |
|---|---|
|`nav2_controller_selector_bt_node`|选择控制器。|

|   |   |
|---|---|
|`nav2_goal_checker_selector_bt_node`|选择目标检测条件。|