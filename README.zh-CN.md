<p align="right">
  <a href="README.md">English</a> |
  <strong>中文</strong>
</p>

# PoseMatcher

![PoseMatcher 界面](Images/PoseMatcher_Preview.png?v=20261202)

PoseMatcher 是一款 Maya 中的**骨架对齐工具**：它根据"MetaHuman ↔ 你的模型"的关节映射表，逐根旋转非 MetaHuman 的人形骨架（DAZ、Mixamo 或自建角色），使其骨骼朝向与 MetaHuman 默认静止姿态一致。对齐完成后，还可以把当前姿态导出为 BVH 动画片段或 DAZ Studio 姿态预设。

已在 Maya 2025 下用 DAZ G2 / G3 / G8 / G8.1 / G9 及 Mixamo 模型测试通过。

![对齐效果](Images/PoseMatcher_Result.png)

## 功能

| 功能 | 说明 |
| --- | --- |
| **骨架对齐** | 对映射表中的每对关节，旋转其父骨骼，使子骨骼朝向与对应的 MetaHuman 骨骼一致；保留骨骼轴向上的扭转，整个对齐过程作为单个可撤销步骤执行。 |
| **关节映射表** | MetaHuman 关节与你的模型关节两列联动列表。可通过选中添加、删除、按基础名称自动检测，或一键补全手指骨链。 |
| **映射预设** | `JsonConfig/` 下提供多代角色的现成映射 JSON，可在界面中加载、保存与重置。 |
| **命名空间识别** | 根据所选根关节自动识别 DAZ 的命名空间 / 前缀，带命名空间导入的模型无需手动改名字。 |
| **姿态镜像** | 以 YZ 平面（X 轴）对称翻转 DAZ 骨架的当前姿态：把左侧关节的旋转镜像复制到右侧，或从右到左。自动换算两侧 jointOrient / rotateAxis 的差异并适配目标关节的旋转顺序；无对应关节的中线骨骼（脊柱、骨盆、头等）保持不变。 |
| **网格工具** | 将选中的两个网格合并为一个（去重重叠顶点，输出 OBJ 及带顶点颜色的 `*_MergeInfo.npz`），之后可凭该信息文件拆回两个网格。 |
| **BVH 导出** | 将当前姿态导出为单帧 BVH；可指定参考 BVH（例如 DAZ Studio 导出的文件）作为层级模板——沿用其关节名、偏移与通道顺序，保证结果与原软件的层级兼容。 |
| **DUF 导出** | 将当前姿态导出为 DAZ Studio 姿态预设（`.duf`，gzip 压缩 JSON）。使用 `name://@selection/` 形式的 URL，不绑定具体角色，可直接作用于 DAZ Studio 中选中的角色。 |

> DAZ Studio 侧的使用（DazToMaya 桥接插件安装、导出 OBJ 时的 OBJ Export Options 配置界面）见 [DAZTools/README.zh-CN.md](DAZTools/README.zh-CN.md)。

## 环境要求

- Autodesk Maya（已在 Maya 2025 / Python 3 下测试）
- **mayapy** 中可用的 `numpy`
- 仅在需要应用导出的 `.duf` 姿态时才需要 DAZ Studio

为 Maya 自带的 Python 安装 numpy：

```
"C:\Program Files\Autodesk\Maya2025\bin\mayapy.exe" -m pip install numpy
```

## 安装

把 `PoseMatcher.py` 复制到 Maya 脚本目录（或磁盘任意位置），在脚本编辑器中以 Python 脚本方式运行，即可打开 **Skeleton Alignment Tool** 窗口。

## 使用方法

1. 将你的角色与 MetaHuman 导入同一场景。角色请**带命名空间**导入（见[注意事项](#注意事项)）。
2. 运行 `PoseMatcher.py`。
3. 在 **Skeleton Settings** 中选中 MetaHuman 根关节并点击 **Get Selected**，再对模型根关节重复一次；必要时点击 **Auto Detect** 识别命名空间。
4. 在 **File Settings** 中浏览到 `JsonConfig/` 里与角色代际匹配的映射 JSON，点击 **Load Map**。也可以手动用 **Add Selected**、**Add Fingers** 建表，再用 **Save Map** 保存。
5. 点击 **ALIGN SKELETONS**。查看脚本编辑器输出，其中会逐条报告已对齐的骨骼以及缺失的关节。
6. 可选操作：
   - **Pose Mirror (DAZ)**：对齐完成后，如果只需要摆好一侧（例如只摆左臂），点击 **Mirror Left → Right**（或反向按钮）即可把该侧姿态镜像复制到另一侧；中线关节保持不变。
   - **BVH Export**：选择输出路径；把 **Reference BVH** 设为 DAZ Studio 导出的 BVH 以保留原始层级，再点击 **Export DAZ Pose as BVH**。
   - **DUF Export**：选择输出 `.duf` 路径并点击 **Export DAZ Pose as DUF**，得到一个可在 DAZ Studio 中使用的姿态预设。
   - **Mesh utils**：选中两个网格后点击 **Merge to one mesh**；之后选中合并后的网格和保存的 `*_MergeInfo.npz`，点击 **Restore to two meshes** 即可拆回。

## 映射预设

映射文件就是 `{"metahuman关节名": "你的模型关节名"}` 形式的字典：

| 文件 | 适用对象 |
| --- | --- |
| `JsonConfig/DAZ2_Metahuman.json` | DAZ Genesis 2 |
| `JsonConfig/DAZ3_Metahuman.json` | DAZ Genesis 3 |
| `JsonConfig/DAZ8_Metahuman.json` | DAZ Genesis 8 |
| `JsonConfig/DAZ81_Metahuman.json` | DAZ Genesis 8.1 |
| `JsonConfig/DAZ9_Metahuman.json` | DAZ Genesis 9 |
| `JsonConfig/Mixamo.json` | Mixamo 角色 |

这些只是起点：当你的骨骼命名不同时，请直接修改 JSON 或界面中的映射表。

## 常见问题

- **`numpy not found`** —— 按上文用 `mayapy` 安装 numpy。
- **报错 `Wrong number or type of arguments for overloaded function 'new_MVector'`** —— 关闭工具窗口后重新运行脚本。
- **对齐没有反应 / 大量关节提示 not found** —— 检查命名空间字段是否正确，以及映射 JSON 是否与角色代际匹配。
- **Auto-Detect 结果不准** —— 自动检测只按基础名称匹配，并不稳定，建议优先使用预设 JSON 或手动建表。

## 注意事项

1. 请务必检查"MetaHuman 关节 ↔ 你的模型关节"的映射 JSON；名字错配会导致姿态错误而无提示。
2. 请不要直接把 FBX 拖进 Maya。若导入后模型结构混乱，请带命名空间重新导入 —— `窗口 → 常规编辑器 → 名称空间编辑器`：

   ![带前缀导入](Images/ImportWithPrefix.gif)

3. 对齐只旋转骨骼，不会移动、缩放或蒙皮任何物体。
4. BVH 导出的是当前姿态的单帧数据，不是整段动画。

## 版权

代码可自由修改与分发。若用于商业用途，请先与我联系。
