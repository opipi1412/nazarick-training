NAZARICK TRAINING v7

更新内容
- ホーム画面のチャット入力欄とチャット処理を削除
- アルベドの静止画像タップによる既存のタッチ音声（audio/21.m4a～28.m4a）再生を維持
- トレーニング画面にインターバルタイマーを追加（60/90/120/150/180秒、開始・一時停止・リセット）
- 選択した種目の直近の記録を表示
- 既存の筋トレ履歴・身体データのlocalStorageキー（iron_sessions / iron_bodies）を維持

GitHub Pagesへの反映
1. ZIPを解凍し、index.html と assets フォルダをリポジトリ直下へアップロードして上書きしてください。
2. 既存の audio フォルダは削除・置換しないでください。音声ファイルはZIPに含めていません。
3. 同じiPhone・同じブラウザの保存データは、同じサイトURLで使う限り引き継がれる想定です。作業前に設定画面からJSONバックアップを推奨します。

注意
- 既存の筋トレ記録は iron_sessions / iron_bodies に保存されています。
- 本ZIPはHTML/CSS/JavaScriptの構成チェックを行っていますが、GitHub Pagesへの公開反映やiPhone実機での動作は未確認です。
