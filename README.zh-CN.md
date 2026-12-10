# Game Rebuild Kit

[English](README.md) | **简体中文** | [日本語](README.ja.md)

**愿景：一键分析任何游戏，并还原其完整实现。**

- **分析：** 追踪游戏行为背后的算法、数据关系与执行流程。
- **还原：** 依据已获得的证据重建游戏系统，涵盖逻辑、动画、物理与渲染。

当前版本提供 AI 代理技能和研究案例。面向任意游戏的一键自动化与完整还原仍是项目目标。

## 案例展示

先看视频，再打开工作台体验。视频展示录制时的功能片段，页面更新后可能有所变化。

### 精选演示 · 实时渲染管线检查

https://github.com/user-attachments/assets/f7a09f37-7677-445d-859e-5addb5d745da

26.5 秒 · 4K · 25 fps · 无声 · 13 个静态角色／服装变体

### 渲染与画质

<table>
<tr>
<td width="50%" valign="top"><a href="https://promilia-character-study.pages.dev/?character=skin-1010101"><img src="media/showcase/promilia.webp" alt="Azur Promilia" width="100%"></a><br><strong>Azur Promilia</strong><br>拖动重建管线阶段，移动相机并查看实时缓冲。<br><a href="https://promilia-character-study.pages.dev/?character=skin-1010101">在线体验</a></td>
<td width="50%" valign="top"><a href="https://remielle-motion-study.pages.dev/"><img src="media/character-debug.webp" alt="Remielle / ZZZ" width="100%"></a><br><strong>Remielle / ZZZ</strong><br>对照动画、MRT0／MRT3 与 Bloom 五个同步视图；参数拟合，尚未核验原生等价。<br><a href="https://remielle-motion-study.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/character-debug-1080p.mp4">下载 MP4</a></td>
</tr>
</table>

<details>
<summary><strong>Remielle / ZZZ · 演示视频</strong> · 16 s · 1080p · 30 fps</summary>

https://github.com/user-attachments/assets/8cbf6070-7972-499e-b3ca-66c94ba9ff7f

</details>

### 角色与动作

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-b.pages.dev/"><img src="media/showcase/case-b.webp" alt="Case B · MH xx" width="100%"></a><br><strong>Case B · MH xx</strong><br>体验 Unreal 角色动作、武器附件、状态与渲染管线。<br><a href="https://game-rebuild-study-b.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-b.mp4">下载 MP4</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-c.pages.dev/"><img src="media/showcase/case-c.webp" alt="Case C · 燕云 xx" width="100%"></a><br><strong>Case C · 燕云 xx</strong><br>体验自研引擎战斗、武器切换、服装、轻功与状态检查。<br><a href="https://game-rebuild-study-c.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-c.mp4">下载 MP4</a></td>
</tr>
<tr><td width="50%" valign="top"><a href="https://game-rebuild-study-e.pages.dev/"><img src="media/showcase/case-e.webp" alt="Case E · DL xx" width="100%"></a></td><td width="50%" valign="top"><strong>Case E · DL xx</strong><br>查看 Source 2 / AnimGraph2，角色按需加载、射击换弹与实时状态图。<br>切换角色，观察动画状态与材质缓冲。<br><a href="https://game-rebuild-study-e.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-e.mp4">下载 MP4</a></td></tr>
</table>

### 场景与互动

<table>
<tr>
<td width="50%" valign="top"><a href="https://game-rebuild-study-a.pages.dev/"><img src="media/showcase/case-a.webp" alt="Case A · 棕尘 xx" width="100%"></a><br><strong>Case A · 棕尘 xx</strong><br>查看 Unity SpriteAtlas 场景、Spine 互动与骨骼绑定。<br><a href="https://game-rebuild-study-a.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-a.mp4">下载 MP4</a></td>
<td width="50%" valign="top"><a href="https://game-rebuild-study-d.pages.dev/"><img src="media/showcase/case-d.webp" alt="Case D · jiao力xx" width="100%"></a><br><strong>Case D · jiao力xx</strong><br>体验体素破坏、建造和材质检查。<br><a href="https://game-rebuild-study-d.pages.dev/">在线体验</a> · <a href="https://raw.githubusercontent.com/GF007/game-rebuild-kit/refs/heads/codex/initial-draft/media/showcase/case-d.mp4">下载 MP4</a></td>
</tr>
</table>

Case A–E 均为独立、非官方的学习与技术研究演示。第三方内容的权利归各自权利方，不提供商业使用授权，也不代表与原游戏完全等价。

## 最终能交付什么

这个 Skill 指导代理完成你指定的交付。根据可用的目标资源、工具和证据，产出可以包括：

| 产出 | 你能查看或使用的内容 |
|---|---|
| 有证据的分析结果 | 资源与行为关系、算法、参数来源和未决问题，附证据定位与可复现的检查方法 |
| 可交互的重建预览 | 可运行的 HTML/viewer，包含相机控制、材质与后处理效果，以及已支持的角色／服装切换；按需求和已恢复的数据提供动画或次级运动 |
| 动画与行为工作台 | 可操作的互动阶段或角色动作，支持查看动画、绑定、约束与附件；按需提供状态／姿态视图，从实际执行显示输入处理、状态转换和时间事件 |
| 实时渲染管线检查器 | 根据渲染器实际执行生成阶段列表，通过滑条或选择器查看阶段输出；按已有管线展示颜色、深度、法线或后处理缓冲，同时显示输入输出、尺寸、格式与相关绘制状态 |
| 经过核验的画质与变体覆盖 | 核对选用模型、蒙皮、贴图和所需 pass，通过同条件对照区分资产细节、抗锯齿、透明度合成与输出分辨率的影响 |
| 可独立启动的交付包 | 包含已声明的运行依赖与启动说明，分别检查包内完整性和仅使用交付内容的实际启动 |

对于渲染任务，最终体验可以是：打开页面、移动相机、切换已支持的形态，沿管线阶段查看中间缓冲直到最终成像。检查器反映重建渲染器的实际执行，并标注缓存输入和显示转换；静态姿态、动画支持与已恢复的原游戏行为分别说明。

对于动画任务，可以查看阶段或动作，执行长按、释放、中断等操作，并追踪姿态、位移和附件变化。恢复数据、拟合时序与调试覆写分别标注；验证覆盖行为随时间的变化，不能止于首帧显示正常。

这些是代理按任务构建并验证的产出，仓库本身不附带 viewer 运行程序。按需选择交付内容，单一分析问题无需实现全部功能。具体方法见[渲染指南](skills/game-analysis/references/field-guide.md#diagnose-the-final-image)和[动画与交互指南](skills/game-analysis/references/field-guide.md#animation-and-interaction-reconstruction)。

## 快速开始

1. 让 AI 代理读取 [SKILL.md](skills/game-analysis/SKILL.md)。
2. 提供游戏版本或样本、需要研究的问题，以及期望得到的结果。

> 使用 game-analysis 研究这个游戏行为。明确问题，选择最小且有效的取证路径，并说明哪些结论已经成立、什么证据可能改变判断。

如果需要 viewer 交付，可以这样提问：

> 基于这个样本制作可交互的角色 HTML，提供实时渲染阶段检查器和可独立启动的交付包。核验选用资产的质量，显示实际渲染与输出尺寸，并说明支持的交互及与原游戏尚未解决的差异。

如果需要动画或动作行为还原：

> 基于这个样本还原一个有代表性的互动或动作序列。追踪动画绑定与状态转换，展示相关运行状态，验证正常与中断路径后再扩展到契约一致的变体。明确拟合行为和缺失部分。

如需复用，将整个 `skills/game-analysis/` 目录复制到代理支持的技能目录。在选择工具、设计检查或整理报告时，按需读取[工作参考](skills/game-analysis/references/field-guide.md)。

技能和工作参考目前以英文维护。

## 范围与要求

| 项目 | 范围 |
|---|---|
| 重点 | 游戏逻辑、动画、物理、渲染，以及重建结果的核验 |
| 运行要求 | 技能本身没有运行时依赖；分析工具根据目标与问题选择 |
| 包含内容 | 一个 Skill、一份 field-guide、四份脱敏案例记录和代表性展示素材 |
| 不包含 | 提取出的游戏资产、格式解码器、查看器运行程序或自动重建系统 |
| 当前依据 | Unity/Spine、Unreal、自研引擎与 Source 2 案例，包含迭代与迁移工作；普遍有效性仍需进一步验证 |

样本和任务专用脚本保存在本地案例目录中。按需选择现有工具；只有重复使用证明有必要时，才增加共享代码。

## 方法案例

以下脱敏参考按需读取，说明关键决策与验证边界。私有证据和游戏资产未随库分发；这些案例不等于独立冷启动基准测试。

- [Unity / Spine 互动](skills/game-analysis/references/cases/unity-2d-interaction.md)：帧与纹理页绑定、阶段互动。
- [Unreal 角色动作](skills/game-analysis/references/cases/unreal-character-actions.md)：动画映射与附件切换。
- [自研引擎战斗](skills/game-analysis/references/cases/custom-engine-combat.md)：输入缓冲、根位移与共享骨架变体。
- [Source 2 射击游戏动画图](skills/game-analysis/references/cases/source2-shooter-animgraph.md)：多层状态图、次级布料物理、跨层疏漏排查与大阵容变体扩展。

## 方法

1. 明确每条结论的适用范围。
2. 沿着输入、计算与后续消费关系追踪到最终结果。
3. 描述有证据支持的行为规格，标明未知项。
4. 使用独立参考进行验证。
5. 区分观测事实、推导与拟合值。
6. 选择能消除不确定性的检查，达到本次目标即停止。

面向游戏的核心关注点是：**资源引用、随时间变化的状态，以及计算结果的后续消费**。

## 来源与许可

受 [leanrea](https://github.com/aicodeking/leanrea) 直接调用 CLI 的工作方式启发，参考提交为 `09ba4aa`。上游的基准测试结果不代表本仓库的性能。

技能文本采用 [MIT 许可证](LICENSE)。展示素材中的第三方游戏内容及外部工具，各自保留原有权利与许可。
