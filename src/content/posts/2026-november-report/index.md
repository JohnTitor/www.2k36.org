---
published: 2026-12-04
title: "2026年11月のOSS活動報告"
tags: ["report"]
description: "notify v9.0.0のリリースやrust-phfの双方向マップの実装など、@JohnTitorの2026年11月のOSS活動をまとめました。"
category: "report"
image: ""
draft: false
lang: "ja"
---

## 11月の活動

- コミット: 193
- PR: 62
- PR review: 96
- issue: 1

個別のPRやIssueは[GitHubの11月の活動履歴](https://github.com/JohnTitor?tab=overview&from=2026-11-01&to=2026-11-30)からたどれます。

## プロジェクト別の活動

### notify

最初のリリース候補版から10か月を経て、11月21日に[notify v9.0.0](https://github.com/notify-rs/notify/releases/tag/notify-9.0.0)をリリースしました。
あわせて `notify-debouncer-mini` と `notify-debouncer-full` も0.8.0になりました。
APIの変更点やv8からの移行例は[リリース記事](/posts/notify-v9/)にまとめています。

RCで時間をかけて諸々見直していったのもあって、今年の中でも気合を入れたOSS活動の一つです。
[crates.io](https://crates.io/crates/notify)見るとちょっとずつ使われてきてますね、嬉しみ。

こういうcrateもforkばかり使われるようになったり、独自実装になったり、だんだん使われなくなっていくのでしょうかね。
実際どうなるかはわかりませんが、使っていただけているうちは精一杯メンテしたいと思います。

### Rust

9月に出したPRがマージされ、rustcに[`#[lint::c_buffer_length(pointer, length)]`](https://github.com/rust-lang/rust/pull/162565)が入りました。
このattributeでバッファを指す引数と長さを表す引数を対応付けると、rustcは前者が生ポインタ型、後者が整数型であることをlintingしてくれるようになります。
当初の実装とはちょっと方針が変わったのですが、他のメンテナの方に諸々サポートしていただきました。感謝。
また関連PRとして、[エラーメッセージでその引数の宣言箇所を示すPR](https://github.com/rust-lang/rust/pull/166689)も出しました。

libcでは以下の2つのPRを投げました:

- [Unix向けに`tzset()`のバインディングを追加](https://github.com/rust-lang/libc/pull/5792)
- [CIで使うmuslツールチェーンが`-static-pie`を受け付ける](https://github.com/rust-lang/libc/pull/5779)

特に後者は結構曲者で、musl-libcが特定のフラグを認識してくれないのを必死にデバッグしてました。
見たところupstreamにはfixが入ってなさそうなのでよく見つつそちらも対応したいな～と考えています。

レビューしたPRはrust-lang/libcで41件、rust-lang/rustで26件でした。

### rust-phf

notifyが一段落ついたので次はphfのmajor releaseを考えています。

まず、SipHashを[アーキテクチャによらず同じハッシュ値を返す自前の実装](https://github.com/rust-phf/rust-phf/pull/480)に置き換えました。
色々と既存の*hash crateを見て回ったのですが、速くなるだけでなくハッシュ関数に手を入れなければテーブルの生成結果が変わらないこと、それがアーキテクチャによらないこと、などのphfから見た要件を完璧に満たしてくれるものはありませんでした。
そこで既存のハッシュ関数のいいとこ取りをした関数を独自に実装する方針を採っています。

また、CHD方式では大きなテーブルの生成が以前より遅くなっていたので、空きスロットを探す順序を変えました。
400万個の`u64`キーを使ったベンチマークでは、[テーブルの生成時間が108.6秒から1.0秒に短縮されました](https://github.com/rust-phf/rust-phf/pull/483)。big win。

機能追加の面では、1対1の対応を静的な双方向マップとして定義できる[`phf_bimap!`](https://github.com/rust-phf/rust-phf/pull/487)を追加しました。
たとえばHTTPステータスを`404 => "Not Found"`と一度書けば、コードから文字列を、文字列からコードを引けます。

とはいえ最近はあまりphfに手を付けられておらず、notifyのfollow-upもちょこちょこあるのでそちらに集中しています。
落ち着いたら再開する予定です。

### その他のプロジェクト

- mach2では、[バインディングとCIをAppleの27.2 SDKに合わせて更新するPR](https://github.com/JohnTitor/mach2/pull/101)を出しました。
- synでは、[組み込みの式と型で新しい`k#`構文をパースできるようにする変更](https://github.com/dtolnay/syn/pull/2092)を提案しました。
- Open Collectiveには、[経費申請の招待メールの件名で支払う側と受け取る側が逆になっている問題](https://github.com/opencollective/opencollective/issues/9130)を報告しました。

## 活動へのご支援

私のOSS活動が個人の開発や仕事で役に立っていたら、[GitHub Sponsors](https://github.com/sponsors/JohnTitor)から応援していただけるとうれしいです。
