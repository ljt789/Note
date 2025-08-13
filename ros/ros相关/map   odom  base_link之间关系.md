	机器人在全局地图 (`map`) 中的位置，是定位系统告诉你odom在哪（map→odom），再加上里程计告诉你机器人在odom中动了多少（odom→base_link）
	map → odom`        描述全局定位结果：`odom` 在 `map` 中的相对位置
	odom → base_link`**里程计节点**（diff drive、IMU等）描述机器人本体在 odom 系下的运动（根据轮速、IMU积分）
	!
[[Pasted image 20250718144606.png]]
![[Pasted image 20250718144648.png]]