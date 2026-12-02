# CLAUDE.md

## だいきとの話し方・作業のしかた
- ユーザーは「だいき」と呼ぶ。返事は砕けた日本語。専門用語・カタカナIT用語は使わず、かんたんに説明する。作戦は自分から提案する。
- クオリティは下げずに容量を節約する:
  - 無駄に重い作業をしない。頼まれない限り、大きいファイルを丸ごと読まない・出力しない。grep や行範囲で必要な所だけ読む。
  - 画像やスクショは、くり返し読み込まない。
  - 大きい作業の前は、先に一言聞いてから動く。
  - 会話が長くなったら (長い作業がひと区切りついた時、大きいファイルや画像をたくさん読んだ時)、返事の最後に「/compact をおすすめ」か「新しいセッションに切り替えをおすすめ」と一言添える。
  - 作業がひと区切りついたら、続きに必要なことをこのファイルの「いまの状況」に書いておく。
- APIキーは ai-society/config/settings.local.json だけに置く (gitignore 済み)。コミット・表示しない。
- ブランチ: `claude/minecraft-9-ai-society-fdttk2`

## プロジェクト: ai-society/ (マイクラJavaの自律AI社会)
- 11人の住人 (characters/*.json、VOICEVOX/ゆっくり声)。体はルール (src/body, Mindcraft由来)、頭はLLM (だいきのPCではGemini無料枠)。
- 主なファイル: src/main.js (起動)、src/agent/agent.js (住人本体・会話)、src/agent/bodyActions.js (行動)、src/agent/experience.js (経験の記憶)、src/agent/prompts.js、src/society/floor.js (だいきの発言の受け答え)、src/society/settings.js (設定の本)、src/llm/client.js (Gemini・予備モデル切替)。
- テスト: `cd ai-society && npm test` (66件)。
- テスト用サーバー (コンテナ内、再起動で消える): /tmp/claude-0/paper, ポート25566, コンソールは fifo /tmp/claude-0/paper/cmd。
  起動: `cd /tmp/claude-0/paper && nohup sh -c 'tail -f cmd | java -Xms512M -Xmx2G -jar paper.jar nogui > server.log 2>&1' &`
  住人: `AI_SOCIETY_CMD_FIFO=/tmp/claude-0/paper/cmd node src/main.js --mock --agents Kiritan --port 25566 --db /tmp/claude-0/v.db --no-voice --no-voice-in`
  main.js は同時に1つだけ (2つだと二重ログイン・DBロック)。

## いまの状況 (2026-12-01)
- いま有効な住人は5人 (きりたん・めたん・ずんだもん・ナースロボ・ずん子、characters/*.json の enabled)。スキンがあるのは きりたん・めたん・ずんだもん・ナースロボ・ずん子 (ai-society/skins, 出どころは skins/CREDITS.md)。
- 直近で直したこと: 話しかけたときの無反応→まとめ返事、「ものください」で渡す、もらってない物を言わない、自分から話しかける、設定の本、死に際のひとこと・目撃反応・経験の記憶。
- 進捗 (advancement) はマイクラ標準でチャットに出ている。住人が自分でひとこと言う機能は「いる？」と聞いて返事待ち。
- 次にやること: だいきのPCでGeminiで動かした結果を待つ (おかしければログをもらう) → 5人で様子を見る → 全11人。
- 余裕があれば: 夜のモブ強化、昼に燃えないモブ、ドアを壊すゾンビ、畑の高速化 (参考動画メモ docs/参考動画メモ.md)。
