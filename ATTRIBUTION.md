# 署名要求（Attribution）

OpenWinter 中文社区维护版（本分叉）以 GNU 通用公共许可证第 3 版（[LICENSE](LICENSE)）授权。
依 GPLv3 第 7 条 b 款，本分叉的著作权人对**本分叉新增的部分**附加以下条款（“要求保留指定的合理法律声明或作者署名”）：

1. 分发本分叉或其任何修改版时，必须保留程序在主菜单底部、关于页（制作人员）与加载画面显示的开发人员署名
   「中文社区维护、职业拓展包作者：飛天小古」「回合制、博德之门1重置开发者：拳白」与社区贡献者名单（以制作人员页所列为准）。不得删除、替换、遮盖，
   也不得改成他人的名字。
2. 本机版程序显示的玩家群信息（群名与群号）也必须原样保留。公开版程序本身不含群号，这一条对公开版不适用。
3. 修改版必须另起名称或注明“修改版”，不得让人误以为是原作者发布的版本（GPLv3 第 7 条 c 款）。
4. 这些附加条款只适用于本分叉新增的部分。上游 OpenWinter（Copyright © 2026 Ambitosis and the OpenWinter contributors）
   的代码仍只按 GPLv3 原文授权。

署名写死在程序里（`client/UI/Nui/Model/ForkAttribution.cs`），不读翻译表、2DA、TLK 或设置档，显示前会核对 SHA-256，
文字被改动时显示原文。这只能防止改文字档这类简单篡改；具有约束力的是上面的授权条款。

---

Attribution (English summary): under GPLv3 section 7(b), redistributions of this fork or modified versions must keep the
developer credits "飛天小古" (Chinese community maintainer, class expansion pack author) and "拳白" (turn-based mode and
Baldur's Gate 1 remake developer) and the list of community contributors shown in the main menu, the credits page and the
loading screen; the local edition's player-group information must be kept as shown. Modified versions must be marked as
such (section 7(c)). These terms cover only the material this fork adds; upstream OpenWinter code stays under plain GPLv3.
