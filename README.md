# usedDatasetForMasterThesis
## 実験に用いたLODデータセット
[データセット](datasets_list.csv)は、修士論文でトピックとメタデータタームの用法記述の生成に用いた986件のLODデータセットの一覧です。VOYAGEの収録データセットから論文6.1節の条件に従って抽出した対象を、VOYAGEデータセットIDの昇順で掲載しています。
また、分野はLOD cloudのタグに基づいており、付与されていないもの、user_generatedであるものに対しては人手で付与しています。

### CSVの列
|列名|内容|
|---|---|
|VOYAGEデータセットID|VOYAGEで付与されたデータセットの識別子|
|データセット名|データセットの名称|
|分野|本研究の集計に用いた分野区分|


文字コードはUTF-8（BOM付き）です。
出典とライセンス
出典は、Qing Shi、Junrui Wang、Jeff Z. Pan、Gong Chengによる VOYAGE: A Large Collection of Vocabulary Usage in Open RDF Datasetsです。VOYAGEは CC BY 4.0 で公開されています。VOYAGE公開データ（Zenodo、DOI 10.5281/zenodo.7902675）

本研究では、VOYAGEの収録データセットのうち実験に使用した986件のIDと名称を一覧化し、分野を記載しました。各データセットのRDFダンプURLは、VOYAGEの datasets.json で対応するIDを照合して確認できます。
