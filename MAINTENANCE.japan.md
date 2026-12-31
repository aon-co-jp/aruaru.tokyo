# メンテナンス説明書

このファイルは `tools/update_maintenance.py` が自動で作ります。手で直すのは「メモ」の欄だけにしてください。英語版: [MAINTENANCE.md](MAINTENANCE.md)

## 分担

- **HTML・CSS・JavaScript**: 画面の文章、写真、YouTube
- **Rust + Poem**: 自動収集、ログイン、データベース、AI

## 文章の直し方

1. 直したい文章の一部で、リポジトリ内を検索します。
2. 下の表で、HTML ファイルか Rust の中かを確かめます。
3. タグ(`<p>` や `<a href=...>`)は残して、間の文章を直します。
4. Rust の中の文章は `r#"` から `"#` までの間だけを直します。
5. **HTML も Rust に組み込まれるため、反映にはビルドと配備が必要です。VPS ではビルドしません。**

## YouTube(サムネイルをクリックして再生する見本。`VIDEO_ID` を入れ替える)

```html
<a href="https://www.youtube.com/watch?v=VIDEO_ID"
   onclick="this.outerHTML='<iframe src=&quot;https://www.youtube-nocookie.com/embed/VIDEO_ID?autoplay=1&quot; allow=&quot;autoplay; fullscreen&quot; style=&quot;width:100%;aspect-ratio:16/9;border:0&quot;></iframe>';return false">
  <img src="https://i.ytimg.com/vi/VIDEO_ID/hqdefault.jpg" width="480" height="360" loading="lazy" alt="play video" style="max-width:100%;height:auto">
</a>
```

写真は `width` と `height` を書くと、スクロール中のずれやちらつきが減ります。

## 文章の場所 (20)

| 名前 | 場所 | 種類 |
|---|---|---|
| `AI_DRIVEN_RESEARCH_HTML` | `src/main.rs` 62 行目 | Rust の中 |
| `ONLINE_LEARNING_HTML` | `src/main.rs` 71 行目 | Rust の中 |
| `AUDIO_RECOMMENDATIONS_HTML` | `src/recommended_audio.html` | HTML ファイル |
| `TOP_VIDEO_HTML` | `src/main.rs` 89 行目 | Rust の中 |
| `SITE_SEARCH_HTML` | `src/site_search.html` | HTML ファイル |
| `JOB_SEEKING_HTML` | `src/main.rs` 186 行目 | Rust の中 |
| `YF23_VIDEOS_HTML` | `src/yf23_videos.html` | HTML ファイル |
| `GITHUB_LINE_HTML` | `src/main.rs` 192 行目 | Rust の中 |
| `SMARTPHONE_LINK_HTML` | `src/main.rs` 210 行目 | Rust の中 |
| `EASYWEB_LINE_HTML` | `src/main.rs` 211 行目 | Rust の中 |
| `SMARTPHONE_CORNER_HTML` | `src/main.rs` 213 行目 | Rust の中 |
| `TOP_VIDEO_REST_HTML` | `src/main.rs` 377 行目 | Rust の中 |
| `AEON_TRAINING_HTML` | `src/main.rs` 665 行目 | Rust の中 |
| `TOP_INTRO_HTML` | `src/main.rs` 710 行目 | Rust の中 |
| `GOV_LINE_HTML` | `src/main.rs` 720 行目 | Rust の中 |
| `TOP_VIDEO_HTML_B` | `src/main.rs` 724 行目 | Rust の中 |
| `LAWN_HTML` | `src/main.rs` 2418 行目 | Rust の中 |
| `AMP_LINK_HTML` | `src/main.rs` 2438 行目 | Rust の中 |
| `HITACHI_VIDEOS_HTML` | `src/hitachi_videos.html` | HTML ファイル |
| `LAWN_LINK_HTML` | `src/main.rs` 2440 行目 | Rust の中 |

## ページの部品

| ファイル | 行 | YouTube |
|---|---|---|
| `src/ai_power_en.html` | 89 | 0 |
| `src/ai_power_japan.html` | 80 | 0 |
| `src/hitachi_videos.html` | 198 | 40 |
| `src/recommended_audio.html` | 24 | 0 |
| `src/site_search.html` | 41 | 0 |
| `src/yf23_videos.html` | 73 | 18 |
| `static/app.js` | 124 | 5 |
| `static/diet.js` | 50 | 0 |
| `static/help.html` | 44 | 0 |
| `static/k.html` | 114 | 1 |
| `static/meta-index.js` | 37 | 0 |
| `static/p.html` | 114 | 1 |
| `static/style.css` | 86 | 0 |

## Rust のファイル

| ファイル | 行 | 役割(名前から推定) |
|---|---|---|
| `src/i18n.rs` | 376 | 多言語 |
| `src/main.rs` | 2555 | サーバー本体と、まだ中にある文章 |
| `src/meta_index.rs` | 588 | データ・索引 |

## メモ

<!-- notes:begin -->
(ここに書いた内容は自動更新でも残ります)
<!-- notes:end -->
