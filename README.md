# おりほん — プライバシーポリシー（公開用）

iOS アプリ「おりほん」のプライバシーポリシーを GitHub Pages で公開するためのファイルです（Issue #4、2026-12-11 決裁）。

- `goshuin-book` は非公開リポジトリのため、このフォルダの 3 ファイル（`index.html`・`.nojekyll`・この README）を公開リポジトリ（予定：`Hiroto08/goshuin-privacy`）のルートに置き、Pages（main ブランチ／ルート）で配信します。`Hiroto08/random-kana-privacy` と同じ方式です。
- 公開 URL（予定）：`https://hiroto08.github.io/goshuin-privacy/`。App Store Connect にはこの URL を登録し、アプリ内のリンク（`src/lib/links.ts` の `PRIVACY_URL`）も公開後に差し替えます。
- 原稿はリポジトリ直下の `PRIVACY.md`。内容を更新するときは `index.html` の「最終更新日」も書き換えます。

## 公開 URL 確定後の差し替え手順（アプリ内 PRIVACY_URL の 404 対策）
現在の `PRIVACY_URL`（`src/lib/links.ts`）は非公開リポジトリの `PRIVACY.md` を指すため、利用者には 404 になる。提出前に必ず差し替える。
1. 社長が公開リポジトリ `Hiroto08/goshuin-privacy` を作り、このフォルダの `index.html`・`.nojekyll`（空ファイル）・`README.md` をルートに置いて Pages（main／ルート）を有効化する。
2. `https://hiroto08.github.io/goshuin-privacy/` をブラウザで開いて表示を確認する（200、最終更新日が 2026年12月15日 以降）。
3. `src/lib/links.ts` の `PRIVACY_URL` を確定 URL に書き換える（1 行）。`tests/` に URL を直書きしたものがあれば同時に直す（`grep -rn "goshuin-book/blob" src tests docs`）。
4. App Store Connect の「プライバシーポリシー URL」に同じ URL を登録する。`docs/store-listing.md` の末尾の注記も確定 URL に更新する。
5. `PRIVACY.md` を変えたら `index.html` を同内容に揃え、両方の「最終更新日」を更新して、公開リポジトリへ反映する。
