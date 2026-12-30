# Big Five → SOUL Tuning

性格傾向テスト（ビッグファイブ系）を入口に、AIエージェントの話し方・提案スタイル（SOUL）の初期設定案を作るスキルです。

カスタマイズに不慣れなユーザーが設定文をゼロから書く代わりに、10〜20問・7段階同意度の簡易質問（または16Personalities等の軸%）から初期値を得て、本人確認と実使用フィードバックで校正します。

## 特徴
- 4文字ラベルではなく軸の%を使う（中央付近は「ブレやすい」と注記し弱めに適用）
- 推定した好みは「推察」と明示し、反映前に必ず本人確認
- ユーザーの明示的好みがテスト結果より常に優先
- 生スコアは原則保存せず、設定文のみ残す。外部送信なし
- デモ版10問（約2分）／公開版20問（約3〜4分）の二段構成

## 使い方
1. `SKILL.md` をエージェントのスキルとして読み込む
2. 10問または20問に回答（文章への同意度を7段階で選択）
3. 生成されたSOUL設定案を確認・修正して承認
4. 1〜2週間後に合っているか確認し校正

## 注意
- 性格判定・適性判定の道具ではありません。初期設定の入口専用です
- 採用・配置など門番用途には使わないでください

---

## English

**Big Five → SOUL Tuning** is an AI agent skill that turns a short Big Five-style personality tendency test into an initial SOUL configuration: how the agent should talk, propose ideas, and keep distance.

Instead of writing persona settings from scratch, new users answer 10–20 statements on a 7-point agreement scale (or paste axis percentages from 16Personalities-style results), review the generated settings draft, and calibrate it with real-use feedback.

### Features
- Uses axis percentages, not 4-letter type labels; mid-range axes (40–60%) are flagged as unstable and applied weakly
- Inferred preferences are labeled as inferences and require user confirmation before applying
- Explicitly stated user preferences always outrank test results
- Raw scores are not stored by default; only the settings text is kept, nothing is sent externally
- Two tiers: 10-question demo (~2 min) and 20-question full version (~3–4 min)

### Usage
1. Load `SKILL.md` as a skill in your AI agent (Muse, Claude, ChatGPT, Codex, etc.)
2. Answer 10 or 20 statements on the 7-point agreement scale
3. Review, edit, and approve the generated SOUL settings draft
4. Recheck after 1–2 weeks of real use and calibrate

### Notes
- This is an onboarding aid, not a personality or aptitude assessment
- Do not use it for hiring, placement, or other gatekeeping decisions

Keywords: Big Five, personality, onboarding, SOUL, persona, AI agent, Muse, personalization

## ライセンス / License
MIT
