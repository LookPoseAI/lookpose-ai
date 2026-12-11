<div align="center">
  <img src="assets/logo.png" alt="LookPose AI Logo" width="80" height="80" />
  <h1>LookPose AI — 公式ドキュメント・更新履歴・サポート</h1>
  <p><strong>AIファッションポーズ＆コーデ参照スタジオ + Chrome・Edge・Firefox ワンクリックバーチャル試着拡張機能</strong></p>

  <p>
    <a href="README.md">English</a> ·
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="README.zh-TW.md">繁體中文</a> ·
    <strong>日本語</strong> ·
    <a href="README.ko.md">한국어</a>
  </p>

  <p>
    <a href="https://lookposeai.com/ja/"><img src="https://img.shields.io/badge/Web_%E3%82%B9%E3%82%BF%E3%82%B8%E3%82%AA-lookposeai.com-111827?style=for-the-badge" alt="Web スタジオ" /></a>
    <a href="https://chromewebstore.google.com/detail/lookpose-ai-%E2%80%94-visual-fash/cmiknnadbojpdnokmikbogcpfleejicn"><img src="https://img.shields.io/badge/Chrome_%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD-%E7%84%A1%E6%96%99%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome ウェブストア" /></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/lookpose-ai-%E2%80%94-visual-fash/gpefbeipopjcpbbilbfmabfpganjapld"><img src="https://img.shields.io/badge/Edge_%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD-%E7%84%A1%E6%96%99%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-0078D7?style=for-the-badge&logo=microsoftedge&logoColor=white" alt="Microsoft Edge アドオン" /></a>
    <a href="https://addons.mozilla.org/en-US/firefox/addon/lookpose-ai-fashion-try-on/"><img src="https://img.shields.io/badge/Firefox_%E6%8B%A1%E5%BC%B5%E6%A9%9F%E8%83%BD-%E7%84%A1%E6%96%99%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Firefox Add-ons" /></a>
    <a href="https://lookposeai.github.io/lookpose-ai/ja/"><img src="https://img.shields.io/badge/%E3%83%89%E3%82%AD%E3%83%A5%E3%83%A1%E3%83%B3%E3%83%88%E3%83%8F%E3%83%96-GitHub_Pages-059669?style=for-the-badge" alt="ドキュメントハブ" /></a>
    <a href="https://www.youtube.com/watch?v=IlGeHdSQ8R0"><img src="https://img.shields.io/badge/%E3%83%87%E3%83%A2%E5%8B%95%E7%94%BB-YouTube-DC2626?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube デモ動画" /></a>
  </p>
</div>

> **ご注意**：このリポジトリは **LookPose AI** の公式公開ドキュメント・リリースノート・不具合／機能要望トラッカーです。Web スタジオ・API・Chrome 拡張機能のソースコードはプロプライエタリ（クローズドソース）ソフトウェアです（詳細は [LICENSE](LICENSE) をご覧ください）。

<div align="center">
  <img src="assets/01-hero-promo.png" alt="LookPose AI — AIファッションスタジオ & Chrome バーチャル試着拡張機能" width="900" />
</div>

---

## 90秒デモ動画を見る

Web スタジオ、445+ マルチ角度ポーズライブラリ、5つの体型、Chrome ワンクリック試着、Photo Visual DNA Analyzer の流れを動画でご覧いただけます：

<div align="center">
  <a href="https://www.youtube.com/watch?v=IlGeHdSQ8R0">
    <img src="assets/youtube-thumbnail.png" alt="LookPose AI デモ動画を YouTube で視聴" width="760" />
  </a>
</div>

---

## LookPose AI とは？

**LookPose AI** は、長文プロンプトによる試行錯誤を **「ポーズ + 衣装 + モデル」の3スロット視覚リファレンス制作** に置き換える AI ファッションスタジオです。Web 版 **[lookposeai.com/ja](https://lookposeai.com/ja/)** とブラウザ拡張機能（**[Chrome ウェブストア](https://chromewebstore.google.com/detail/lookpose-ai-%E2%80%94-visual-fash/cmiknnadbojpdnokmikbogcpfleejicn)** / **[Microsoft Edge アドオン](https://microsoftedge.microsoft.com/addons/detail/lookpose-ai-%E2%80%94-visual-fash/gpefbeipopjcpbbilbfmabfpganjapld)** / **[Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/lookpose-ai-fashion-try-on/)**）の両方で、一貫性の高いルックブックやバーチャル試着画像を素早く生成できます。

### 1. Web スタジオ — 視覚リファレンス・ルックブック制作
- **445+ マルチ角度ラインアートポーズ**：98の基本ポーズ × 最大5アングル（正面・3/4・横・ハイ・ロー）を純白背景の線画で収録。スタジオの灰背景が屋外やエディトリアルシーンに滲みません。
- **240+ カテゴリ別コーデ & 100+ ファッションモデル**：アイテム種別・カラー・素材・季節・アクセサリー・おすすめ体型で絞り込み可能。手持ちの商品写真やモデルのアップロードにも対応。
- **5つの体型 × 3つの体格**：洋ナシ型・リンゴ型・砂時計型・H型・逆三角形の5体型と、スリム・標準・グラマーの3体格でリアルな着用イメージを再現。
- **最新4大 AI 画像生成モデルを1クレジットで切替**：**Google Gemini (Nano Banana)**、**FLUX Kontext Pro**、**ByteDance Seedream**、**OpenAI GPT Image**（最新世代）を用途別にワンクリック切替。

<table>
  <tr>
    <td><img src="assets/02-web-studio-workbench.png" alt="LookPose AI Web スタジオワークベンチ" /></td>
    <td><img src="assets/03-web-pose-library.png" alt="445+ マルチ角度ポーズライブラリ" /></td>
  </tr>
  <tr>
    <td align="center"><em>ポーズ + 衣装 + モデルの3スロット制作ワークベンチ</em></td>
    <td align="center"><em>445+ 純白背景マルチ角度ラインアートポーズ</em></td>
  </tr>
  <tr>
    <td><img src="assets/04-web-body-type-outfits.png" alt="5体型 & 240+ 衣装ライブラリ" /></td>
    <td><img src="assets/07-web-visual-dna.png" alt="Photo Visual DNA Analyzer" /></td>
  </tr>
  <tr>
    <td align="center"><em>5つの体型 × 240+ フィルター対応コーデ</em></td>
    <td align="center"><em>Photo Visual DNA Analyzer（分解ボード + 6色HEX + プロンプト抽出）</em></td>
  </tr>
</table>

### 2. Chrome 拡張機能 — EC・インスピレーションサイトで即試着
**Amazon（`amazon.co.jp` 等）・Temu・Pinterest（`pinterest.jp` 等）** やお好みのファッション EC を閲覧しながら、画像保存やタブ切替なしで即試着：
- **ホバーでワンクリック取得**：商品画像にマウスを合わせるだけで衣装スロットへ送信；
- **範囲切り抜き（Region Snip）**：コーデまとめ画像から特定のトップスやワンピースだけを抽出；
- **右クリックメニュー & `Cmd/Ctrl+V` 貼り付け**：あらゆるサイトの画像を常駐サイドパネルへ貼り付け；
- **プライバシー最優先設計**：広範な `<all_urls>` 権限や閲覧履歴・カート情報の収集は一切なし。選択画像はブラウザ内でローカル圧縮後、PKCE 認証でプライベート領域へアップロードされます。

<table>
  <tr>
    <td><img src="assets/05-chrome-amazon-tryon.png" alt="Amazon での Chrome 拡張ワンクリック試着" /></td>
    <td><img src="assets/06-chrome-pinterest-tryon.png" alt="Pinterest での Chrome 拡張切り抜き試着" /></td>
  </tr>
  <tr>
    <td align="center"><em>Amazon 商品ページからワンクリック試着</em></td>
    <td align="center"><em>Pinterest のコーデ画像から切り抜いて即試着</em></td>
  </tr>
</table>

### 3. クレジット共通の3つのビジュアル AI ツール
- **[Photo Visual DNA Analyzer](https://lookposeai.com/ja/visual-dna-analyzer/)** — 参照写真からエディトリアル分解ボード、6色 HEX パレット、再現用プロンプトを自動生成。
- **[AI Image Generator](https://lookposeai.com/ja/ai-image-generator/)** — 最大16枚の参照画像を使った自由生成・編集。
- **[AI Image Analyzer](https://lookposeai.com/ja/image-analyzer/)** — 構図・ライティング・ファッションアイテム分析、審美スコア、Midjourney / FLUX / GPT Image プロンプトを高速抽出。

---

## 料金プラン

| プラン | 料金 | クレジット | 主な内容 |
| :--- | :--- | :--- | :--- |
| **Free** | **$0**（カード不要） | **毎日 3 クレジット無料**（UTC 0時リセット） | Web スタジオ & Chrome 拡張機能（Google Gemini Nano Banana） |
| **Starter Pack** | **$3.99** 買い切り | **15 クレジット**（無期限） | 透かしなし商用利用 + 全4モデル解放 |
| **Creator Plus** | **$14.99 / 月** | **120 クレジット / 月** | 優先生成・全モデル対応・商用利用可 |
| **Studio Pro** | **$44.99 / 月** | **500 クレジット / 月** | EC・ブランド向け大容量ルックブック制作 |

詳細はこちら：**[lookposeai.com/ja/pricing](https://lookposeai.com/ja/pricing/)**

---

## ドキュメント・サポート

- **[日本語ドキュメントハブ (GitHub Pages)](https://lookposeai.github.io/lookpose-ai/ja/)**
- **[クイックスタート (EN)](docs/getting-started.md)** · **[対応サイト一覧 (EN)](docs/supported-sites.md)** · **[AI モデル＆クレジット (EN)](docs/models-and-credits.md)**
- **[プライバシーと権限 (EN)](PRIVACY.md)**（[日本語プライバシーポリシー](https://lookposeai.com/ja/privacy/)）
- **[更新履歴](CHANGELOG.md)** · **[ロードマップ](docs/roadmap.md)**
- **サポート＆ご要望**：[不具合報告](https://github.com/LookPoseAI/lookpose-ai/issues/new?template=bug_report.yml) · [対応 EC サイトのリクエスト](https://github.com/LookPoseAI/lookpose-ai/issues/new?template=site_request.yml) · [機能リクエスト](https://github.com/LookPoseAI/lookpose-ai/issues/new?template=feature_request.yml) · `hello@lookposeai.com`
