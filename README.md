# Riku0370

画像認識と言語モデルを学んでいる大学生です。PythonとPyTorchを使って、モデルの学習から、予測結果を確認できるWebアプリの開発まで取り組んでいます。

## [AI Judge](https://github.com/Riku0370/AI_judge) ｜ 画像分類と判定結果の可視化

実写とAI生成画像を分類するアプリを開発しました。判定が正しかったかをあとから検討できるように、元画像とGrad-CAMを並べて表示し、過去の結果を検索できるようにしました。

| AI生成の入力画像 | モデルが反応した領域 |
| :---: | :---: |
| [![海辺の猫のAI生成画像](https://raw.githubusercontent.com/Riku0370/AI_judge/main/docs/coast-cat.jpg)](https://github.com/Riku0370/AI_judge#判定例) | [![同じ画像にGrad-CAMを重ねた例](https://raw.githubusercontent.com/Riku0370/AI_judge/main/docs/coast-cat-gradcam.jpg)](https://github.com/Riku0370/AI_judge#判定例) |

検証データでの最高正解率は**88.37%**でした。一方、この猫の画像ではモデルが高いスコアで「実写」と誤判定しました。[判定例と考察](https://github.com/Riku0370/AI_judge#判定例)に、スコアやヒートマップから何が読み取れるかをまとめています。

**PyTorch · ResNet50 · FastAPI · SQLite · JavaScript**

[推論と可視化のコード](https://github.com/Riku0370/AI_judge/blob/main/backend/model_service.py) · [Web API](https://github.com/Riku0370/AI_judge/blob/main/app.py) · [学習ログ](https://github.com/Riku0370/AI_judge/blob/main/docs/training-history.csv)

## [GPT-2型言語モデル](https://github.com/Riku0370/LLM) ｜ 自己注意機構の実装と学習実験

短い英語の物語から次のトークンを予測するモデルを、自己注意機構から実装しました。学習の途中で検証損失が上昇したため、学習率を3分の1に下げて比較しました。

[![学習率を変えた2回の実験の検証損失](https://raw.githubusercontent.com/Riku0370/LLM/main/GPT-2/docs/validation-loss.png)](https://github.com/Riku0370/LLM)

同じ33,510ステップ時点で、検証損失は学習率0.0003で**3.572**、0.0001で**1.958**でした。各条件1回の比較です。

**Python · PyTorch · Transformer · TinyStories**

[自己注意機構](https://github.com/Riku0370/LLM/blob/main/GPT-2/attention.py) · [学習ループ](https://github.com/Riku0370/LLM/blob/main/GPT-2/train.py) · [CPUで試す](https://github.com/Riku0370/LLM/tree/main/GPT-2)
