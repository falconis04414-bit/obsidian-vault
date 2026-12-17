---
date: 2026-12-17
tags: [obsidian, git, sync, workflow]
project: obsidian-vault
related: [[CLAUDE]]
---

# Vaultの同期方法: mainに直接push

## 判断
外出先(スマホ → クラウドのClaude Code)で編集した内容は、作業用ブランチを使わず `main` に直接 push する。

## 選択肢
- A: 作業用ブランチに push し、帰宅後に main へマージ
- B: main に直接 push ← 採用

## 理由
- 帰宅後にPCで pull するだけで反映される
- マージの手間が要らない

## 運用
- 外出中はスマホ側だけで編集し、PC側では同時に編集しない(競合防止)
- 帰宅後、PCのVaultで `git pull`(Obsidian Gitプラグインでも可)
