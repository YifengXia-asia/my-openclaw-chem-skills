---
name: smiles-functional-group-card
description: >
  当用户只提供一个化合物名称或 SMILES，并希望快速得到分子身份、分子式、分子量、元素组成、基础 RDKit 描述符、官能团识别和简短结构解释时使用。不需要用户提供本地文件或数据集。适合课堂演示“从一个化学名称/SMILES 到结构解读”的轻量化 Skill。不要用于 SDS/GHS/PPE 安全报告、合成路线、量子化学精确计算或生产级性质预测。
compatibility: 需要网络访问时可用 search-species 查询名称；若用户直接给 SMILES，可只用 RDKit。建议可用 RDKit；没有 RDKit 时仍可进行基于字符串的粗略解释，但必须说明限制。
skill_type: primary
required_tools:
  - search-species
  - rdkit-repr
depends_on_skills:
  - tool-use-skills/search-species
  - tool-use-skills/rdkit-repr
teaching_role: teaching-example
teaching_experiment: simple-chem-1
metadata:
  author: user
  version: '0.1'
---

# SMILES 官能团说明卡

本 Skill 用于根据用户提供的**化合物名称或 SMILES**，生成一张简洁的分子结构说明卡。

用户不需要上传任何本地数据文件。输入可以是：

```text
CCCCC#N
```

或：

```text
请分析 acetonitrile 的官能团和基础性质。
```

## 触发示例

以下请求应使用本 Skill：

```text
请分析 CCCCC#N 这个分子的官能团、分子式、分子量和可能的极性特征。
```

```text
帮我看一下 ethylene carbonate 的 SMILES、分子式、分子量、官能团和结构特点。
```

```text
我给你一个 SMILES：COC(C#N)CCO，请判断它含有哪些官能团，并解释这些官能团可能带来的分子性质。
```

## 工作流

### 1. 判断输入类型

- 如果用户输入看起来是 SMILES：直接校验 SMILES。
- 如果用户输入是化合物名称：优先通过 `search-species` 查询 PubChem，得到 canonical SMILES、分子式和候选名称。
- 如果名称对应多个明显不同候选物，先让用户选择，不要猜。

示例：

```bash
uvx search-species pubchem "<compound_name>" 5 -o "./chem_card_outputs/<stem>/identity"
```

### 2. 计算基础性质

优先使用 RDKit 计算：

```bash
uv run "${CHEM_SKILLS_REPO:-$HOME/exp3-agent-chem-skills}/tool-use-skills/rdkit-repr/scripts/rdkit_helper.py" --no-env desc \
  --smiles "<SMILES>" \
  --descriptors "MolWt,MolLogP,TPSA,NumHDonors,NumHAcceptors,NumRotatableBonds" \
  --output "./chem_card_outputs/<stem>/properties.csv"
```

默认描述符：

| 项目 | RDKit 描述符 |
|---|---|
| 分子量 | MolWt |
| 脂水分配趋势 | MolLogP |
| 极性表面积 | TPSA |
| 氢键供体 | NumHDonors |
| 氢键受体 | NumHAcceptors |
| 可旋转键 | NumRotatableBonds |

### 3. 官能团识别

优先使用 RDKit SMARTS；如果没有 RDKit，可做保守的字符串提示，但必须说明“不如 SMARTS 准确”。

需要识别的常见官能团：

| 官能团 | 识别提示 |
|---|---|
| 腈基 | `C#N` |
| 醚基 | C-O-C |
| 羟基 | -OH |
| 羰基 | C=O |
| 酯基 | C(=O)O |
| 碳酸酯 | O-C(=O)-O |
| 氟代基团 | F |
| 芳香环 | aromatic atoms |
| 胺/酰胺 | N-containing groups |

### 4. 输出格式

最终回复使用以下格式：

```text
# 分子结构说明卡：<名称或 SMILES>

## 1. 身份信息
| 项目 | 结果 |
|---|---|
| 输入 | |
| 识别名称 | |
| Canonical SMILES | |
| 分子式 | |
| 分子量 | |

## 2. 基础描述符
| 描述符 | 数值 | 简要含义 |
|---|---:|---|
| MolWt | | 分子大小 |
| MolLogP | | 疏水/亲脂趋势 |
| TPSA | | 极性表面积 |
| NumHDonors | | 氢键供体数 |
| NumHAcceptors | | 氢键受体数 |
| NumRotatableBonds | | 构象柔性 |

## 3. 官能团识别
- 腈基：有/无
- 醚基：有/无
- 羰基/酯基/碳酸酯：有/无
- 芳香环：有/无
- 其他：

## 4. 结构解释
用 3 到 6 条说明该分子的极性、柔性、配位位点或可能的相互作用特征。

## 5. 注意事项
该结果是基于结构和描述符的快速分析，不等同于实验安全报告、DFT 结果或电化学性能结论。
```

## 错误处理

- 如果名称查询失败：请用户改给 SMILES 或 CAS。
- 如果 SMILES 无效：指出无效位置或建议用户重新输入。
- 如果 RDKit 不可用：输出可完成的部分，并说明官能团识别为粗略判断。
- 不要编造 IUPAC name、CAS、实验性质或安全数据。

## 检查清单

- [ ] 已确认输入是名称还是 SMILES。
- [ ] 名称输入已尽量查询 canonical SMILES。
- [ ] 没有把字符串猜测当成精确 SMARTS 结果。
- [ ] 输出中包含分子式、分子量、基础描述符和官能团说明。
- [ ] 明确说明结果只是结构说明卡，不是安全报告或性能结论。
