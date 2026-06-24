# docker-compose依存グラフビジュアライザー

docker-compose.ymlのYAMLを貼り付けると、サービス間のdepends_on依存関係を有向グラフで描画するシングルページアプリ。

## 機能
- YAMLパーサーを内蔵（js-yaml等の外部ライブラリ不使用）でサービスを最大15件抽出
- Canvasに有向グラフを描画（サービスノード + depends_onエッジ矢印）、ドラッグ移動・パン・ズーム対応
- ポート公開サービスを緑色ノードで強調表示
- ノードをクリックするとサービス詳細（image / ports / volumes / environment件数）をサイドパネルに表示
- SVGエクスポート機能（Canvas→SVG変換でダウンロード）

## 技術メモ
フォースディレクティッドレイアウト（簡易実装）、Canvas 2D API、SVG文字列生成、Tailwind CSS CDN。
