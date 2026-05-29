# data

## 家庭医疗调度数据集

文件：`/tmp/workspace/Lyq-QLU/data/family_medical_scheduling.csv`

该数据集用于模拟家庭医疗（上门/远程）调度场景，包含患者基础信息、病情优先级、预约时间窗、执行人员、服务方式与调度状态等字段。

### 字段说明

- `schedule_id`：调度单号
- `family_id`：家庭编号
- `patient_id`：患者编号
- `patient_age`：患者年龄
- `condition`：主要病情/服务类型
- `severity`：紧急程度（low/medium/high）
- `preferred_visit_window`：偏好服务时间窗
- `appointment_start`：预约开始时间（ISO 8601）
- `appointment_end`：预约结束时间（ISO 8601）
- `provider_id`：医护人员编号
- `provider_role`：医护角色
- `visit_mode`：服务方式（home_visit/telemedicine）
- `address_city`：城市
- `address_district`：区县
- `estimated_duration_min`：预计服务时长（分钟）
- `status`：调度状态（pending/confirmed）
- `created_at`：调度创建时间（ISO 8601）
