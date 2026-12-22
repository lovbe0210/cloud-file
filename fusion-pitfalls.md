# Fusion 自动化踩坑记录（血泪教训，脚本开发必读）

> 2026-10-17 由实际事故总结。违反任何一条 = 灵异失败 + 文档损毁。

## 铁律

1. **个人版同时编辑文档上限 10 个**。超限后保存**静默失败**，表现为：参数化降级、实体消失、变换丢失。
   → 单文档迭代；不用的文档立即关+删；实验不落地。
2. **绝不 deleteMe() 基体特征(Base Feature)内部的兄弟体**。删一个会级联失效其余全部，随后保存 = 全部蒸发。
   → 删除需求用 isVisible=False 隐藏替代；或整特征重建。
3. **UI 插入的第一个实例会被自动 Ground**，grounded 实例的 transform2 赋值**静默无效**。
   → 变换前先 `occ.grounded = False`。
4. **脚本在编辑态中崩溃 = 文档可能被重载回旧状态**（叠加铁律1更诡异）。
   → try/except 强制 finishEdit；一次脚本只做一件事；失败后先诊断再动。
5. **此版本 API 签名差异**（与网上教程不同）：
   - `TBM.createBox(OrientedBoundingBox3D)`（非两点式）
   - `TBM.createCylinderOrCone(p1, r1, p2, r2)`（两点式，无 createCylinder）
   - `Matrix3D.setWithCoordinateSystem(...)`（非 setWithCoordSystem）；`setCell(row,col,v)`（无 setCells）
   - `Document.saveAs(name, folder, desc, tag)` 必须四参
   - `Occurrence.name` 只读
   - 转换体(STEP→f3d)的 `face.geometry.radius()` 等数据访问可能抛异常，objectType 可读
6. **新建文档的参数化身份不可靠**（saveAs 按用户偏好重建）。
   → 可行序列：新建 → saveAs → **再** designType=Parametric → 建内容 → save。
   → 直接设计无法转回参数化（UI 右键"捕获设计历史"在本版缺失）。
7. **集合迭代中做删除/关闭 → 索引失效**（"API Object refers to a deleted Object"）。
   → 快照 list() 后删；或单目标循环重扫；删除后不再读同级对象。
8. **中文字符串字面量在 Fusion Python(cp936 源码解码)中不可靠**。
   → 匹配/删除逻辑只用 ASCII（如按体名中的数字匹配）。

## 标准作业模式（验证有效）

- 读/测量/分析：脚本只读，readOnly 语义，不动文档 → 零风险
- 改几何：单脚本单任务 → 立即 save → 新调用回读校验（绝不信同脚本内的读回）
- 定位 occurrence：grounded=False → setWithCoordinateSystem 建矩阵 → transform2
- 导入供应商模型：建独立零件文档（唯一例外文档）→ 隐藏线缆 → UI 插入实例 → 脚本定位
