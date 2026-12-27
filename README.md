# cover-index

曲名・アーティスト名・アルバム名から、MusicBrainz のリリース番号（MBID）を引くための索引です。
Cover Art Archive でカバー画像を探すために使います。ファイルは [Releases](../../releases) にあります。

- 画像、曲名、アーティスト名は入っていません。名前は元に戻しにくい短い値（ハッシュ）に変えてあります。
- 個人の再生履歴など、利用者の情報は入っていません。
- 短い値で照合するので、まれに別のリリースを返します。

| ファイル | 内容 |
|---|---|
| `names.bin` | アーティスト名 → アーティストの番号 |
| `albums.bin` | アルバム名とアーティスト → リリースの通し番号 |
| `songs.bin` | 曲名とアーティスト → リリースの通し番号 |
| `mbid.bin` | リリースの通し番号 → MBID（1件16バイト） |

`mbid.bin` 以外は、先頭に目次があります。HTTP の Range で必要な部分だけを読めます。

## 出典とライセンス

[MusicBrainz](https://musicbrainz.org/) のデータベースのダンプ（2026-12-26）を加工して作りました。
カバー画像の有無の一覧（`mbdump-cover-art-archive`）が CC BY-NC-SA 3.0 US なので、
この索引も [CC BY-NC-SA 3.0 US](https://creativecommons.org/licenses/by-nc-sa/3.0/us/) で配布します。営利目的では使えません。

カバー画像の著作権は、それぞれの権利者にあります。この索引は、画像を使う許諾を与えるものではありません。

MusicBrainz、MetaBrainz Foundation、Cover Art Archive の公式の配布物ではありません。
