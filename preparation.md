# Preparation

## Tag images by wd1.4 tagger

学習データにタグをつけキャプションを作成する

![](./images/wd14_tagger.jpg)

### Options

参考：[WD14Taggerによるタグ付け](https://github.com/kohya-ss/sd-scripts/blob/main/docs/wd14_tagger_README-ja.md)

- train_data_dir
  - 学習画像データのディレクトリ
- repo_id
  - ugging Faceのwd14 taggerのリポジトリID
  - 参考1：[Smiling Wolf Tag Models](https://huggingface.co/SmilingWolf)
  - 参考2：[taggerモデルによる違い](https://note.com/den2_nova/n/n67e0e3f200bb)
- model_dir
  - wd14 taggerのモデルをダウンロードするディレクトリ
- force_download
  - wd14 taggerのモデルを再ダウンロード
- batch_size
  - 一度に処理する画像の数
  - デフォルトは1
  - VRAMの容量に応じて増減させる
- max_data_loader_n_workers
  - DataLoader の最大ワーカー数
  - このオプションに 1 以上の数値を指定すると、DataLoader を用いて画像読み込みを高速化
  - 未指定時は DataLoader利用しない
- caption_extension / caption_extention
  - キャプションファイルの拡張子
  - デフォルトは`.txt`
- thresh
  - 出力するタグの信頼度の閾値
  - デフォルトは0.35
  - 値を下げるとより多くのタグが付与されるが精度は下がる
- general_threshold
  - 一般タグの信頼度の閾値
  - 省略時は`--thresh`と同じ
- character_threshold
  - キャラクタータグの信頼度の閾値
  - 省略時は`thresh`と同じ
- recursive
  - 指定したフォルダ内のサブフォルダも再帰的に処理
- remove_underscore
  - 出力するタグからアンダースコアを削除
- debug
  - デバッグモード
  - 指定するとデバッグ情報を出力
- undesired_tags
  - 出力しないタグを指定
  - カンマ区切りで複数指定可能
- frequency_tags
  - タグの頻度を出力
- onnx
  - ONNXを使用して推論
  - TensorFlowはデフォルトでインストールされない為、`チェック必須`
- append_tags
  - 既存のタグファイルにタグを追加
- use_rating_tags
  - タグの最初にレーティングタグを出力
- use_rating_tags_as_last_tag
  - タグの最後にレーティングタグを追加
- character_tags_first
  - キャラクタータグを最初に出力
- always_first_tags
  - あるタグが画像に出力されたとき、そのタグを最初に出力するタグを指定
  - カンマ区切りで複数指定可能
- caption_separator
  - デフォルトは`,`
- tag_replacement
  - タグの置換を行う
  - 例：tag1,tag2; tag3,tag4 のように指定
  - `,`および`;`を使う場合は`\`でエスケープ
- character_tag_expand
  - キャラクタータグのシリーズ名を展開
