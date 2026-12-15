# human_in_the_loop

[English](#english) · [简体中文](#简体中文) · [日本語](#日本語)

```c
// main.hitl
void life() {
  while (alive) {
    desire new_desire = world.randomStuff();
    int tries = 0;
    while (tries < min(tolerance--, strength--)) {
      pursue(new_desire);
      tries++;
      if (new_desire.satisfied())
        break;
    }
    if (new_desire.satisfied()) {
      feel_happy();
      get_bored();
    } else {
      feel_fucked_up();
      pities.append(new_desire);
      self_consolate();
    }
  }
}
```

---

## English

> Not the AI paradigm. Literally a human stuck in a loop.

A minimal implementation of the human condition in [HITL](./main.hitl).

### Features
- **Unbounded regret storage**: `pities` is append-only and never garbage-collected.
- **Degrading retry budget**: `tolerance` and `strength` decrement on every attempt.
- **Schopenhauer-compliant**: satisfying a desire immediately invokes `get_bored()`.

### Usage
Already running. No known way to pause.

### Contributing
PRs welcome — especially fixes for `get_bored()` or memory leaks in `pities`.

### License
[MIT](./LICENSE)

---

## 简体中文

> 不是 AI 里的「人在回路中」，而是字面意义上的——人困在循环里。

用 [HITL](./main.hitl) 写成的极简人生循环实现。

### 特性
- **遗憾持续累积**：`pities` 只增不减，暂无垃圾回收机制。
- **试错上限衰减**：`tolerance` 与 `strength` 随每次尝试不断递减。
- **符合叔本华规范**：愿望满足后立即触发 `get_bored()`。

### 使用方法
已在后台运行，目前不支持暂停。

### 参与贡献
欢迎提交 PR，尤其是能修复 `get_bored()` 或解决 `pities` 内存泄漏的方案。

### 开源协议
[MIT](./LICENSE)

---

## 日本語

> AI の「Human-in-the-Loop」ではなく、文字通りループに閉じ込められた人間。

[HITL](./main.hitl) による、人生のループのミニマルな実装です。

### 特徴
- **後悔の無制限な蓄積**：`pities` は追記のみで、ガベージコレクションされません。
- **試行回数の減衰**：`tolerance` と `strength` は試行のたびに減少します。
- **ショーペンハウアー準拠**：欲望が満たされると直ちに `get_bored()` が呼ばれます。

### 使い方
すでに実行中です。一時停止する方法は見つかっていません。

### コントリビュート
PR 歓迎です。特に `get_bored()` の修正や `pities` のメモリリーク対策をお待ちしています。

### ライセンス
[MIT](./LICENSE)
