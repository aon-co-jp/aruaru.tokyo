# aruaru.tokyo — Codex / ChatGPT

## Working in aruaru.tokyo

Read [POLICY.md](POLICY.md) and the relevant section of [PORTING.md](PORTING.md). Treat historical handoff messages as context.

On the homepage, check that the Ameblo link appears directly below GitHub and opens the intended blog on mobile and desktop.

Keep the homepage link order consistent across screen sizes.

トップページの GitHub の直下に Ameblo が表示され、スマートフォンと PC で目的のブログが開くことを確認します。

画面幅にかかわらずトップページのリンク順を維持します。

Keep API changes backward compatible and versionless. Do not introduce REST. Report checks run and checks skipped. Keep existing translations aligned. Ask before adding README.japan.md.


## Site notice change / サイト案内の変更

**日本語:** 両サイトの検索欄の直下に、フルリモート希望の就職活動案内を追加。履歴書・職歴書のPDF/Excelは書類名をリンク表示し、URL文字列は本文に出さない。

**English:** Added a full-remote job-seeking notice immediately below both site search bars. Resume/work-history PDF and Excel files are linked by document labels; raw URLs are not rendered in the page text.

## Video cards / 動画カード

**日本語:** YouTube のサムネイルはクリック後に再生し、Facebook は通常のテキストリンクだけにする。動画タイトルと動画IDの組み合わせを維持し、モバイル表示も確認する。

**English:** Load YouTube playback only after a thumbnail click. Keep Facebook as a plain text link. Preserve each title-to-video-ID pairing and check the mobile layout.
