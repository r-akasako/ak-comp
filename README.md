# AK Comp

タイプを選んで、つまみを 1 つ回すだけの、**無料のコンプレッサー**です。
DAW で使うプラグイン（VST3 / Audio Units）です。リミッターもいつも効いているので、音の山が大きくなりすぎる心配がありません。

![AK Comp の画面](images/ak-comp.png)

## ダウンロード

| | 入っているもの | 対応 |
|---|---|---|
| **[Windows 版](https://github.com/r-akasako/ak-comp/releases/latest/download/AK-Comp-Windows.zip)**（約 4.5 MB） | VST3 | Windows 10 / 11（64 ビット） |
| **[Mac 版](https://github.com/r-akasako/ak-comp/releases/latest/download/AK-Comp-Mac.zip)**（約 16 MB） | VST3・Audio Units | macOS 11 以降（Intel / Apple シリコン） |

単体で動くアプリはありません。
Mac 版は、自動検査で動作を確かめていますが、実際の Mac の DAW ではまだ確認できていません。
うまく動かないときは、[Issues](https://github.com/r-akasako/ak-comp/issues) から教えていただけると助かります。

## 使い方

1. タイプを選びます
2. 真ん中のつまみを右に回します。**REDUCTION（音を下げている量）が 3～6 dB 動くあたり**が目安です

| タイプ | 向いている音 | 効き方 |
|---|---|---|
| **Clean** | 何にでも | 音色を変えずに、音の大きさを揃えます |
| **Vocal** | 歌や語り | なめらかに揃えて、少し温かい音にします |
| **Punch** | ドラムやベース | 音の出だしを残して、力強くします |
| **Glue** | まとめた音や曲全体 | ゆっくり軽く押さえて、一体感を出します |
| **Crush** | 荒々しくしたい音 | 思いきりつぶします |

- **音量はあまり変わりません**：つまみを回しても全体の音量が大きく変わらないので、効き方だけを聴き比べられます
- **リミッターはいつもオン**：音の山を -1 dB で止めます。止めている間は、オレンジに光ります
- メーターが動かないときは、つまみをさらに回すか、入る音を大きくしてください
- つまみは、ダブルクリックで 0 に戻ります

## インストール

### Windows

1. DAW を閉じます
2. ダウンロードした ZIP を右クリックして「すべて展開」を選びます
3. **AK-Comp-Setup.exe** を実行します
4. 「Windows によって PC が保護されました」と出たら、**「詳細情報」→「実行」** を押します
5. 画面の案内に沿って進めます。場所は、通常はそのままで大丈夫です
6. DAW を開き、エフェクトの一覧から AK Comp を選びます。ブランド名は AK Soft と表示されます。出てこないときは、プラグインを再スキャンしてください

### Mac

1. DAW を閉じます
2. ダウンロードした ZIP を開き、**AK-Comp.pkg** をダブルクリックします
3. 開けないという表示が出たら、その表示を閉じます
4. **「システム設定」→「プライバシーとセキュリティ」** を開き、下のほうにある **「このまま開く」** を押します
5. 画面の案内に沿って進めます
6. DAW を開き、エフェクトの一覧から AK Comp を選びます。出てこないときは、プラグインを再スキャンするか、Mac を再起動してください

### 警告が出る理由

個人制作の無料ソフトなので、有料の「発行元の署名」や「Apple の公証」をつけていません。そのため、Windows と Mac は「発行元を確認できないソフト」として警告を出します。
安全のため、必ずこのページからダウンロードしてください。ファイルが本物かどうかは、[配布ページ](https://github.com/r-akasako/ak-comp/releases/latest)に載せている SHA-256 の値でも確かめられます。

## 動作環境

- Windows：Windows 10（バージョン 1607 以降）または Windows 11 の 64 ビット版と、VST3 に対応した 64 ビットの DAW
- Mac：macOS 11 以降（Intel / Apple シリコン）と、VST3 または Audio Units に対応した DAW
- 音の遅れは約 3.5 ミリ秒です（48 kHz のとき）。再生のときは DAW が自動で揃えます

## ほかのソフト

[AK Soft のホームページ](https://r-akasako.github.io/)で、全部のソフトをまとめて見られます。

- [AK Piano](https://github.com/r-akasako/ak-piano)：無料のピアノ音源
- [AK Reverb](https://github.com/r-akasako/ak-reverb)：歌と各楽器用のプリセットが 107 種類入った、無料のリバーブ
- [AK Master](https://github.com/r-akasako/ak-master)：曲全体に入れるだけで、音を整えてちょうどいい音量にする、無料のマスタリング用エフェクト
- [AK Crazy FX](https://github.com/r-akasako/ak-crazy-fx)：音をめちゃくちゃに変える飛び道具を 15 個集めた、無料のエフェクト集
- [AK Pump](https://github.com/r-akasako/ak-pump)：曲のテンポに合わせて音量を動かし、ダンス曲のような「うねり」を付ける、無料のエフェクト
- [AK Sound Position](https://github.com/r-akasako/ak-sound-position)：楽器が部屋のどこで鳴っているかを、絵を見ながら決める、無料のエフェクト
- [AK Noise Editor](https://github.com/r-akasako/ak-noise-editor)：録音に入ったノイズを、絵で見つけて取る、無料のアプリ（DAW はいりません）

## 権利について

AK Comp は R.Akasako が制作した無料のソフトです。
組み込んでいるソフトウェア部品のライセンスは [LICENSES.txt](LICENSES.txt) に書いてあります。
ロゴの文字は、書体 Outfit（Copyright 2021 The Outfit Project Authors、SIL Open Font License 1.1）をもとに作りました。

このソフトは現状のまま提供します。使用したことで生じた損害について、制作者は責任を負いません。

VST は Steinberg Media Technologies GmbH の登録商標です。
