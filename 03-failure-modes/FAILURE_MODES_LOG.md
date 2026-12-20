# AI4Bio 模型失效与干湿闭环数据质控避坑台账

> 与云端 Google Sheet「模型失效与踩坑台账」同步维护，用于 W10 综合复盘及作品集汇编。

## PIT-01｜细胞显微视觉：对照孔归一化引发系统性假阳性
- **计划实测**：W1（`202611_workshop_SBI2` / `OpenPhenom` / JUMP Cell Painting）
- **实测现象与截图**：
- **根因与业务启示**：

---

## PIT-02｜蛋白从头设计：高 pLDDT / iPTM 下的疏水斑块、界面氢键幻觉与成药性风险
- **计划实测**：W4–W5（`RFdiffusion` / `ProteinMPNN` / `AlphaFold2` / `PyMOL`）
- **成药性审查维度**：表面疏水斑块（聚集倾向）、界面氢键网络、表达稳定性、潜在免疫原性
- **实测现象与渲染图**：
- **根因与业务启示**：

---

## PIT-03｜单细胞多组学：Raw Counts vs log1p 及跨模态补全失真边界
- **计划实测**：W6（`scvi-tools`：`scVI` / `scANVI` / `totalVI` / `scArches`）
- **实测现象与指标**：
- **根因与业务启示**：

---

## PIT-04｜单细胞扰动：细胞周期混杂、低效 gRNA 及 scVI vs scFoundation 基准对比
- **计划实测**：W7（`ContrastiveVI` / `pertpy` `Mixscale` & `CINEMA-OT` / `scFoundation`）
- **实测现象与指标**：
- **根因与业务启示**：

---

## PIT-05｜DNA 调控基础模型：跨组织/细胞类型泛化与非编码变异打分精度边界
- **计划实测**：W8（Evo 2 / AlphaGenome / Enformer 开源生态）
- **实测现象与指标**：
- **商用可用性划分与业务启示**：

---

## PIT-06｜虚拟细胞模型：未见扰动与跨细胞系迁移中大模型 vs 轻量统计基线对比
- **计划实测**：W9（STATE / UCE / scGPT / AIVC 基准 vs `scVI` / 线性基线）
- **实测现象与指标**：
- **根因与干湿闭环评测启示**：
