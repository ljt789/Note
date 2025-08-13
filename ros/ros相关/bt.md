### 🧭 路径规划与跟踪相关

- `nav2_compute_path_to_pose_action_bt_node`：规划到目标点的路径
    
- `nav2_compute_path_through_poses_action_bt_node`：规划穿过多个点路径
    
- `nav2_smooth_path_action_bt_node`：路径平滑
    
- `nav2_follow_path_action_bt_node`：跟踪路径
    
- `nav2_truncate_path_action_bt_node`：截断不必要路径段
    
- `nav2_goal_updater_node_bt_node`：根据传感器/情况动态更新目标点
    

### 🔁 控制器与策略控制

- `nav2_rate_controller_bt_node`、`nav2_speed_controller_bt_node`：行为节奏控制器
    
- `nav2_controller_selector_bt_node`：多控制器选择器
    
- `nav2_goal_checker_selector_bt_node`：目标检测策略选择
    
- `nav2_controller_cancel_bt_node`：取消控制器任务
    

### 🔄 恢复策略与取消任务

- `nav2_recovery_node_bt_node`：执行恢复行为节点
    
- `nav2_clear_costmap_service_bt_node`：清除代价地图
    
- `nav2_spin_cancel_bt_node`、`nav2_back_up_cancel_bt_node` 等：恢复动作取消器
    

### 🧠 条件判断节点

- `nav2_goal_reached_condition_bt_node`：判断是否达到目标
    
- `nav2_is_path_valid_condition_bt_node`：判断路径是否有效
    
- `nav2_initial_pose_received_condition_bt_node`：是否收到初始位姿
    
- `nav2_time_expired_condition_bt_node`：判断任务是否超时
    
- `nav2_is_stuck_condition_bt_node`：检测是否卡住
    
- `nav2_is_battery_low_condition_bt_node`：电池电量检测
    
- `nav2_is_battery_charging_condition_bt_node`：是否正在充电
    
- `nav2_transform_available_condition_bt_node`：TF 是否可用
    

### ⛓️ 结构与流程控制类节点

- `nav2_pipeline_sequence_bt_node`：顺序执行节点
    
- `nav2_round_robin_node_bt_node`：轮询执行节点
    
- `nav2_single_trigger_bt_node`：只触发一次
    
- `nav2_path_expiring_timer_condition`：路径失效定时器
    

### 🔄 其他行为动作

- `nav2_spin_action_bt_node`：原地旋转
    
- `nav2_wait_action_bt_node`：等待
    
- `nav2_back_up_action_bt_node`：后退
    
- `nav2_drive_on_heading_bt_node`：向特定方向行驶
    
- `nav2_assisted_teleop_action_bt_node`：远程操控（如键盘）