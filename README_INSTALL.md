# 简单版 OpenClaw 化学 Skills

这是一组不依赖本地数据文件的轻量化 Skill，用户只需要在对话中提供化合物名称或 SMILES。

## Skill 列表

1. `smiles-functional-group-card`
   - 输入：化合物名称或 SMILES
   - 输出：分子身份、基础描述符、官能团识别、结构说明

2. `electrolyte-additive-hypothesis`
   - 输入：化合物名称或 SMILES
   - 输出：作为锂离子电池电解液添加剂的结构假设、潜在作用、风险和验证指标

## 建议创建自己的 GitHub 仓库

不要直接提交到别人的仓库。可以创建自己的仓库，例如：

```bash
cd ~
mkdir my-openclaw-chem-skills
cd my-openclaw-chem-skills
mkdir -p experiment-1 experiment-2
cp -r /path/to/simple_openclaw_chem_skills/experiment-1/smiles-functional-group-card experiment-1/
cp -r /path/to/simple_openclaw_chem_skills/experiment-2/electrolyte-additive-hypothesis experiment-2/

git init
git add .
git commit -m "add simple chemistry openclaw skills"
git branch -M main
git remote add origin https://github.com/<你的用户名>/my-openclaw-chem-skills.git
git push -u origin main
```

## 在云服务器上的 OpenClaw 加载

```bash
cd ~
git clone https://github.com/<你的用户名>/my-openclaw-chem-skills.git
cd my-openclaw-chem-skills

npx skills add . --all --full-depth -y
npx skills list | grep -E "smiles-functional-group-card|electrolyte-additive-hypothesis"
```

安装后重新开启一个 OpenClaw 会话。

## 旧版 OpenClaw 备用安装

```bash
cd ~/my-openclaw-chem-skills

openclaw skills install ./experiment-1/smiles-functional-group-card --as smiles-functional-group-card
openclaw skills install ./experiment-2/electrolyte-additive-hypothesis --as electrolyte-additive-hypothesis
openclaw gateway restart
openclaw skills list | grep -E "smiles-functional-group-card|electrolyte-additive-hypothesis"
openclaw skills check
```

## 测试提示词

### 测试 Skill 1

```text
请分析 CCCCC#N 的分子式、分子量、官能团和结构特点。
```

```text
请分析 ethylene carbonate 的 SMILES、基础描述符和官能团。
```

### 测试 Skill 2

```text
请分析 CCCCC#N 作为锂离子电池电解液添加剂的潜在作用、风险和需要验证的指标。
```

```text
请分析 adiponitrile 是否值得作为电解液添加剂进一步验证，并给出 DFT、MD 和实验验证指标。
```
