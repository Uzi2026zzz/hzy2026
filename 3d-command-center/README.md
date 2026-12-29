# 3D 指挥中心 · 项目资产备份

## 目录结构
- `models/`：3 个已减面（55k）、统一 22 根标准人形骨骼、权重质检（归一化/≤3骨/裙摆防撕裂）并含 4 挂点（`HeadSocket`/`HandSocket_L`/`HandSocket_R`/`BackSocket`）的成品 `.glb`（`antigravity.glb` / `codex.glb` / `xiaomu.glb`）。
- `room-2d/`：2D 房间分层资产（`2000 × 1125` 16:9 像素对齐：`room_on.png`、`room_off.png`、`fg_on.png`、`fg_off.png`、`walk_zone.png`）。
- `four-views/`：3 位角色四视图参考 PNG（`1_Antigravity娘`、`2_Codex娘`、`3_小mu`）。
- `raw-500k/`：混元 3.6 导出的原始 500k 高模 `.glb` 备份。
- `3D指挥中心_进度与资产汇总.md`：项目完整进度记录。

## 压缩与接入红线（给小mu）
- 压缩：`gltf-transform` **Meshopt + 1024px WebP**，目标单人 2–3 MB，**严禁 Draco**。
- 骨骼：22 根标准人形骨（`Hips`/`Spine`/`Spine1`/`Chest`/`Neck`/`Head` + 左右臂手 + 左右腿脚），三人共用动作库。
