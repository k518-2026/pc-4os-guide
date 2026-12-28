# PC・スマホ 4OS実例ガイド（pc-4os-guide）

日常や仕事で行うデジタル作業 **17分類** をローテーションしながら、**Windows / macOS / iOS / Android** の4OSでの具体的な手順比較とトラブル解決法をローカルAIで執筆・挿絵生成し、公式ドキュメント参考文献付きでGitHubに書き溜めるプロジェクトです。

## システム構成

* **対象OS**: **Windows 11 / macOS / iOS（iPhone・iPad）/ Android**
* **文章生成（Ollama）**: `http://192.168.128.62:11434/`（`qwen3.5:9b` 構成・検証 × `gemma4:12b` 執筆）
* **挿絵生成（Draw Things）**: `http://192.168.128.59:7860/`（`FLUX.2 [klein] 4B`, `768x512` 内容忠実な日本語タイトル画像）
* **一次情報ソース検証**: Microsoft / Apple / Google 公式ドキュメントURLのHTTP実在チェック付き
* **記事ストック**: `content/YYYY-MM-DD_artXX_slug.md` + `.png`
* **Web公開（GitHub Pages）**: `docs/index.html` および `docs/articles/*.html`
* **はてなブログ自動メール投稿（16時間ごと）**: `.github/workflows/publish_hatena.yml`（4時間おきに起動し前回投稿から16時間経過していれば未投稿1記事＋JPEGアイキャッチを送信、`data/posted_hatena.json` に記録）
* **Google Blogger 自動メール投稿（16時間ごと）**: `.github/workflows/publish_blogger.yml`（4時間おきに起動し前回投稿から16時間経過していれば未投稿1記事＋JPEGアイキャッチを送信、`data/posted_blogger.json` に記録）

## 使い方

```powershell
# 状況確認
python -m src.main --status-report

# 17分類ローテーションで次の1記事＋挿絵を生成してGitHub Pagesを更新
python -m src.main -n 1

# 生成後にそのままGitHubへコミット＆プッシュ
python -m src.main -n 1 --push

# 特定の分類番号（例: 分類11 ネットワーク）を指定して生成
python -m src.main -n 1 --category 11
```

## 書き溜め済み記事一覧（全 169 本 / 最終更新: 2026-12-28 15:20 JST）

| No. | 17分類カテゴリ | 記事タイトル（Markdown） | 挿絵 | 生成日 |
| :---: | :--- | :--- | :---: | :---: |
| #169 | 分類16: 学習・教育・自己啓発 | [数式を手書きや入力で文書に入れる｜Windows・macOS・iOS・Android](content/2026-12-28_art169_topic_169.md) | あり | 2026-12-28 |
| #168 | 分類15: エンターテインメント・趣味 | [天体や植物を調べる標準カメラの画像検索｜Windows・macOS・iOS・Android](content/2026-12-28_art168_topic_168.md) | あり | 2026-12-28 |
| #167 | 分類14: ハードウェア・周辺機器・IoT連携 | [マウスとトラックパッドの速度やジェスチャーの調整｜Windows・macOS・iOS・Android](content/2026-12-28_art167_topic_167.md) | あり | 2026-12-28 |
| #166 | 分類13: ファイル管理・バックアップ・データ復旧 | [マルチデバイスでのファイル同期と整理の実践：Windows・macOS・iOS・Androidの4OS徹底比較](content/2026-12-25_art166_cross_platform_file_sync_management.md) | あり | 2026-12-25 |
| #165 | 分類12: セキュリティ・プライバシー対策 | [第165回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#12: セキュリティ・プライバシー対策）：外出先でも安心してWebサイト閲覧やリモートワークを行うためのOS別最適セキュリティ設定術｜Windows・macOS・iOS・Android](content/2026-12-25_art165_public_wifi_security_vpn_comparison.md) | あり | 2026-12-25 |
| #164 | 分類11: ネットワーク・サーバー・インフラ構築 | [第164回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#11: ネットワーク・サーバー・インフラ構築）：自宅サーバーやVPSなどの「リモートサーバー監視・管理」における、PCでのコマンド操作とスマホでのステータス確認を連携させる実践比較。外出先からでも安全かつ迅速にシステム状況を把握するマルチデバイス環境構築術を紹介](content/2026-12-25_art164_remote_server_management_monitoring.md) | あり | 2026-12-25 |
| #163 | 分類10: システム管理・OS設定・メンテナンス | [第163回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#10: システム管理・OS設定・メンテナンス）：OSの「アップデート管理」と「ストレージの最適化」における、自動更新スケジュールや不要ファイル一括削除の挙動比較。PCでの大容量データ整理とスマホでの空き容量確保を効率化するためのOS別ベストプラクティス実例比較｜Windows・macOS・iOS・Android](content/2026-12-24_art163_os_update_maintenance_scheduling.md) | あり | 2026-12-24 |
| #162 | 分類09: データ分析・科学計算・AI活用 | [生成AIプロンプトエンジニアリングと出力結果の検証におけるマルチデバイス分業術：Windows・macOS・iOS・Androidの4OS最適ワークフロー比較](content/2026-12-24_art162_ai_prompt_engineering_multi_device.md) | あり | 2026-12-24 |
| #161 | 分類08: Web制作・ブログ・デジタルマーケティング | [SEOコンテンツ制作におけるPC・スマホOS別連携ワークフロー比較｜Windows・macOS・iOS・Android](content/2026-12-24_art161_seo_content_planning_workflow.md) | あり | 2026-12-24 |
| #160 | 分類07: プログラミング・ソフトウェア開発 | [第160回｜Gitを使ったバージョン管理とコードレビューのマルチデバイス活用術：PCでの重い操作とスマホでのクイック確認を使い分ける実例比較｜Windows・macOS・iOS・Android](content/2026-12-22_art160_git_workflow_pc_mobile_comparison.md) | あり | 2026-12-22 |
| #159 | 分類06: 3D・CAD・ものづくり | [3Dモデリングデータの「設計レビュー」と「フィードバック」の連携術。PCで詳細なCAD操作を行い、スマホやタブレットでクライアントやチームメンバーとリアルタイムに形状を共有し、視覚的な意見交換を行うためのOS別最適ワークフロー比較｜Windows・macOS・iOS・Android](content/2026-12-22_art159_3d_cad_collaborative_design_review.md) | あり | 2026-12-22 |
| #158 | 分類05: 動画・音声・音楽制作 | [動画編集における「テロップ入れ・字幕作成」の効率化ワークフロー：4OSを使い分けるハイブリッド戦略](content/2026-12-22_art158_video_subtitle_editing_workflow.md) | あり | 2026-12-22 |
| #157 | 分類04: 画像・イラスト・デザイン制作 | [ベクター素材を用いたロゴ制作の最適解：Windows・macOS・iOS・Androidを連携させた4OS分業ワークフロー](content/2026-12-21_art157_vector_illustration_workflow_sync.md) | あり | 2026-12-21 |
| #156 | 分類03: 情報収集・リサーチ・Web利用 | [ブラウザの「分割画面」と「タブグループ」を活用したマルチソース調査術](content/2026-12-21_art156_web_research_split_screen_comparison.md) | あり | 2026-12-21 |
| #155 | 分類02: コミュニケーション・情報共有 | [第155回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#2: コミュニケーション・情報共有）：チームチャットにおける「通知の最適化」と「クイックレスポンス」の実践](content/2026-12-21_art155_real_time_team_chat_notifications.md) | あり | 2026-12-21 |
| #154 | 分類01: 文書作成・オフィス業務・事務作業 | [第154回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する：共同編集とコメント機能を用いた「動的な議事録作成」の実践](content/2026-12-21_art154_shared_office_task_automation.md) | あり | 2026-12-21 |
| #153 | 分類17: 生活・行政手続き・家計・資産管理 | [公的なデジタル手続きをスムーズに！Windows・macOS・iOS・Androidの4OS別最適ワークフロー比較](content/2026-12-21_art153_e_tax_and_insurance_management.md) | あり | 2026-12-21 |
| #152 | 分類16: 学習・教育・自己啓発 | [第152回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#16: 学習・教育・自己啓発）：語学学習における「インプット・アウトプット」の分業術。PCで長文読解やシャドーイングの練習を行い、スマホアプリで隙間時間の単語暗記や音声リスニングを連携させるOS別最適ワークフロー比較｜Windows・macOS・iOS・Android](content/2026-12-21_art152_multilingual_language_learning_workflow.md) | あり | 2026-12-21 |
| #151 | 分類15: エンターテインメント・趣味 | [第151回｜ゲーム配信とマルチプレイにおける「視聴・操作・実況」の役割分担。PCで高画質なゲーム実況や録画を行い、スマホをサブモニターやチャット監視、あるいは別端末での同時プレイ用として活用するデバイス連携術の実例比較｜Windows・macOS・iOS・Android](content/2026-12-19_art151_gaming_cross_platform_streaming.md) | あり | 2026-12-19 |
| #150 | 分類14: ハードウェア・周辺機器・IoT連携 | [第150回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する：スマート家電を活用した「家事の自動化」の実践](content/2026-12-19_art150_smart_home_iot_device_management.md) | あり | 2026-12-19 |
| #149 | 分類13: ファイル管理・バックアップ・データ復旧 | [第149回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#13: ファイル管理・バックアップ・データ復旧）：誤削除や故障に備える「ファイル復元」と「ストレージ整理」の実践](content/2026-12-19_art149_multidevice_file_recovery_and_sync.md) | あり | 2026-12-19 |
| #148 | 分類12: セキュリティ・プライバシー対策 | [第148回｜二段階認証（2FA）とワンタイムパスワードの運用比較：PCログインとスマホアプリでの認証フローを4 OSで実践｜Windows・macOS・iOS・Android](content/2026-12-17_art148_two_factor_authentication_otp_workflow.md) | あり | 2026-12-17 |
| #147 | 分類11: ネットワーク・サーバー・インフラ構築 | [外出先から自宅へ安全に！VPN接続と公共Wi-Fi活用術を4 OSで比較｜Windows・macOS・iOS・Android](content/2026-12-17_art147_vpn_setup_remote_access.md) | あり | 2026-12-17 |
| #146 | 分類10: システム管理・OS設定・メンテナンス | [データの「命綱」を作るバックアップ戦略：外付けHDDやクラウドを活用した4 OSの最適運用術｜Windows・macOS・iOS・Android](content/2026-12-17_art146_os_backup_strategy_cloud_local.md) | あり | 2026-12-17 |
| #145 | 分類09: データ分析・科学計算・AI活用 | [Google スプレッドシートと AI 連携機能を活用した「売上予測・データ集計」の実践。PCで大規模な関数やAIによる一括処理を行い、スマホでリアルタイム更新を監視するOS別使い分け比較｜Windows・macOS・iOS・Android](content/2026-12-15_art145_google_sheets_ai_data_analysis.md) | あり | 2026-12-15 |
| #144 | 分類08: Web制作・ブログ・デジタルマーケティング | [第144回 | Webサイト運営のデータ分析：PCで深掘りしスマホで「今」を把握するマルチデバイス監視術｜Windows・macOS・iOS・Android](content/2026-12-15_art144_web_analytics_dashboard_monitoring.md) | あり | 2026-12-15 |
| #143 | 分類07: プログラミング・ソフトウェア開発 | [第143回｜Web APIの動作確認とレスポンス検証における「Postman」等のツール活用術。PCで複雑なリクエストパラメータを設定し、スマホアプリから実際の挙動をデバッグするマルチデバイス実例比較｜Windows・macOS・iOS・Android](content/2026-12-14_art143_api_testing_workflow_comparison.md) | あり | 2026-12-14 |
| #142 | 分類06: 3D・CAD・ものづくり | [3Dプリンター用データ作成から出力前の形状確認まで。PCで制作したSTL/OBJファイルをクラウド経由でスマホに転送し、AR（拡張現実）機能を使って実際のサイズ感や配置をシミュレーションするOS別連携ワークフローの実例比較｜Windows・macOS・iOS・Android](content/2026-12-14_art142_3d_cad_file_sharing_and_remote_viewing.md) | あり | 2026-12-14 |
| #141 | 分類05: 動画・音声・音楽制作 | [第141回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#5: 動画・音声・音楽制作）：ポッドキャストやASMR等の「音声コンテンツ制作」における、PCでの高精度編集とスマホでのフィールドレコーディング・簡易カット編集を連携させるデバイス使い分けの実例比較｜Windows・macOS・iOS・Android](content/2026-12-14_art141_podcast_audio_editing_cross_platform.md) | あり | 2026-12-14 |
| #140 | 分類04: 画像・イラスト・デザイン制作 | [デザイン制作における「素材収集・加工・書き出し」の分業術：PCで高精細編集し、スマホでプレビュー確認とSNS投稿を完結させる実例比較｜Windows・macOS・iOS・Android](content/2026-12-14_art140_design_asset_management_workflow.md) | あり | 2026-12-14 |
| #139 | 分類03: 情報収集・リサーチ・Web利用 | [第139回｜ブラウザの「お気に入り」や「ブックマーク」機能と、スクラップツールを活用した情報のストック術。PCで効率的に収集し、スマホで隙間時間に読み返すためのOS別最適ワークフロー比較｜Windows・macOS・iOS・Android](content/2026-12-14_art139_web_research_scraping_comparison.md) | あり | 2026-12-14 |
| #138 | 分類02: コミュニケーション・情報共有 | [第138回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ：Web会議中に「PCで議事録を作成」しながら「スマホでホワイトボードや資料を共有・操作」し、リアルタイムでチームに同期させるマルチデバイス活用術の実例比較｜Windows・macOS・iOS・Android](content/2026-12-13_art138_real_time_meeting_notes_sync.md) | あり | 2026-12-13 |
| #137 | 分類01: 文書作成・オフィス業務・事務作業 | [第137回｜PDF資料の校閲と共有：PCで詳細な注釈（アノテーション）を入れ、スマホで移動中に内容を確認・承認するマルチデバイス実例比較（分類#1: 文書作成・オフィス業務・事務作業）｜Windows・macOS・iOS・Android](content/2026-12-13_art137_pdf_annotation_and_sharing_workflow.md) | あり | 2026-12-13 |
| #136 | 分類17: 生活・行政手続き・家計・資産管理 | [第136回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較する初心者向けブログの新規記事テーマ（分類#17: 生活・行政手続き・家計・資産管理）：ネット銀行や証券アプリでの「振込・資産確認」と、CSV出力によるPCでの「家計簿・資産推移グラフ作成」を連携させる最適なOS別ワークフロー比較｜Windows・macOS・iOS・Android](content/2026-12-13_art136_online_banking_and_asset_management_workflow.md) | あり | 2026-12-13 |
| #135 | 分類16: 学習・教育・自己啓発 | [学習ノート作成：4 OS で同期させるための最適なアプリ比較と、PDF へのワンタッチ変換ワークフロー](content/2026-12-13_art135_learning_notebook_sync_win_mac_ios_android.md) | あり | 2026-12-13 |
| #134 | 分類15: エンターテインメント・趣味 | [第134回｜Entertainment & Hobbies: Managing a Unified Music Library on Windows/macOS/iOS/Android](content/2026-12-13_art134_entertainment_music_library_sync.md) | あり | 2026-12-13 |
| #133 | 分類14: ハードウェア・周辺機器・IoT連携 | [第133回｜家庭用スマートスピーカーや照明コントローラーなどを「Home Assistant」で統合：4 OS（Win/Mac/iOS/Android）から設定してスマホアラートを統一する実例比較｜Windows・macOS・iOS・Android](content/2026-12-09_art133_smart_home_automation_iot_setup_guide.md) | あり | 2026-12-09 |
| #132 | 分類13: ファイル管理・バックアップ・データ復旧 | [端末ごとにお気に入りの写真が消えた！Windows/Mac/iPhone/Androidで「ゴミ箱」から復元し、クラウドとローカルを併用した安全なデータ救出術](content/2026-12-09_art132_cross_platform_file_recovery_comparison.md) | あり | 2026-12-09 |
| #131 | 分類12: セキュリティ・プライバシー対策 | [第130回：最強のパスワード管理環境構築｜Windows・macOS・iOS・Android](content/2026-12-09_art131_cross_platform_password_manager_setup.md) | あり | 2026-12-09 |
| #130 | 分類11: ネットワーク・サーバー・インフラ構築 | [PC スマホ作業を Windows macOS iOS Android の 4 OS で実例比較 第130回：ネットワークセキュリティ強化とファイル共有の自動スキャン設定｜Windows・macOS・iOS・Android](content/2026-12-08_art130_network_file_sync_security_scan.md) | なし | 2026-12-08 |
| #129 | 分類10: システム管理・OS設定・メンテナンス | [PC・スマホ作業を Windows 11 / macOS / iOS / Android の 4 OS で実例比較する初心者向けブログの新規記事テーマ（第129回）：システム管理のディスクヘルスチェック：S.M.A.R.T.情報の確認と予兆検知｜Windows・macOS・iOS・Android](content/2026-12-08_art129_system_maintenance_disk_health_check_4_os.md) | なし | 2026-12-08 |
| #128 | 分類09: データ分析・科学計算・AI活用 | [【第128 回】データ分析と科学計算入門：PC とスマホで Python (Pandas/Jupyter) を使い分ける実例比較（Web ブラウザ版 JupyterLab vs ローカル環境）｜Windows・macOS・iOS・Android](content/2026-12-08_art128_data_analysis_jupyter_mobile_web_vs_desktop.md) | なし | 2026-12-08 |
| #127 | 分類08: Web制作・ブログ・デジタルマーケティング | [Web用QRコード生成：WindowsでデザインしてiPhone/Androidで即座に印刷テスト｜Windows・macOS・iOS・Android](content/2026-12-08_art127_cross_platform_qr_code_generator_comparison.md) | あり | 2026-12-08 |
| #126 | 分類07: プログラミング・ソフトウェア開発 | [第126回｜Windows・macOS・iOS・Android の VS CODE エディタ比較：Web ブラウザ版とローカルアプリでコードを書く違いを実験し、「どこでも開発できる環境」を初心者向けに整える実例](content/2026-12-08_art126_code_editor_comparison_windows_mac_ios_android.md) | あり | 2026-12-08 |
| #125 | 分類06: 3D・CAD・ものづくり | [第125回｜PC・スマホ作業を Windows・macOS・iOS・Android の4 OS で実例比較（3D モデル閲覧と簡易設計確認）：Web ブラウザで開ける無料ビューアを実際に使って「Office ファイル」の形状確認やサイズチェックができるか試す｜Windows・macOS・iOS・Android](content/2026-12-08_art125_3d_model_viewer_cross_platform_comparison.md) | あり | 2026-12-08 |
| #124 | 分類05: 動画・音声・音楽制作 | [「Cross-Platform Audio Recording & Waveform Check」｜Windows・macOS・iOS・Android](content/2026-12-07_art124_cross_platform_audio_recording_setup.md) | あり | 2026-12-07 |
| #123 | 分類04: 画像・イラスト・デザイン制作 | [第123回 デザイン制作：Web サイトモックアップ用のチェックリストを PC とスマホで連携させ、画面サイズ別の確認項目を入力する実例比較｜Windows・macOS・iOS・Android](content/2026-12-07_art123_design_mockup_checklist_sync.md) | あり | 2026-12-07 |
| #122 | 分類03: 情報収集・リサーチ・Web利用 | [第123回 Web フォームでブラウザが勝手に記憶して変な情報登録されちゃうトラブル対策：Chrome/Edge/Safari/Firefox の「自動保存機能」を Windows/macOS/iOS/Android で管理する実例比較｜Windows・macOS・iOS・Android](content/2026-12-07_art122_web_form_auto_fill_cross_os_comparison.md) | あり | 2026-12-07 |
| #121 | 分類02: コミュニケーション・情報共有 | [第121回｜Windows・macOS・iOS・Android のグループカレンダー連携：Outlook と Google カレンダーを混在環境で統一管理し、スマホのアラートをオンにする実例比較](content/2026-12-07_art121_cross_platform_group_calendar_sync.md) | あり | 2026-12-07 |
| #120 | 分類01: 文書作成・オフィス業務・事務作業 | [Word、Pages、Docs、Google ドキュメントの「自動保存」と「クラウド同期」を徹底比較：PC とスマホで途中からどこでも続きを書く実例｜Windows・macOS・iOS・Android](content/2026-12-02_art120_word_cloud_sync_autosave_across_win_mac_ios_android.md) | あり | 2026-12-02 |
| #119 | 分類17: 生活・行政手続き・家計・資産管理 | [確定申告書のスマホ署名：Windows/macOS/iOS/Androidで「Adobe Sign」や「PDF リンクス」と標準機能を使い分ける実例比較｜Windows・macOS・iOS・Android](content/2026-12-02_art119_tax_return_mobile_signature_comparison.md) | あり | 2026-12-02 |
| #118 | 分類16: 学習・教育・自己啓発 | [PC・スマホで「メモ帳」の代わりとなるアプリを4OSで比較：手書き入力や図形描画も可能な、クロスプラットフォーム対応のおすすめツール｜Windows・macOS・iOS・Android](content/2026-12-02_art118_cross_platform_note_taking_app_comparison.md) | あり | 2026-12-02 |
| #117 | 分類15: エンターテインメント・趣味 | [料理レシピと買い物リストの「クロスOS サインアップ」：Windows・macOS・iOS・Android の4OSで実例比較｜Windows・macOS・iOS・Android](content/2026-12-02_art117_cross_os_recipe_manager_comparison.md) | あり | 2026-12-02 |
| #116 | 分類14: ハードウェア・周辺機器・IoT連携 | [重要ファイルをクラウドで同期しながら「バージョン履歴」を見直す：Dropbox と OneDrive を使い分ける実例 | Windows・macOS・iOS・Android](content/2026-12-02_art116_cross_platform_file_version_control_with_dropbox_and_onedrive.md) | あり | 2026-12-02 |
| #115 | 分類13: ファイル管理・バックアップ・データ復旧 | [Excel/Wordの保存履歴が混在しない方法：iCloud Drive と OneDrive を使い分けて、PCとスマホで「バージョン管理」を実践する実例比較](content/2026-12-02_art115_cross_os_file_version_control_excel_docx.md) | あり | 2026-12-02 |
| #114 | 分類12: セキュリティ・プライバシー対策 | [名刺と連絡先情報の「v カード」を活用して、端末間での連絡先同期と共有を安全に行う実例：iPhone の QR コードから Windows/macOS/Android に自動登録する比較手順 |Windows・macOS・iOS・Android](content/2026-12-02_art114_v_card_contact_sync_across_wos.md) | あり | 2026-12-02 |
| #113 | 分類11: ネットワーク・サーバー・インフラ構築 | [自宅Wi-Fiを安全にするセキュリティプロトコル（WPA3）と暗号化の OS 別設定比較｜Windows・macOS・iOS・Android](content/2026-12-02_art113_network_wifi_security_protocol_comparison.md) | あり | 2026-12-02 |
| #112 | 分類10: システム管理・OS設定・メンテナンス | [Outlook を中心とした複数 OS（Win/Mac/iOS/Android）のカレンダー連携と通知設定｜Windows・macOS・iOS・Android](content/2026-12-02_art112_calendar_event_sync_calendar.md) | あり | 2026-12-02 |
| #111 | 分類09: データ分析・科学計算・AI活用 | [Python(Pandas・Jupyter Lab) で Excel や Google スプレッドシートより高機能なデータ分析をする方法｜Windows・macOS・iOS・Android](content/2026-12-02_art111_pandas_analysis_on_device_across_win_mac_ios_android.md) | あり | 2026-12-02 |
| #110 | 分類08: Web制作・ブログ・デジタルマーケティング | [カレンダーのイベント作成と共有：Google カレンダー、Outlook、Apple Calendar を Windows/ macOS/ iOS/ Android で使い分ける実例](content/2026-11-30_art110_calendar_event_sync_calendar_app_cross_platform.md) | あり | 2026-11-30 |
| #109 | 分類07: プログラミング・ソフトウェア開発 | [初心者向け「コードエディタ」選定と導入比較：VS Code／Vim／Nova／Acode の OS 別メリット実例｜Windows・macOS・iOS・Android](content/2026-11-30_art109_code_editor_selection_comparison_2024.md) | あり | 2026-11-30 |
| #108 | 分類06: 3D・CAD・ものづくり | [【3D/CAD/ものづくり】無料でできる！家具や製品の「簡易的な3Dモデル作成」を Windows/macOS/iOS/Android で比較する実例](content/2026-11-30_art108_3d_cad_modeling_comparison_windows_macos_ios_android.md) | あり | 2026-11-30 |
| #107 | 分類05: 動画・音声・音楽制作 | [Podcast制作で役立つ「音声編集」の4OS別活用法：ノイズ除去、波形カット、ファイル出力の違いと共通アプリの実例](content/2026-11-30_art107_podcast_audio_editing_comparison_windows_macos_ios_android.md) | あり | 2026-11-30 |
| #106 | 分類04: 画像・イラスト・デザイン制作 | [AI で自動で背景削除や色調補正をするツール：Windows/macOS/iOS/Androidの4 OS 別機能比較と、PC 制作からスマホ共有への移管実例（第106回）｜Windows・macOS・iOS・Android](content/2026-11-30_art106_ai_image_editing_tools_comparison_across_os.md) | あり | 2026-11-30 |
| #105 | 分類03: 情報収集・リサーチ・Web利用 | [Web フォーム記入時の「自動入力」機能の OS 間比較：Chrome/Edge/Safari の挙動違いと偽サイト対策｜Windows・macOS・iOS・Android](content/2026-11-28_art105_web_form_filling_across_os_comparison.md) | あり | 2026-11-28 |
| #104 | 分類02: コミュニケーション・情報共有 | [4OS（Win/Mac/iOS/Android）でグループ共同編集するタスク管理アプリの比較実例｜Windows・macOS・iOS・Android](content/2026-11-28_art104_cross_os_task_manager_group_project_sync.md) | あり | 2026-11-28 |
| #103 | 分類01: 文書作成・オフィス業務・事務作業 | [Word エディタ比較：Windows/macOS/iOS/Android で「文字装飾とリンク管理」を徹底検証](content/2026-11-28_art103_word_editor_comparison_text_formatting_across_os.md) | あり | 2026-11-28 |
| #102 | 分類17: 生活・行政手続き・家計・資産管理 | [銀行取引明細を「カテゴリ」で自動整理する：Windows・macOS、iOS、Androidの標準アプリ比較](content/2026-11-28_art102_bank_statement_digital_categorization.md) | あり | 2026-11-28 |
| #101 | 分類16: 学習・教育・自己啓発 | [重要タスクを「メモ帳・アプリ連携」で4台同時に管理：Windows・macOS・iOS・Androidの標準機能活用実例](content/2026-11-28_art101_cross_os_todo_list_sync_templates.md) | あり | 2026-11-28 |
| #100 | 分類15: エンターテインメント・趣味 | [動画編集の『カットと継ぎ目』調整：Premiere Pro / iMovie / CapCut / Clipchamp を使い分けるクロスプラットフォーム実例比較 (第100 回) ｜ Windows・macOS・iOS・Android](content/2026-11-28_art100_video_editing_quick_cuts_across_platforms.md) | あり | 2026-11-28 |
| #99 | 分類14: ハードウェア・周辺機器・IoT連携 | [スマートウォッチの健康データを一括管理：Windows/macOS/iOS/Androidで自動同期させる方法](content/2026-11-28_art99_smartwatch_wearable_health_data_sync_across_4_os.md) | あり | 2026-11-28 |
| #98 | 分類13: ファイル管理・バックアップ・データ復旧 | [家族写真の「共有アルバム」を作る：Windows/OneDrive vs macOS/iCloud Drive を使い分けて、iPhone と Windows PC でも瞬時に同期する方法｜Windows・macOS・iOS・Android](content/2026-11-28_art98_family_photo_album_sync_4os.md) | あり | 2026-11-28 |
| #97 | 分類12: セキュリティ・プライバシー対策 | [「パスワードマネージャー」の OS 標準機能で、端末ごとに保存されたパスワードを一括管理して安全に引き継ぐ方法](content/2026-11-28_art97_os_standard_password_manager_sync.md) | あり | 2026-11-28 |
| #96 | 分類11: ネットワーク・サーバー・インフラ構築 | [第96回｜自宅 PC で簡単に構築できる「SSH サーバー」からのリモート操作｜Windows・macOS・iOS・Android の実例比較](content/2026-11-28_art96_home_server_ssh_access_across_os.md) | あり | 2026-11-28 |
| #95 | 分類10: システム管理・OS設定・メンテナンス | [Windows・macOS・iOS・Androidで重要なファイルをどこにも失わず保存する｜クラウドバックアップの実践ガイド](content/2026-11-28_art95_backup_files_cloud_storage_sync.md) | あり | 2026-11-28 |
| #94 | 分類09: データ分析・科学計算・AI活用 | [Excel で株価や売上データをグラフ化する！標準アプリ「Numbers」＋Web ブラウザを使えば iPhone でも Windows でも同じ結果が出る｜Windows・macOS・iOS・Android](content/2026-11-28_art94_ai_spreadsheet_trend_analysis_mobile.md) | あり | 2026-11-28 |
| #93 | 分類08: Web制作・ブログ・デジタルマーケティング | [Windows、macOS、iOS、Androidの4 OSで Web テキストエディタを比較：リンク管理と書式設定の実践例｜Windows・macOS・iOS・Android](content/2026-11-28_art93_web_editor_comparison_across_windows_macos_ios_android.md) | あり | 2026-11-28 |
| #92 | 分類07: プログラミング・ソフトウェア開発 | [【第92回】PC・スマホ作業をWindows・macOS・iOS・Androidの4OSで実例比較：AI画像生成器（DALL-E / Midjourney等）に文字を入れるコツと、保存したプロンプトを共有する初心者向けブログの新規記事テーマ｜Windows・macOS・iOS・Android](content/2026-11-28_art92_ai_image_generator_prompt_writing_guide.md) | あり | 2026-11-28 |
| #91 | 分類06: 3D・CAD・ものづくり | [STL ファイルをブラウザで共有・閲覧する！Windows/macOS/iOS/Android の 4 OS で「ものづくり」連携術](content/2026-11-28_art91_cad_blueprint_viewer_mobile_sync.md) | あり | 2026-11-28 |
| #90 | 分類05: 動画・音声・音楽制作 | [スローモーション・倍速動画の速度調整と他端末で元に戻る時の対処実例｜Windows・macOS・iOS・Android](content/2026-11-26_art90_slowmo_timelapse_video_speed_edit.md) | あり | 2026-11-26 |
| #89 | 分類04: 画像・イラスト・デザイン制作 | [ブログ・SNS写真に透かし（ウォーターマーク）を入れて無断転載を防ぐ実例｜Windows・macOS・iOS・Android](content/2026-11-26_art89_photo_watermark_copyright_protect.md) | あり | 2026-11-26 |
| #88 | 分類03: 情報収集・リサーチ・Web利用 | [ネット通販の偽サイトを見抜く確認手順とブラウザ安全決済の設定実例｜Windows・macOS・iOS・Android](content/2026-11-26_art88_safe_online_shopping_browser_tips.md) | あり | 2026-11-26 |
| #87 | 分類02: コミュニケーション・情報共有 | [ケーブル不要で高速転送！AirDrop・クイック共有・近距離共有の使い分け実例｜Windows・macOS・iOS・Android](content/2026-11-26_art87_nearby_share_airdrop_quickshare.md) | あり | 2026-11-26 |
| #86 | 分類01: 文書作成・オフィス業務・事務作業 | [PDF申込書・同意書に印刷なしでサイン＆文字入力（マークアップ）する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art86_pdf_handwritten_signature_markup.md) | あり | 2026-11-26 |
| #85 | 分類17: 生活・行政手続き・家計・資産管理 | [知らない間の月額課金を点検！サブスク一覧確認と安全な解約手順の実例｜Windows・macOS・iOS・Android](content/2026-11-26_art85_subscription_audit_cancel_guide.md) | あり | 2026-11-26 |
| #84 | 分類16: 学習・教育・自己啓発 | [SNS・動画の見過ぎを防ぐ！スクリーンタイム＆アプリ時間制限の設定実例｜Windows・macOS・iOS・Android](content/2026-11-26_art84_screen_time_app_limit_focus.md) | あり | 2026-11-26 |
| #83 | 分類15: エンターテインメント・趣味 | [ポッドキャスト＆オーディオブックの倍速再生・スリープタイマー活用実例｜Windows・macOS・iOS・Android](content/2026-11-26_art83_podcast_audiobook_sleep_timer.md) | あり | 2026-11-26 |
| #82 | 分類14: ハードウェア・周辺機器・IoT連携 | [スマートプラグ＆リモコンで家電をタイマー・音声操作する入門実例｜Windows・macOS・iOS・Android](content/2026-11-26_art82_smart_plug_home_automation.md) | あり | 2026-11-26 |
| #81 | 分類13: ファイル管理・バックアップ・データ復旧 | [重複写真・連写写真を安全に見つけて一括整理＆容量節約する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art81_duplicate_photo_cleanup_merge.md) | あり | 2026-11-26 |
| #80 | 分類12: セキュリティ・プライバシー対策 | [位置情報・カメラ・写真のアプリ権限を一斉点検！プライバシー保護の実例｜Windows・macOS・iOS・Android](content/2026-11-26_art80_app_permission_privacy_audit.md) | あり | 2026-11-26 |
| #79 | 分類11: ネットワーク・サーバー・インフラ構築 | [自宅Wi-FiパスワードをQRコード＆ワンタップで安全に共有する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art79_wifi_qr_password_share_guest.md) | あり | 2026-11-26 |
| #78 | 分類10: システム管理・OS設定・メンテナンス | [目の疲れを軽減する「ダークモード＆夜間モード」自動切替設定の実例｜Windows・macOS・iOS・Android](content/2026-11-26_art78_dark_mode_eye_care_night_shift.md) | あり | 2026-11-26 |
| #77 | 分類09: データ分析・科学計算・AI活用 | [アンケート・出欠確認を無料フォームで作成＆自動グラフ集計する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art77_google_forms_survey_aggregate.md) | あり | 2026-11-26 |
| #76 | 分類08: Web制作・ブログ・デジタルマーケティング | [よく使うWebサイトをホーム画面へアプリ化（PWA）して1タップ起動する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art76_pwa_website_home_screen_app.md) | あり | 2026-11-26 |
| #75 | 分類07: プログラミング・ソフトウェア開発 | [文章や名簿の表記ゆれを一括修正！「検索と置換」時短テクニック実例｜Windows・macOS・iOS・Android](content/2026-11-26_art75_find_replace_bulk_text_cleanup.md) | あり | 2026-11-26 |
| #74 | 分類06: 3D・CAD・ものづくり | [家具・家電の購入前にARで部屋へ試し置き！サイズ確認とPC比較の実例｜Windows・macOS・iOS・Android](content/2026-11-26_art74_ar_furniture_placement_shopping.md) | あり | 2026-11-26 |
| #73 | 分類05: 動画・音声・音楽制作 | [通話や録音の雑音を抑える！OS 標準ノイズ抑制（声を分離）設定の実例｜Windows・macOS・iOS・Android](content/2026-11-26_art73_audio_noise_reduction_voice_clear.md) | あり | 2026-11-26 |
| #72 | 分類04: 画像・イラスト・デザイン制作 | [暗い写真・逆光写真をOS標準機能だけで自然に明るく補正する実例｜Windows・macOS・iOS・Android](content/2026-11-26_art72_photo_color_lighting_auto_enhance.md) | あり | 2026-11-26 |
| #71 | 分類03: 情報収集・リサーチ・Web利用 | [シークレットモード・プライベートブラウズで隠せること・隠せないことの実例ガイド｜Windows・macOS・iOS・Android](content/2026-11-26_art71_incognito_private_browsing_myths.md) | あり | 2026-11-26 |
| #70 | 分類02: コミュニケーション・情報共有 | [メールに大容量ファイルが送れない時の共有リンク活用＆誤送信防止の実例｜Windows・macOS・iOS・Android](content/2026-11-24_art70_email_attachment_size_limit_fix.md) | あり | 2026-11-24 |
| #69 | 分類01: 文書作成・オフィス業務・事務作業 | [住所・定型文を一発変換！OS標準「ユーザー辞書登録」と時短活用の実例｜Windows・macOS・iOS・Android](content/2026-11-24_art69_japanese_ime_dictionary_register.md) | あり | 2026-11-24 |
| #68 | 分類17: 生活・行政手続き・家計・資産管理 | [もしもの災害・緊急時に備える「緊急SOS・メディカルID・オフライン地図」設定実例｜Windows・macOS・iOS・Android](content/2026-11-24_art68_emergency_medical_id_disaster.md) | あり | 2026-11-24 |
| #67 | 分類16: 学習・教育・自己啓発 | [長文記事やPDFを耳で聴く！OS標準「読み上げ機能」の活用実例｜Windows・macOS・iOS・Android](content/2026-11-24_art67_text_to_speech_read_aloud.md) | あり | 2026-11-24 |
| #66 | 分類15: エンターテインメント・趣味 | [旅行写真を画質劣化なしで家族共有！共有アルバム＆スライドショー活用実例｜Windows・macOS・iOS・Android](content/2026-11-24_art66_photo_slideshow_album_family.md) | あり | 2026-11-24 |
| #65 | 分類14: ハードウェア・周辺機器・IoT連携 | [USB-Cケーブル・ハブで充電や画面出力ができない原因と正しい選び方実例｜Windows・macOS・iOS・Android](content/2026-11-24_art65_usb_c_cable_hub_not_charging.md) | あり | 2026-11-24 |
| #64 | 分類13: ファイル管理・バックアップ・データ復旧 | [新しいPC・スマホ買い替え時の公式データ移行＆失敗しない事前チェック実例｜Windows・macOS・iOS・Android](content/2026-11-24_art64_device_migration_new_pc_phone.md) | あり | 2026-11-24 |
| #63 | 分類12: セキュリティ・プライバシー対策 | [フィッシング詐欺・迷惑メール／SMSを見抜いてブロックする標準セキュリティ実例｜Windows・macOS・iOS・Android](content/2026-11-24_art63_phishing_spam_mail_sms_block.md) | あり | 2026-11-24 |
| #62 | 分類11: ネットワーク・サーバー・インフラ構築 | [サイトが開けない・遅い時のDNS設定（1.1.1.1 / 8.8.8.8）変更実例｜Windows・macOS・iOS・Android](content/2026-11-24_art62_dns_change_fast_safe_internet.md) | あり | 2026-11-24 |
| #61 | 分類10: システム管理・OS設定・メンテナンス | [PC・スマホの動作が重い・起動が遅い時のスタートアップ整理＆軽量化実例｜Windows・macOS・iOS・Android](content/2026-11-24_art61_startup_apps_slow_boot_fix.md) | あり | 2026-11-24 |
| #60 | 分類09: データ分析・科学計算・AI活用 | [PDFの表や紙の明細をExcel・スプレッドシートへ取り込んで集計する実例｜Windows・macOS・iOS・Android](content/2026-11-24_art60_pdf_table_to_spreadsheet_extract.md) | あり | 2026-11-24 |
| #59 | 分類08: Web制作・ブログ・デジタルマーケティング | [SNSシェア時にブログのアイキャッチ（OGP）が出ない・更新されない時の解決実例｜Windows・macOS・iOS・Android](content/2026-11-24_art59_blog_ogp_thumbnail_cache_fix.md) | あり | 2026-11-24 |
| #58 | 分類07: プログラミング・ソフトウェア開発 | [2つの文章・原稿の違いを一瞬で見抜く「差分比較（Diff）」の実例｜Windows・macOS・iOS・Android](content/2026-11-24_art58_text_diff_compare_changes.md) | あり | 2026-11-24 |
| #57 | 分類06: 3D・CAD・ものづくり | [3Dプリンター用モデル（STL）の入手・サイズ確認・データ共有の初心者実例｜Windows・macOS・iOS・Android](content/2026-11-24_art57_3d_print_stl_cloud_slicer_prep.md) | あり | 2026-11-24 |
| #56 | 分類05: 動画・音声・音楽制作 | [動画の自動字幕（ライブキャプション）表示＆字幕作成の実例｜Windows・macOS・iOS・Android](content/2026-11-24_art56_video_subtitles_captions_auto.md) | あり | 2026-11-24 |
| #55 | 分類04: 画像・イラスト・デザイン制作 | [SNS投稿前の写真ぼかし・モザイク加工と位置情報（Exif）削除の実例｜Windows・macOS・iOS・Android](content/2026-11-24_art55_photo_mosaic_exif_privacy.md) | あり | 2026-11-24 |
| #54 | 分類03: 情報収集・リサーチ・Web利用 | [ブラウザの自動入力（住所・クレカ・ID）を安全に管理・削除する実例｜Windows・macOS・iOS・Android](content/2026-11-24_art54_browser_autofill_privacy_manage.md) | あり | 2026-11-24 |
| #53 | 分類02: コミュニケーション・情報共有 | [クリップボード履歴とPC・スマホ間のコピペ連携を極める実例｜Windows・macOS・iOS・Android](content/2026-11-24_art53_clipboard_history_cross_device.md) | あり | 2026-11-24 |
| #52 | 分類01: 文書作成・オフィス業務・事務作業 | [キーボード不要！標準「音声入力」で文書・メールを高速作成する実例｜Windows・macOS・iOS・Android](content/2026-11-24_art52_voice_typing_dictation_docs.md) | あり | 2026-11-24 |
| #51 | 分類17: 生活・行政手続き・家計・資産管理 | [マイナポータル・オンライン行政手続きの読み取りエラー対策と活用実例｜Windows・macOS・iOS・Android](content/2026-11-24_art51_mynumber_digital_id_setup.md) | あり | 2026-11-24 |
| #50 | 分類16: 学習・教育・自己啓発 | [勉強・仕事に集中する「集中モード／通知制御」設定と着信逃し防止の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art50_focus_mode_notification_control.md) | あり | 2026-11-23 |
| #49 | 分類15: エンターテインメント・趣味 | [電子書籍・PDF読書の全端末同期とストレージ節約の管理実例｜Windows・macOS・iOS・Android](content/2026-11-23_art49_ebook_manga_library_sync.md) | あり | 2026-11-23 |
| #48 | 分類14: ハードウェア・周辺機器・IoT連携 | [Wi-Fiプリンターへのワイヤレス印刷設定と「オフライン」エラー解決実例｜Windows・macOS・iOS・Android](content/2026-11-23_art48_wireless_printer_airprint_setup.md) | あり | 2026-11-23 |
| #47 | 分類13: ファイル管理・バックアップ・データ復旧 | [誤削除した写真・書類をごみ箱やクラウド履歴から復元する緊急ガイド｜Windows・macOS・iOS・Android](content/2026-11-23_art47_deleted_file_trash_recovery.md) | あり | 2026-11-23 |
| #46 | 分類12: セキュリティ・プライバシー対策 | [フリーWi-Fiを安全に使うプライバシー設定とログイン画面が出ない時の対処｜Windows・macOS・iOS・Android](content/2026-11-23_art46_public_wifi_vpn_privacy_check.md) | あり | 2026-11-23 |
| #45 | 分類11: ネットワーク・サーバー・インフラ構築 | [スマホのテザリング（インターネット共有）接続手順と繋がらない時の解決実例｜Windows・macOS・iOS・Android](content/2026-11-23_art45_tethering_hotspot_connection_fix.md) | あり | 2026-11-23 |
| #44 | 分類10: システム管理・OS設定・メンテナンス | [バッテリーの減りが早い原因特定と劣化を防ぐ充電設定の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art44_battery_health_power_saving.md) | あり | 2026-11-23 |
| #43 | 分類09: データ分析・科学計算・AI活用 | [表計算ソフトでグラフ作成＆スマホでの確認・修正実例｜Windows・macOS・iOS・Android](content/2026-11-23_art43_spreadsheet_graph_chart_mobile.md) | あり | 2026-11-23 |
| #42 | 分類08: Web制作・ブログ・デジタルマーケティング | [仕事と私用を分けるブラウザ「プロファイル」管理と拡張機能トラブル対策｜Windows・macOS・iOS・Android](content/2026-11-23_art42_browser_profile_work_private.md) | あり | 2026-11-23 |
| #41 | 分類07: プログラミング・ソフトウェア開発 | [プログラミング不要で毎日を時短！標準自動化ツール活用の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art41_shortcuts_automator_routine.md) | あり | 2026-11-23 |
| #40 | 分類06: 3D・CAD・ものづくり | [模様替え・DIYの簡易図面＆手書きスケッチをPCとスマホで共有する実例｜Windows・macOS・iOS・Android](content/2026-11-23_art40_sketch_floorplan_diy_design.md) | あり | 2026-11-23 |
| #39 | 分類05: 動画・音声・音楽制作 | [音声ファイル（M4A/WAV/MP3）の変換と再生できない時の解決実例｜Windows・macOS・iOS・Android](content/2026-11-23_art39_audio_format_convert_mp3.md) | あり | 2026-11-23 |
| #38 | 分類04: 画像・イラスト・デザイン制作 | [写真の背景切り抜き・透過PNG作成を標準機能＆無料で行う実例｜Windows・macOS・iOS・Android](content/2026-11-23_art38_photo_background_remove_cutout.md) | あり | 2026-11-23 |
| #37 | 分類03: 情報収集・リサーチ・Web利用 | [増えすぎたタブ整理・リーディングリスト活用と全端末同期の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art37_reading_list_offline_articles.md) | あり | 2026-11-23 |
| #36 | 分類02: コミュニケーション・情報共有 | [Web会議（Zoom/Teams/Meet）でマイク・カメラが使えない時の解決実例｜Windows・macOS・iOS・Android](content/2026-11-23_art36_web_meeting_mic_camera_trouble.md) | あり | 2026-11-23 |
| #35 | 分類01: 文書作成・オフィス業務・事務作業 | [写真・スクショから文字をコピー（OCR文字認識）する標準機能の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art35_text_ocr_image_to_text.md) | あり | 2026-11-23 |
| #34 | 分類17: 生活・行政手続き・家計・資産管理 | [カレンダー予定の家族共有・全端末同期と通知が来ない時の対処実例｜Windows・macOS・iOS・Android](content/2026-11-23_art34_household_budget_calendar_sync.md) | あり | 2026-11-23 |
| #33 | 分類16: 学習・教育・自己啓発 | [Web翻訳・カメラ翻訳・音声翻訳の使い分けとオフライン翻訳の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art33_language_translation_ocr_camera.md) | あり | 2026-11-23 |
| #32 | 分類15: エンターテインメント・趣味 | [動画・音楽のオフライン保存とダウンロードできない・容量圧迫の対策実例｜Windows・macOS・iOS・Android](content/2026-11-23_art32_offline_music_video_download.md) | あり | 2026-11-23 |
| #31 | 分類14: ハードウェア・周辺機器・IoT連携 | [外部モニター・サブディスプレイ接続の設定と映らない・解像度ズレ対処｜Windows・macOS・iOS・Android](content/2026-11-23_art31_dual_monitor_external_display.md) | あり | 2026-11-23 |
| #30 | 分類13: ファイル管理・バックアップ・データ復旧 | [ZIPファイルの圧縮・解凍と文字化け・開けない時の解決実例｜Windows・macOS・iOS・Android](content/2026-11-23_art30_zip_unzip_mojibake_password.md) | あり | 2026-11-23 |
| #29 | 分類12: セキュリティ・プライバシー対策 | [PC・スマホ紛失時の遠隔ロック・位置検索（探す機能）の設定実例｜Windows・macOS・iOS・Android](content/2026-11-23_art29_lost_device_find_lock_wipe.md) | あり | 2026-11-23 |
| #28 | 分類11: ネットワーク・サーバー・インフラ構築 | [Wi-Fiが遅い・突然切れる原因の切り分けと改善チェック実例｜Windows・macOS・iOS・Android](content/2026-11-23_art28_wifi_slow_disconnect_fix.md) | あり | 2026-11-23 |
| #27 | 分類10: システム管理・OS設定・メンテナンス | [OSアップデートが終わらない・失敗するときの安全な対処手順｜Windows・macOS・iOS・Android の比較ガイド](content/2026-11-23_art27_os_update_stuck_recovery.md) | あり | 2026-11-23 |
| #26 | 分類09: データ分析・科学計算・AI活用 | [生成AI（ChatGPT/Gemini）をPCとスマホで連携・履歴活用する実例｜Windows・macOS・iOS・Android](content/2026-11-23_art26_ai_chat_history_prompt_sync.md) | あり | 2026-11-23 |
| #25 | 分類08: Web制作・ブログ・デジタルマーケティング | [QRコード作成・読み取りとPC〜スマホ間のURL即時共有実例｜Windows・macOS・iOS・Android](content/2026-11-23_art25_qr_code_short_url_share.md) | あり | 2026-11-23 |
| #24 | 分類07: プログラミング・ソフトウェア開発 | [初心者向けMarkdownメモの書き方と全端末同期・プレビュー実例｜Windows・macOS・iOS・Android](content/2026-11-23_art24_markdown_editor_sync_beginners.md) | あり | 2026-11-23 |
| #23 | 分類06: 3D・CAD・ものづくり | [スマホの計測・3Dスキャンで家具サイズや間取りを確認・共有する実例｜Windows・macOS・iOS・Android](content/2026-11-23_art23_room_3d_scan_floorplan_measure.md) | あり | 2026-11-23 |
| #22 | 分類05: 動画・音声・音楽制作 | [ボイスメモ・会議録音の文字起こしと音声ファイル共有の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art22_voice_memo_transcription_sync.md) | あり | 2026-11-23 |
| #21 | 分類04: 画像・イラスト・デザイン制作 | [Instagram 投稿ワークフロー：PC デザインからスマホ投稿まで｜Windows・macOS・iOS・Android](content/2026-11-23_art21_social_media_schedule.md) | あり | 2026-11-23 |
| #20 | 分類03: 情報収集・リサーチ・Web 利用 | [クロスデバイス検索：ブラウザ間でのブックマークとメモ共有｜Windows・macOS・iOS・Android](content/2026-11-23_art20_news_verification_flow.md) | あり | 2026-11-23 |
| #19 | 分類02: コミュニケーション・情報共有 | [PC での PDF 注釈とスマホからの即時返答｜Windows・macOS・iOS・Android](content/2026-11-23_art19_meeting_notes_sync.md) | あり | 2026-11-23 |
| #18 | 分類01: 文書作成・オフィス業務・事務作業 | [複数 OS で同時編集：Google ドキュメント vs ローカルファイル｜Windows・macOS・iOS・Android](content/2026-11-23_art18_office_collab.md) | あり | 2026-11-23 |
| #17 | 分類17: 生活・行政手続き・家計・資産管理 | [領収書スキャン・確定申告データの整理と安全な保存手順｜Windows・macOS・iOS・Android](content/2026-11-23_art17_etax_receipt_scan_pdf_archive.md) | あり | 2026-11-23 |
| #16 | 分類16: 学習・教育・自己啓発 | [デジタル学習ノート・暗記カードの全端末同期とトラブル対策｜Windows・macOS・iOS・Android](content/2026-11-23_art16_digital_notes_sync_study.md) | あり | 2026-11-23 |
| #15 | 分類15: エンターテインメント・趣味 | [画面ミラーリング・テレビ投影の実例と映らない・音ズレ対処｜Windows・macOS・iOS・Android](content/2026-11-23_art15_screen_mirroring_casting.md) | あり | 2026-11-23 |
| #14 | 分類14: ハードウェア・周辺機器・IoT連携 | [Bluetooth機器のマルチペアリング設定と繋がらない時の解決法｜Windows・macOS・iOS・Android](content/2026-11-23_art14_bluetooth_multi_device_switch.md) | あり | 2026-11-23 |
| #13 | 分類13: ファイル管理・バックアップ・データ復旧 | [外付けSSDを4OSで共用するバックアップ手順と認識しない時の対処｜Windows・macOS・iOS・Android](content/2026-11-23_art13_external_ssd_photo_backup.md) | あり | 2026-11-23 |
| #12 | 分類12: セキュリティ・プライバシー対策 | [パスキー・パスワード管理＆2段階認証の安全な同期実例｜Windows・macOS・iOS・Android](content/2026-11-23_art12_passkey_password_security.md) | あり | 2026-11-23 |
| #11 | 分類11: ネットワーク・サーバー・インフラ構築 | [自宅LANの共有フォルダ・NAS（SMB）接続とエラー解決の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art11_lan_smb_file_sharing.md) | あり | 2026-11-23 |
| #10 | 分類10: システム管理・OS設定・メンテナンス | [ストレージ容量不足の原因特定と安全な空き容量確保の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art10_storage_cleanup_disk_usage.md) | あり | 2026-11-23 |
| #09 | 分類09: データ分析・科学計算・AI活用 | [CSV文字化け（UTF-8/Shift_JIS）の確実な直し方と実例｜Windows・macOS・iOS・Android](content/2026-11-23_art09_csv_encoding_mojibake_fix.md) | あり | 2026-11-23 |
| #08 | 分類08: Web制作・ブログ・デジタルマーケティング | [Webサイトの表示確認・スーパーリロード＆キャッシュ削除の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art08_blog_website_mobile_preview.md) | あり | 2026-11-23 |
| #07 | 分類07: プログラミング・ソフトウェア開発 | [初心者向けGitHub・コード閲覧とブラウザ開発環境の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art07_github_code_browser_mobile.md) | あり | 2026-11-23 |
| #06 | 分類06: 3D・CAD・ものづくり | [3Dデータ（STL/OBJ/AR）の閲覧・確認の実例ガイド｜Windows・macOS・iOS・Android](content/2026-11-23_art06_3d_ar_model_viewer.md) | あり | 2026-11-23 |
| #05 | 分類05: 動画・音声・音楽制作 | [動画の圧縮・トリミング・MP4共有の実例と再生エラー対処｜Windows・macOS・iOS・Android](content/2026-11-23_art05_video_compression_mp4.md) | あり | 2026-11-23 |
| #04 | 分類04: 画像・イラスト・デザイン制作 | [画像の一括リサイズ＆HEIC/WebP変換の実例ガイド｜Windows・macOS・iOS・Android](content/2026-11-23_art04_batch_image_resize_webp.md) | あり | 2026-11-23 |
| #03 | 分類03: 情報収集・リサーチ・Web利用 | [スクリーンショット・画面録画の最短手順と保存先トラブル対処｜Windows・macOS・iOS・Android](content/2026-11-23_art03_screenshot_screen_recording.md) | あり | 2026-11-23 |
| #02 | 分類02: コミュニケーション・情報共有 | [クラウドストレージ同期と共有トラブル解決の実例｜Windows・macOS・iOS・Android](content/2026-11-23_art02_cross_os_cloud_sync_conflict.md) | あり | 2026-11-23 |
| #01 | 分類01: 文書作成・オフィス業務・事務作業 | [PDFの結合・分割・圧縮を無料で行う実例ガイド｜Windows・macOS・iOS・Android](content/2026-11-23_art01_pdf_merge_split_compress.md) | あり | 2026-11-23 |
