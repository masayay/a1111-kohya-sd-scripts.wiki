# Networks

## Check lora weights

Loraの各階層のweights(重み)を調査する

![](./images/check_lora.jpg)

### オプション

- file
  - 解析したいLoraファイル名

## Resize lora

作成したLoraのランクを変更する

![](./images/resize_lora.jpg)


### オプション

- save_precision
  - fp16やbf16を選択
  - ※floatは容量が大きくなりやすい
- new_rank
  - 新しいランク(dim)値（8,16,32等）
- new_conv_rank: 空でもOK
- save_to
  - 保存ファイル名
- モデル
  - 変換前のLoraファイル
- device
  - `cuda`等
- verbose
  - 詳細ログを出力する場合チェック
- dynamic_method
  - 参考：[dynamic-methodを使用したLoRAリサイズの実験例](https://note.com/tamama_1sann2sp/n/n09636fb4766a)

