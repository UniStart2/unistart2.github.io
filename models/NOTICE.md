# 模型来源与授权

`mannequin.glb` 即 Mixamo **X Bot** 人形角色,取自 three.js 官方仓库示例资产:

- 来源:https://github.com/mrdoob/three.js → `examples/models/gltf/Xbot.glb`
  (本仓库快照于 2026-12-07,dev 分支)
- 角色版权:Mixamo(Adobe)。Mixamo 角色与动画可免版税用于个人及商业项目
  (Mixamo FAQ:"Mixamo's characters and animations are royalty-free"),
  本仓库将其用作工具页的动作演示白模,加载时覆盖为统一的白色哑光材质。
- three.js 仓库本体为 MIT License。

模型仅含骨架与网格;自带的 idle/walk/run 等动画未使用,
动作编排为本项目自研(见 `src/lib/mannequin/exercises.ts`)。
