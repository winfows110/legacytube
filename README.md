> [!NOTE]
> **🚀 後継プロジェクト（Open Legacy Tube v2.0.0〜）公開のお知らせ**  
> 本リポジトリは旧バージョン（Java製 LegacyTube v1.0〜v1.4.0）のアーカイブです。  
> Web本体（`LegacyTube.html`）・専用サーバー・超軽量Kotlinラッパーの3部構成へ刷新された最新版のオープンソース版は、以下の新リポジトリにて公開しています。  
> 👉 **[Open Legacy Tube (v2.0.0〜) はこちら](https://github.com/winfows110/Open-LegacyTube)**

# ⚓️ LegacyTube (v1.4.0 Release)
**「あの日の感動を、もう一度その手に。」**

LegacyTube は、Android 5.0 (Lollipop) 世代のデバイス（特に Xperia Z2 Tablet / Xperia Z4 Tablet 等）で、YouTube およびそのライブアーカイブを快適に視聴するために開発されたカスタムプレイヤーです。

> **🚀 [配布サイトでAPKをダウンロードする](https://winfows110.github.io/legacytube/)**  
> ※ 最新の v1.4.0 および過去のアーカイブ（v1.0〜v1.2）はこちらから入手可能です。

---

## ✨ 特徴 (Features)

### 🚀 1080p再生の最適化 (Hardware Acceleration)
Android 5.0 の WebView において、GPU ハードウェア加速を強制的に有効化。Snapdragon 801 等の旧世代 SoC でも、高ビットレートなアーカイブ動画の「無限くるくる」を最小限に抑え、滑らかな再生を実現します。

### 🔄 アプリ内自動更新 (Auto Update Support) - NEW!
v1.4.0 より、GitHub API と連携した自動アップデートチェック機能を搭載。アプリ起動時に最新バージョンを自動で検知し、ワンタップで更新ページへアクセスできるようになりました。

### 🔑 Googleログイン完全対応
独自に調整した「Smart User Agent」を搭載。Google の最新セキュリティチェックをパスしつつ、YouTube から「Android 向け軽量データ」を受け取る絶妙なバランスを構築しています。

### 📺 没入型フルスクリーン (Immersive Mode)
大画面をフルに活用するため、システムバーを完全に隠すイマーシブモードを実装。画面回転時のレイアウト不具合も解消し、いつでも快適な全画面表示を提供します。

### 🚫 軽量・広告ブロック
ブラウザベースの構造により、アプリ本体のサイズを極限まで軽量化。広告ブロック機能を備え、限られたメモリ（RAM）リソースを動画再生に全振りします。

---

## 📜 開発の歴史 (History)

* **v1.4.0 (2026/08/08) - Auto-Update & Stability Patch**
  * **自動更新機能（UpdateChecker）の搭載:** 次回アップデート（v2.0 以降）からアプリ内でダイレクトに通知を受け取れる仕組みを構築。
  * **画面回転バグの完全修正:** 動画視聴中や操作中に端末を傾けても、ホーム画面にリセットされることなくスムーズに追従するよう挙動を修正。
  * **8.8 記念リリース:** あくたんの周年の日に合わせ、安定性と利便性を大幅に強化。
* **v1.2 (2026/03/14) - Stability Update**
  * **卒業ライブアーカイブ最適化:** 2024年8月28日の感動を再び味わうため、再生安定性を極限まで強化。
  * **ログインFix:** Google ログインの安定性を向上。
  * **バグ修正:** 全画面切り替え時の描画エラーを完全に払拭。
* **v1.1 - Fullscreen Update**
  * イマーシブモードの実装。
  * オリジナルアイコン（レトロテレビ型）の採用。
* **v1.0 - Project Genesis**
  * プロジェクト始動。Android 5.0 での基本動作とログイン機能を確立。

---

## 🗺 今後のロードマップ (Roadmap)

* **v2.0.0〜 - Open Legacy Tube（新リポジトリにて公開済み）**
  * 後継のオープンソース版 **[Open Legacy Tube](https://github.com/winfows110/Open-LegacyTube)** としてメジャーアップデートを公開しました。

---

## 🛠 動作確認済み端末 (Verified Devices)

* **Sony Xperia Z2 Tablet (SGP511/512)** - Main Development Device
* **Sony Xperia Z4 Tablet (SGP712)**
* **OS:** Android 5.0.2 (Lollipop) 以上

---

## ⚙️ 開発環境 (Development Stack)

* **IDE:** Android Studio
* **Language:** Java
* **Compile SDK:** 34
* **Min SDK:** 21 (Android 5.0)

---

## ⚠️ 免責事項 (Disclaimer)

本プロジェクトは個人によるファンメイドの非公式プロジェクトです。YouTube 公式、Google LLC、およびカバー株式会社様とは一切関係ありません。古いデバイスを大切に使い続けたい、というエンジニアリングの探求と「推し活」の情熱によって制作されています。

---

**Developed by hukuoka_555** ⚓️⚔️ のえりすと団員エンジニア
