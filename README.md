# keirin-expert-pickup

競輪「有識者ピックアップ」データの公開置き場です。
有識者の上がりタイム分析によるフラグデータ（flagValue = 前日の着順 − 上がりタイム順位。+2以上=隠れ好調、−2以下=恵まれ）を日次JSONで置いています。

- `manifest.json`：利用可能な日付の一覧（latest と各日のファイルパス）
- `data/<年>/<日付>/keirin-pickup-YYYYMMDD.json`：注目選手リスト
- `data/<年>/<日付>/keirin-pickup-races-YYYYMMDD.json`：狙えるレースまとめ

閲覧ビューアは manifest.json を読んで日付を切り替えます。
