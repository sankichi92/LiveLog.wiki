[京大アンプラグド](http://ku-unplugged.net/)の後輩プログラマを読者に想定して書いています。

LiveLog を改善したい，バグを直したい，新機能をつけたいという場合は以下を参考にしてください。

ただ，全てをこなす必要はありません。気軽にプルリクエストを送ってください！

## Step 0. Gitter のチャットルームに参加する

https://gitter.im/ku-unplugged-livelog/Lobby

上記のリンクから LiveLog のチャットルームに参加できます。
ここで何でも気軽に相談してください！

## Step 1. Git と GitHub を使う

LiveLog のコードは [Git](https://git-scm.com/) で管理され，[GitHub](https://github.com/) にホスティングされています。LiveLog に自分の書いたコードを加えるには，これらのツール・サービスを使う必要があります。

Git と GitHub を勉強するのには，以下のリンクがおすすめです。

- [サルでもわかるGit入門](http://www.backlog.jp/git-guide/)
- [大塚弘記『GitHub実践入門』](http://amzn.to/2gBtlRK)
- [Pro Git 2nd Edition](https://git-scm.com/book/ja/v2)

私はこれらで勉強しましたが，他にもたくさんの Git に関する入門者向けページがあります。

なんとなく Git や GitHub が分かったら，以下を実践してみてください。

1. LiveLog を fork する
2. LiveLog をローカルに clone する
3. `remove-txt-from-license` ブランチを作成して checkout する
4. `LICENSE.txt` の拡張子 `.txt` を外し `LICENSE` に名前を変更する
5. commit する
6. `remove-txt-from-license` ブランチを fork したリポジトリに push する
7. pull request をオリジナルのリポジトリに送る

## Step 2. Ruby と Ruby on Rails を学ぶ

LiveLog は，主に プログラミング言語 [Ruby](https://www.ruby-lang.org/ja/) で [Ruby on Rails](http://rubyonrails.org/) というフレームワークを使って書かれています。また，テストには [RSpec](http://rspec.info/) と [Capybara](http://teamcapybara.github.io/capybara/) を，HTML の記述には [Haml](http://haml.info/) を，フロントエンドフレームワークには [Bootstrap](http://getbootstrap.com/) を利用しています。

これらを勉強するのには，以下のリンクがおすすめです。

1. [Ruby on Rails チュートリアル](http://railstutorial.jp/)
2. [About Rails at Cookpad Summer Intern 2016](https://speakerdeck.com/moro/about-rails-at-cookpad-summer-intern-2016-day1)
3. [Ruby on Rails ガイド](http://railsguides.jp/)

[Rails チュートリアル](http://railstutorial.jp/)で Ruby や Ruby on Rails，テスト（と Bootstrap）について一通り勉強したのち，[moro さんのスライド](https://speakerdeck.com/moro/about-rails-at-cookpad-summer-intern-2016-day1)で復習しつつ RSpec + Capybara, Haml を勉強するという流れが良いと思います。[Rails ガイド](http://railsguides.jp/)は，リファレンスとして Rails をもっと詳しく勉強したい時に利用します。Ruby に関しては，単体で勉強しても良いですが，これらをこなす中で分からないところを調べるだけでも，十分書けるようになります。

なんとなく Ruby on Rails が分かったら，https://github.com/sankichi92/LiveLog/issues/45 あたりの手軽な Issue に取り組んでみてください。

## Step 3. LiveLog の開発に参加する

LiveLog へのプルリクエストを楽しみにしています！

新機能等のアイデアがなければ，[Issues](../issues) を片付けてもらえると助かります！
