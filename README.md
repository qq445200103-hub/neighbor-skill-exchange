# Neighbor Skill Exchange (邻里技能与服务互换社区原型)

> 对应备选清单编号：**34**（整理自早期已公开实验仓库，修复模板路径结构并补齐工程规范）

## 简介 / Overview
一个非货币化、互惠式的邻里技能与服务交换轻量 Web 社区原型（Python / Flask）：
- 居民可发布自己愿意提供的技能或服务（如乐器辅导、维修协助、语言练习等）；
- 浏览社区互助清单并促进邻里技能对接。

## 整理说明
- 修复了早期仓库中 HTML 模板扁平命名为 `templates*.html` 的目录问题，规范归位至标准 `templates/` 目录并补齐 `requirements.txt` 与 MIT `LICENSE`。

## 快速开始
```bash
pip install -r requirements.txt
python app.py
```
