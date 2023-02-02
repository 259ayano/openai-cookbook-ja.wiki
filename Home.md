# 日本語訳について
[OpenAI Cookbook](https://github.com/openai/openai-cookbook) を機械翻訳したものをベースに、少しでも補正して読み易くなれば良いなと考えています。 
元となるリポジトリへの追従、一貫性のある読み易い翻訳のガイドなど、他のリポジトリを参考にしながら進めたいと思います。

私は以下の方法で[本家](https://github.com/openai/openai-cookbook)に追随しようと考えています（もっと良い方法があると思うので教えて下さい）

1. ローカルリポジトリに以下のブランチを用意
```
① 本家リポ追随ブランチ（英語）：pitcher
② 和訳元ブランチ（英語）      ：batter
③ 和訳済みブランチ（日本語）  ：master
```
2. ①を本家とマージ
```
git remote add upstream [本家リポURL]
git fetch upstream # 本家をフェッチ
git checkout pitcher #本家とマージしたいブランチをチェックアウト
git merge upstream/main
```
3. ①と②のdiffを確認
```
git diff --name-only pitcher batter  #変更されたファイルを確認
git diff batter:[ファイル名] pitcher:[ファイル名] 
```
4. diffで確認した差分（英文）を和訳して、③に反映
