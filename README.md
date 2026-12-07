# luwu_description

## 目录结构

- `urdf/` 保存 URDF 模型（`.urdf`）。
- `mjcf/` 保存 MuJoCo 模型和场景（`.xml`）。`scene_*.xml` 是加载对应机器人模型的场景入口。
- `meshes/` 保存模型引用的网格文件。

## 模型清单

| 机器人 | 目录 | URDF | MJCF |
| --- | --- | --- | --- |
| Hover | [hover_description](hover_description/) | — | [hover.xml](hover_description/mjcf/hover.xml), [hover_dyn.xml](hover_description/mjcf/hover_dyn.xml) |
| Lite3 | [lite3_description](lite3_description/) | [lite3.urdf](lite3_description/urdf/lite3.urdf) | [lite3.xml](lite3_description/mjcf/lite3.xml), [scene_lite3.xml](lite3_description/mjcf/scene_lite3.xml) |
| Mini2S | [mini2s_description](mini2s_description/) | [mini2s.urdf](mini2s_description/urdf/mini2s.urdf), [mini2s_with_lidar.urdf](mini2s_description/urdf/mini2s_with_lidar.urdf) | [mini2s.xml](mini2s_description/mjcf/mini2s.xml), [scene_mini2s.xml](mini2s_description/mjcf/scene_mini2s.xml) |
| Mini2SW | [mini2sw_description](mini2sw_description/) | [mini2sw.urdf](mini2sw_description/urdf/mini2sw.urdf), [mini2sw_with_lidar.urdf](mini2sw_description/urdf/mini2sw_with_lidar.urdf) | [mini2sw.xml](mini2sw_description/mjcf/mini2sw.xml), [scene_mini2sw.xml](mini2sw_description/mjcf/scene_mini2sw.xml) |
| P1 | [p1_description](p1_description/) | — | [P1.xml](p1_description/mjcf/P1.xml), [scene_P1.xml](p1_description/mjcf/scene_P1.xml) |
| Ranger | [ranger_description](ranger_description/) | [ranger.urdf](ranger_description/urdf/ranger.urdf) | [ranger.xml](ranger_description/mjcf/ranger.xml), [scene_ranger.xml](ranger_description/mjcf/scene_ranger.xml) |
| Rider2 | [rider2_description](rider2_description/) | — | [rider.xml](rider2_description/mjcf/rider.xml), [rider_measured.xml](rider2_description/mjcf/rider_measured.xml), [cad/rider_cad.xml](rider2_description/mjcf/cad/rider_cad.xml), [cad/rider_measured_cad.xml](rider2_description/mjcf/cad/rider_measured_cad.xml) |
| RIG Arm | [rigarm_description](rigarm_description/) | [rigarm.urdf](rigarm_description/urdf/rigarm.urdf) | [rigarm.xml](rigarm_description/mjcf/rigarm.xml), [scene_rigarm.xml](rigarm_description/mjcf/scene_rigarm.xml) |
| Tars | [tars_description](tars_description/) | — | [tars.xml](tars_description/mjcf/tars.xml) |
