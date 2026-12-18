<!-- 中文说明见 CONTRIBUTING.zh.md。English contributors: fill the same sections in English. -->

## 改了什么 / What changed

<!-- 先写行为，再写主要档案。修 issue 的写 Fixes #编号。规则类请写原书出处（书名＋页码）。
The behaviour first, then the main files. Link the issue it fixes, if any. -->

## 怎么验证的 / How it was verified

<!-- 测试、截图（改画面附前后对比）、跟原书或原版怎么比对。资料测试需要 config/local.json，CI 会跳过，请写有没有在本机跑。
Tests, a capture or screenshots, and for behaviour changes how the original behaves (parity suite, visual
scene or your own comparison). Data tests need config/local.json and are skipped in CI; say if you ran them. -->

## 还没做的 / Not matched yet

<!-- 跟原书或原版还有差的地方、没归进的分类（建角、作弊台、手册、商店等）、待配号的编号；没有就写「无」。
Anything that still differs from the original, or "nothing". -->

## 勾选清单 / Checklist

- [ ] `dotnet format whitespace OpenWinter.slnx`、`dotnet build OpenWinter.slnx`、`dotnet test tests\OpenWinter.Tests` 都通过
- [ ] 新增或改动的玩家可见字串，已在同一个 PR 补 `localization/cn.tsv` 简体译文（没有改字串就勾）
- [ ] 改了效果的能力、法术，游戏内说明已同步改（写出实际效果，不写「同原版」）
- [ ] 没有游戏资产或从游戏解包的档案；没有 PRC8、CEP、Project Q 的档案
- [ ] 代码是我自己写的（见 docs/METHODOLOGY.md）；用 AI 写的部分我自己跑过、看懂
- [ ] 新编号（专长、法术、职业、特效、2DA 列号、FORK_API）已由维护者配号，或已在上面标「待配号」
- [ ] 档案是 UTF-8、LF 换行
