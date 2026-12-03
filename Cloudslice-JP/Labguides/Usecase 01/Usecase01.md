# ユースケース1 - セマンティクスからインサイトへ：Fabric IQ Ontology(オントロジー)とFabric Data Agentsの活用

## はじめに

現代のデータプラットフォームには、**ビジネスを中心としたセマンティックレイヤー**が必要です。これは、ビジネスを独自の用語で記述し、多様なデータソース全体で一貫して機能する共有モデルです。**Microsoft Fabric IQ**の「**オントロジー（プレビュー）**」機能は、まさにこのレイヤーを提供するものです。オントロジーでは、**エンティティタイプ**（店舗、製品、出荷といったビジネス上の概念）、その**プロパティ**、エンティティ間の**関係**、およびビジネスルールを定義し、それらの定義をOneLake内の実際のデータ（レイクハウスのテーブル、イベントハウス（ストリーミング）のテーブル、Power BIのセマンティックモデルなど）に紐付けます。

オントロジーを配置すると、ユーザーや AI エージェントはそれをグラフとして探索し、基盤となるテーブルや結合を知らなくても**自然言語**で質問できます。

このラボは、Microsoft Learn のチュートリアル シリーズ[Ontology (preview) tutorial](https://learn.microsoft.com/fabric/iq/ontology/tutorial-0-introduction)に基づいています。

## シナリオ

**Lakeshore Retail** は、地域の配送センターから供給される店舗を通じて、一般商品、生鮮品、冷凍製品（アイスクリームなど）を販売する架空の多地域小売業者です。

Lakeshore Retail のデータは、複数のシステムに分散しています。

- 所在地（店舗および配送センター）、製品、サプライヤー、在庫状況、出荷、冷却ユニットに関する**レイクハウス テーブル**

- 各店舗の冷却ユニットから取得される**ストリーミング テレメトリ**（温度、湿度、ドアの状態）を格納する eventhouse

- 販売取引と販売メジャーを含む **Power BI セマンティック モデル**。

オペレーション チームは、次のようなドメイン横断の質問に迅速に回答する必要があります。

*West にある優先度の高い店舗のうち、冷凍製品の在庫が安全在庫を下回り、最近冷蔵温度の例外が発生し、店頭在庫率が目標を下回っている店舗はどれですか。各店舗について、次回の入荷と予定到着日を表示します。*

これに今日回答するには、在庫、テレメトリ、場所、出荷データを手作業で結合する必要があります。このラボでは、あなたは Lakeshore Retail のデータ エンジニアです。これらすべてのソースをビジネス用語で接続する RetailSalesオントロジ という名前のオントロジーを構築し、説明とビジネス ルールで拡充し、グラフとして探索し、オントロジ エージェントを使用してシナリオの質問に自然言語で回答します。

## 目的

このラボを完了すると、次のことができるようになります。

- lakehouse、eventhouse、セマンティック モデルをデータソースとして使用して Microsoft Fabricワークスペースを準備

- **オントロジ (プレビュー)** アイテムを作成し、継承されたエンティティ タイプを含むエンティティ タイプを定義

- OneLake テーブルの静的データ、eventhouse の時系列データ、Power BI セマンティック モデルにエンティティ タイプをバインド

- 実際のビジネス プロセスを表すリレーションシップ タイプを作成（例：Store operates Refrigeration Unit）

- エンティティ、プロパティ、関係のメタデータとビジネスルールを使用してオントロジーを拡充

- キャンバスビュー、エンティティインスタンス、マテリアライズドグラフ、パスクエリを使用してオントロジーを探索および検証

- **オントロジ エージェント**を使用して自然言語で質問

## アーキテクチャ

<table>
<colgroup>
<col style="width: 23%" />
<col style="width: 76%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>コンポーネント</strong></th>
<th><strong>ラボでの役割</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Fabric ワークスペース Fabric IQ オントロジ&lt;number&gt;</td>
<td>ラボのすべての項目を含む</td>
</tr>
<tr class="even">
<td>Lakehouse IQ_Lakehouse</td>
<td>静的データ：場所、製品、サプライヤー、在庫位置、出荷、<br />
冷蔵ユニット</td>
</tr>
<tr class="odd">
<td>Eventhouse TelemetryDataEH（KQL データベース）</td>
<td>ストリーミングデータ：RefrigerationTelemetry テーブル</td>
</tr>
<tr class="even">
<td>セマンティック モデル SalesReport</td>
<td>販売取引と指標（粗利益率、純売上高）</td>
</tr>
<tr class="odd">
<td>オントロジ RetailSales<br />
オントロジ</td>
<td>データに紐付けられたビジネスエンティティタイプ、関係、メタデータ、ルール</td>
</tr>
<tr class="even">
<td>グラフモデル</td>
<td>探索およびパス問い合わせのための、オントロジーの<br />
具現化されたグラフ</td>
</tr>
<tr class="odd">
<td>オントロジ エージェント (プレビュー)</td>
<td>オントロジーに関する自然言語の質問に回答するCopilot</td>
</tr>
</tbody>
</table>

## 対象オントロジー

<table>
<colgroup>
<col style="width: 16%" />
<col style="width: 12%" />
<col style="width: 70%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>エンティティタイプ</strong></th>
<th><strong>継承元</strong></th>
<th><strong>デー</strong> <strong>タソース</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Location</td>
<td></td>
<td>IQ_Lakehouse &gt; dimlocations</td>
</tr>
<tr class="even">
<td>Store</td>
<td>Location</td>
<td>IQ_Lakehouse &gt; dimlocations</td>
</tr>
<tr class="odd">
<td>Distribution Center</td>
<td>Location</td>
<td>IQ_Lakehouse &gt; dimlocations</td>
</tr>
<tr class="even">
<td>Product</td>
<td></td>
<td>IQ_Lakehouse &gt; dimproducts</td>
</tr>
<tr class="odd">
<td>Frozen Product</td>
<td>Product</td>
<td>IQ_Lakehouse &gt; dimproducts</td>
</tr>
<tr class="even">
<td>Perishable Product</td>
<td>Product</td>
<td>IQ_Lakehouse &gt; dimproducts</td>
</tr>
<tr class="odd">
<td>Inventory</td>
<td></td>
<td>IQ_Lakehouse &gt; fact_inventory_positions</td>
</tr>
<tr class="even">
<td>Supplier</td>
<td></td>
<td>IQ_Lakehouse &gt; dimsuppliers</td>
</tr>
<tr class="odd">
<td>Shipment</td>
<td></td>
<td>IQ_Lakehouse &gt; factshipments</td>
</tr>
<tr class="even">
<td>Refrigeration Unit</td>
<td></td>
<td>IQ_Lakehouse &gt; dim_refrigeration_units</td>
</tr>
<tr class="odd">
<td>Refrigeration Telemetry</td>
<td></td>
<td>TelemetryDataEH &gt; RefrigerationTelemetry</td>
</tr>
<tr class="even">
<td>Sale</td>
<td></td>
<td>SalesReport semantic model &gt; Sales (オントロジ<br />
エージェントによる作成)</td>
</tr>
</tbody>
</table>

## 前提条件

- **Microsoft Fabric 対応容量上**のワークスペース。

- Fabric 管理者が、**Ontology (preview)** 項目、Fabric 項目、および Copilot / Azure OpenAI 機能（オントロジ エージェントに必要）のテナント設定を有効にしていること。

- ラボ VM の **C:\LabFiles\Lab1**にあるラボファイル：静的データを含む 6 つの CSVファイル、**refrigeration_telemetry.csv**、および **SalesReport.pbix**

**注：** Microsoft Fabric の オントロジ、オントロジ エージェントおよびグラフはプレビュー段階です。画面やラベルは若干変更される場合があります。AI が生成した回答は不正確な場合があるため、重要な回答は必ずソースデータと照合します。

# 演習 1: 環境を設定

この演習では、オントロジー用の 3 つのデータ ソースを準備します。静的データを含むレイクハウス、ストリーミング データを含むイベントハウス、売上データを含む Power BIセマンティック モデルです。

## タスク 1: Fabric ワークスペースを作成

1.  ブラウザーを開き、+++https://app.fabric.microsoft.com/+++ に移動して、資格情報でサインインします。

|            |                                                  |
|------------|--------------------------------------------------|
| ユーザー名 | +++@lab.CloudPortalCredential(User1).Username+++ |
| Password   | +++@lab.CloudPortalCredential(User1).Password+++ |

2.  Fabric ホーム ページで、**+ New workspace**を選択します。

    ![](./media/image1.png)

3.  **Create a workspace**ペインで、次の詳細を入力します。

    - **Name**: +++Fabric IQ Ontology@lab.LabInstance.Id+++**（名前は一意である必要があります）**

    - **Advanced**を展開します。

    ![](./media/image2.png)

4.  **License mode**で **Fabric** を選択し、**Apply**を選択します。

    ![](./media/image3.png)

5.  新しいワークスペースが開きます。

    ![](./media/image4.png)

## タスク 2：レイクハウスを作成

1.  ワークスペースで、**+ New item**を選択します。

    ![](./media/image5.png)

2.  ［Lakehouse］でフィルターし、選択します。

    ![](./media/image6.png)

3.  **New Lakehouse**ダイアログで、**Name**ボックスに +++IQ_Lakehouse+++ と入力し、［**Lakehouse スキーマ**］チェックボックスをオフにして、［**Create**］を選択します。

    ![](./media/image7.png)

    **注：** Microsoft Learn のチュートリアルでは **［Lakehouse スキーマ］** が選択されたままになっており、その場合、テーブルは dbo スキーマに作成されます。このラボの残りの手順は、どちらの場合でも機能します。

4.  レイクハウスが開きます。**Successfully created SQL analytics endpoint**という通知が表示されるまで待ちます。

    ![](./media/image8.png)

    ![](./media/image9.png)

## タスク 3：静的データをレイクハウスのテーブルに読み込む

1.  **IQ_Lakehouse** ページの**Get data in your lakehouse**で、**Upload files**を選択します。

    ![](./media/image10.png)

2.  **Upload files**ペインで、フォルダー アイコンを選択します。

    ![](./media/image11.png)

3.  **C:\LabFiles\Lab1** に移動し、6 つの CSV ファイル **dim_refrigeration_units、dimlocations、dimproducts、dimsuppliers、fact_inventory_positions、factshipments** を選択して、［**Open**］を選択します。

    ![](./media/image12.png)

    **重要：refrigeration_telemetry.csv** または **SalesReport.pbix** をアップロードしないでください。この演習の後半で、これらを eventhouse と workspace に読み込みます。

4.  **Upload** を選択します。

    ![](./media/image13.png)

5.  6 つすべてのファイルがアップロードされたことを確認し、X を選択して Upload filesペインを閉じます。

    ![](./media/image14.png)

6.  **Explorer** で **Files** を選択し、6 つのファイルが一覧表示されていることを確認します。必要に応じて **Refresh** を選択します。

    ![](./media/image15.png)

7.  **dim_refrigeration_units.csv** にカーソルを合わせ、... を選択してから、**Load to Tables \> New table** を選択します。

    ![](./media/image16.png)

    ![](./media/image17.png)

8.  **Load file to new table** ダイアログで、既定のテーブル名と設定をそのまま使用し、**Load** を選択します。

    ![](./media/image18.png)

9.  **dim_refrigeration_units** テーブルが **Tables** の下に表示されることを確認します。

    ![](./media/image19.png)

    **注：** テーブルを表示してデータをプレビューするには、**Refresh** を複数回選択する必要がある場合があります。

10. 残りの 5 つのファイルそれぞれについて、手順 7～9 を繰り返します。たとえば、**dimlocations.csv** では、**... \> Load to Tables \> New table** を選択してから、Load を選択します。

    ![](./media/image20.png)

    ![](./media/image21.png)

11. 完了すると、lakehouse には 6 つのテーブルが含まれます：dim_refrigeration_units、dimlocations、dimproducts、dimsuppliers、fact_inventory_positions、factshipments。既定のテーブル名は、小文字にしたファイル名です。

    ![](./media/image22.png)

12. 左側のナビゲーション バーで、ワークスペース **Fabric IQ Ontology\<number\>** を選択します。

    ![](./media/image23.png)

## タスク 4：ストリーミング データをイベントハウスに読み込む

1.  ワークスペースで、**+ New item**を選択し、次に「**Eventhouse**」を選択します。

    ![](./media/image24.png)

2.  **Eventhouse name**として +++TelemetryDataEH+++ と入力し、「Create」を選択します。

    ![](./media/image25.png)

3.  準備が完了すると、イベントハウスが開きます。同じ名前の KQL データベースが自動的に作成されます。

    ![](./media/image26.png)

4.  **KQL databases**で **TelemetryDataEH** を選択して、データベースを開きます。

    ![](./media/image27.png)

    ![](./media/image28.png)

5.  リボンで、**Get data \> Local file**を選択します。

    ![](./media/image29.png)

6.  **Select or create a destination table**で、**+ New table**を選択します。

    ![](./media/image30.png)

7.  テーブル名として +++RefrigerationTelemetry+++ と入力し、チェック マークを選択してから、「**Browse for files**」を選択します。

    ![](./media/image31.png)

    ![](./media/image32.png)

8.  **C:\LabFiles\Lab1** に移動し、**refrigeration_telemetry.csv** を選択して、「Open」を選択します。

    ![](./media/image33.png)

9.  「**Next**」を選択します。

    ![](./media/image34.png)

10. 「**Inspect the data**」ページで、列（**TelemetryId、UnitId、Timestamp、TemperatureC** など）を確認し、「**Finish**」を選択します。

    ![](./media/image35.png)

11. 取り込みに「**1 blobs: 1 succeeded, 0 failed**」と表示されるまで待ち、「**Close**」を選択します。

    ![](./media/image36.png)

12. KQL データベースに **RefrigerationTelemetry** テーブルが表示されていることを確認します。

    ![](./media/image37.png)

13. 左側のナビゲーション バーで、ワークスペースを選択します。

    ![](./media/image38.png)

## タスク 5: セマンティック モデルをアップロード

1.  ワークスペースで、「インポート」\>「レポート、ページ分割されたレポート、またはブック」\>「このコンピューターから」を選択します。

    ![](./media/image39.png)

2.  **C:\LabFiles\Lab1** に移動し、SalesReport.pbix を選択して、「**Open**」を選択します。

    ![](./media/image40.png)

3.  **SalesReport** レポートと、同じ名前の **SalesReport** セマンティック モデルがワークスペースに表示されていることを確認します。

    ![](./media/image41.png)

# 演習 2: オントロジーを構築

この演習では、オントロジー項目とその**エンティティ タイプ**を作成します。エンティティ タイプは、ビジネス オブジェクトのタイプを表します。データ ソース内の列にバインドして、そのプロパティを作成します。また、**継承**も使用します。子エンティティ タイプ（たとえば、*Store*）は、親エンティティ タイプ（*Location*）のすべてのプロパティを継承します。

## タスク 1: オントロジー項目を作成

1.  ワークスペースで、**+ New item** を選択します。**オントロジ (プレビュー)** を検索して選択します。

    ![](./media/image42.png)

2.  **New** **Ontology** ダイアログで、**Name** に +++RetailSalesOntology+++ と入力し、Location はワークスペースのままにして、**Create** を選択します。

    ![](./media/image43.png)

    **ヒント:** オントロジー名は文字で始める必要があり、文字、数字、アンダースコアのみを含めることができます。スペースやダッシュは使用しないでください。

    **重要:** Fabric でオントロジー項目を作成できない場合は、必要なテナント設定が有効になっていることを管理者に確認してもらってください。

3.  オントロジーが構成キャンバス上に開きます。

    ![](./media/image44.png)

## タスク 2: Location エンティティ タイプを作成

1.  リボンで、**+ Add entity type** を選択します。

    ![](./media/image45.png)

2.  **Entity type name** に +++Location+++ と入力し、**Add Entity Type** を選択します。

    ![](./media/image46.png)

3.  **Location** エンティティ タイプがキャンバスと **Explorer** に追加されます。

    ![](./media/image47.png)

4.  キャンバスで、**Location** の横にある ... を選択し、次に **Bind data** を選択します。

    ![](./media/image48.png)

5.  **Add a data source** で、**Add** を選択します。

    ![](./media/image49.png)

6.  **OneLake カタログ**で **IQ_Lakehouse** を展開し、**dimlocations** テーブルを選択してから、**Select table** を選択します。

    ![](./media/image50.png)

7.  ソースを確認します。**dimlocations** は **Primary source** として設定されています。

    ![](./media/image51.png)

8.  **Entity type properties**を選択します。

    ![](./media/image52.png)

9.  **dimlocations** テーブルの列が、提案されたプロパティ（LocationId、LocationType、Name、Region、City など）として入力されます。変更せずに、**Create** を選択します。

    ![](./media/image53.png)

10. **Entity type updated successfully** と表示されたら、**Cancel** を選択してバインド ページを閉じます。

    ![](./media/image54.png)

11. エンティティ タイプの **Configure** ページが開き、そのプロパティとデータ ソースが表示されます。

    ![](./media/image55.png)

## タスク 3: ストアエンティティ タイプを作成（Location から継承）

1.  **Home**を選択して構成キャンバスに戻ります。

    ![](./media/image56.png)

2.  リボンで、**+ Add entity type**を選択します。

    ![](./media/image57.png)

3.  **Entity type name**として +++Store+++ と入力します。**Additional configuration**を展開し、**Choose entity to inherit from (optional)** を **Location** に設定してから、**Add Entity Type**を選択します。

    ![](./media/image58.png)

4.  **Store** エンティティ型がキャンバスに表示されます。

    ![](./media/image59.png)

5.  **Explorer**で **Store** を選択した状態で、**View Entity Type details**を選択します。

    ![](./media/image60.png)

6.  ［**Configure**］タブで、**Store**にすでにプロパティがあることを確認します。これらは **Location** から継承されていますが、**データ ソース**は［**Unbound**］です。

    ![](./media/image61.png)

7.  **Manage property bindings \> Add binding and properties**を選択します。

    ![](./media/image62.png)

8.  **Add**を選択します。

    ![](./media/image63.png)

9.  **IQ_Lakehouse** を展開し、**dimlocations** を選択してから、**Select table**を選択します。

    ![](./media/image64.png)

10. **Entity type properties**を選択し、各プロパティにソース列があることを確認してから、**Create**を選択します。

    ![](./media/image65.png)

11. 「**Entity type updated successfully**」と表示されたら、「**Cancel**」を選択します。

    ![](./media/image66.png)

    **注**: **Store** と **Distribution** **Center** はどちらも **dimlocations** テーブルを使用します。**LocationType** 列（STORE または DC）によって区別されます。演習4 のエンティティの説明でこれを文書化します。

## タスク 4: 残りのエンティティの種類を作成

同じ手順で次のエンティティの種類を作成します。それぞれについて、記載されたテーブルをバインドし、すべてのソース列をプロパティとして保持します。

| **エンティティ タイプ名** | **継承元** | **データ ソース テーブル**                |
|---------------------------|------------|-------------------------------------------|
| Distribution Center       | Location   | IQ_Lakehouse \> dimlocations              |
| Product                   |            | IQ_Lakehouse \> dimproducts               |
| Frozen Product            | Product    | IQ_Lakehouse \> dimproducts               |
| Perishable Product        | Product    | IQ_Lakehouse \> dimproducts               |
| Inventory                 |            | IQ_Lakehouse \> fact_inventory_positions  |
| Supplier                  |            | IQ_Lakehouse \> dimsuppliers              |
| Shipment                  |            | IQ_Lakehouse \> factshipments             |
| Refrigeration Unit        |            | IQ_Lakehouse \> dim_refrigeration_units   |
| Refrigeration Telemetry   |            | TelemetryDataEH \> RefrigerationTelemetry |

次の手順では、最初のいくつかを例として示します。

1.  **Distribution Center: Home \> + Add entity type**を選択します。+++Distribution Center+++ と入力し、**Additional configuration**を展開して、親として **Location** を選択し、**Add Entity Type**を選択します。

    ![](./media/image67.png)

    ![](./media/image68.png)

2.  **Distribution Center \> Bind data**の横にある ... を選択し、**Add**を選択して、**IQ_Lakehouse \> dimlocations** を選択し、**Select table**を選択します。

    ![](./media/image69.png)

    ![](./media/image70.png)

    ![](./media/image71.png)

3.  **Entity type properties \> Create**を選択し、「**Entity type updated successfully**」と表示されたら、「**Cancel**」を選択します。「**Configure**」ページにバインドされたプロパティが表示されます。

    ![](./media/image72.png)

    ![](./media/image73.png)

    ![](./media/image74.png)

4.  **Product: Home \> + Add entity type**を選択し、+++Product+++ と入力して、「**Add Entity Type」** を選択します。

    ![](./media/image75.png)

    **注:** ここに記載されているとおり、**Product**（または複数形の *Products*）を使用します。GQLで予約語となっている **ORDER** などのエンティティの種類名は避けてください。

5.  **... \> Bind data \> Add**の順に選択し、**IQ_Lakehouse \> dimproducts** を選択して**Select table**を選択し、次に**Entity type properties \> Create**の順に選択してから、**Cancel**を選択します。

    ![](./media/image76.png)

    ![](./media/image77.png)

    ![](./media/image78.png)

6.  **Frozen Product：Home \> + Add entity type**を選択し、+++Frozen Product+++と入力して、**Product** を親として設定し、「**Add Entity Type**」を選択します。同じ方法で **IQ_Lakehouse \> dimproducts** にバインドします。

    ![](./media/image79.png)

    ![](./media/image80.png)

7.  上の表にあるテーブルを使用して、**Perishable Product**（親は **Product**）、**Inventory、Supplier、Shipment、Refrigeration Unit** も同じ方法で作成します。

8.  **Refrigeration Telemetry：Home \> + Add entity type**を選択し、**「+++** Refrigeration Telemetry **+++」** と入力して、「**Add Entity Type」** を選択します。

    ![](./media/image81.png)

9.  **... \> Bind data \> Add**の順に選択します。**OneLake catalog**で **TelemetryDataEH** \> **TelemetryDataEH**（KQLデータベース）を展開し、**RefrigerationTelemetry** テーブルを選択して、「**Select table**」を選択します。

    ![](./media/image82.png)

    **注：** このエンティティ型では、データ ソースとして lakehouse テーブルではなく eventhouse テーブルを使用します。

10. 「**Entity type properties**」を選択し、プロパティ（**TelemetryId、UnitId、Timestamp、TemperatureC、HumidityPct、DoorOpen** など）を確認して、「**Create**」を選択し、次に「**Cancel**」を選択します。

    ![](./media/image83.png)

11. **チェックポイント：**「**Home**」を選択します。エクスプローラーには、Location、Store、Distribution Center、Product、Frozen Product、Perishable Product、Inventory、Supplier、Shipment、Refrigeration Unit、Refrigeration Telemetry の 11 個のエンティティ型が一覧表示されます。

    ![](./media/image84.png)

## タスク 5：オントロジ エージェント を使用して Sale エンティティ型を追加

**Ontology agent**では、オントロジーを*構築する*こともできます。このタスクでは、これを使用して SalesReport セマンティック モデルにバインドされた **Sale** エンティティ型を作成します。

1.  リボンで「**Ontology agent**」を選択します。エージェントが右側のペインで **Plan** モードで開きます。

    ![](./media/image85.png)

    **注: Plan** モードでは、エージェントはオントロジーをクエリして探索し、変更を提案できますが、何も変更しません。**Act** モードでは、変更を適用します。

2.  「**Say something**」ボックスに次のプロンプトを入力し、「**Send**」を選択します。

    +++Create a new entity type called Sale, bound to data in the Sales table from the SalesReport semantic model inside this workspace.+++

    ![](./media/image86.png)

3.  エージェントが新しいエンティティ タイプのプランを作成します。「**Enrichment added**」の概要を確認します。

    ![](./media/image87.png)

4.  トグルを **Act** に切り替え、+++Apply the entity type plan+++ と入力して、「**Send**」を選択します。

    ![](./media/image88.png)

5.  エージェントがオントロジーの変更を生成するまで待ちます。

    ![](./media/image89.png)

6.  エージェントが **Sale** エンティティ タイプをキャンバスに追加し、結果を報告します。

    ![](./media/image90.png)

    **注:** 他のドラフト定義との競合により、適用が部分的だったとエージェントが報告する場合があります。**Sale が存在していれば**、続行できます。

7.  **Explorer** で **Sale** を選択し、「**View Entity Type details**」を選択します。

    ![](./media/image91.png)

8.  プロパティ（**Channel、CostAmount、NetSalesAmount、ProductId、SaleId** など）がセマンティックモデルの **Sales** テーブルにバインドされていることを確認します。

    ![](./media/image92.png)

9.  **Metrics** まで下にスクロールし、**Gross Margin %** と **Net Sales** の 2 つのメトリックが、セマンティック モデルの DAX メジャーから追加されていることを確認します。

    ![](./media/image93.png)

# 演習 3: リレーションシップの種類を作成

リレーションシップの種類は、始点エンティティの種類を対象エンティティの種類に接続します。このラボでは、プロパティによってそれらをリンクします。**始点プロパティ**と**対象プロパティ**には同じ値が含まれている必要があります。

## タスク 1: Store operates Refrigeration Unit を作成

1.  キャンバスで、エンティティの種類の横にある ... を選択し、**Add relationship type** を選択します（またはリボンで **Add relationship** を選択します）。

    ![](./media/image94.png)

2.  次の詳細を入力し、**Create** を選択します。

    - **Relationship type name: +++operates+++**

    - **Origin entity type: Store**

    - **Target entity type: Refrigeration Unit**

    ![](./media/image95.png)

3.  **Store** と **Refrigeration Unit** の間に、キャンバス上でリレーションシップが表示されます。

    ![](./media/image96.png)

4.  **operates** リレーションシップを選択して、その設定を開きます。

    ![](./media/image97.png)

5.  このページには 3 つのセクションがあります。**Origin entity type**（Store）、**Relationship**（operates）、**Target entity type**（Refrigeration Unit）です。**Use mapping table?** は **Off** のままにします。

    ![](./media/image98.png)

6.  Origin entity type の下の **Property** で **LocationId** を選択します。Target entity type の下の **Property** で **StoreId** を選択します。**Save** を選択します。

    ![](./media/image99.png)

    **注:** これらの設定により、**Store の LocationId** が Refrigeration Unit の **StoreId** と一致します。

7.  **Successfully updated the relationship type** が表示されたら、**Cancel** を選択します。

    ![](./media/image100.png)

8.  **Store** の **Configure** ページの **Relationships** セクションに、新しいリレーションシップが表示されます。

    ![](./media/image101.png)

## タスク 2: 残りのリレーションシップタイプを作成

1.  **Home** を選択し、次に **Add relationship** を選択します。

    ![](./media/image102.png)

2.  **deliversTo** を作成します。起点は **Shipment**、対象は Store にして、**Create** を選択します。

    ![](./media/image103.png)

    ![](./media/image104.png)

3.  **deliversTo** リレーションシップを選択し、起点プロパティを ToStoreId に、対象プロパティを LocationId に設定して、**Save** を選択し、次に **Cancel** を選択します。

    ![](./media/image105.png)

4.  残りのリレーションシップタイプも同じ方法で作成します。

<table>
<colgroup>
<col style="width: 32%" />
<col style="width: 32%" />
<col style="width: 35%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>関係タイプ名</strong></th>
<th><strong>起点エンティティタイプ（プロパティ）</strong></th>
<th><strong>対象エンティティタイプ<br />
（プロパティ）</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>operates</td>
<td>Store (LocationId)</td>
<td>Refrigeration Unit (StoreId)</td>
</tr>
<tr class="even">
<td>deliversTo</td>
<td>Shipment (ToStoreId)</td>
<td>Store (LocationId)</td>
</tr>
<tr class="odd">
<td>occursAt</td>
<td>Sale (StoreId)</td>
<td>Store (LocationId)</td>
</tr>
<tr class="even">
<td>stockedAt</td>
<td>Inventory (StoreId)</td>
<td>Store (LocationId)</td>
</tr>
<tr class="odd">
<td>originatesAt</td>
<td>Shipment (FromLocationId)</td>
<td>Distribution Center (LocationId)</td>
</tr>
<tr class="even">
<td>forProduct</td>
<td>Sale (ProductId)</td>
<td>Product (ProductId)</td>
</tr>
<tr class="odd">
<td>stockedAt</td>
<td>Product (ProductId)</td>
<td>Inventory (ProductId)</td>
</tr>
<tr class="even">
<td>suppliedBy</td>
<td>Product (SupplierId)</td>
<td>Supplier (SupplierId)</td>
</tr>
<tr class="odd">
<td>contains</td>
<td>Shipment (ProductId)</td>
<td>Product (ProductId)</td>
</tr>
<tr class="even">
<td>hasTelemetryReading</td>
<td>Refrigeration Unit (UnitId)</td>
<td>Refrigeration Telemetry (UnitId)</td>
</tr>
</tbody>
</table>

5.  **チェックポイント：Home** を選択します。キャンバスに、エンティティタイプを接続するリレーションシップが表示されます。

    ![](./media/image106.png)

    **重要：** 正しいプロパティを選択します。起点プロパティと 対象プロパティに異なる値が含まれている場合、リレーションシップは作成されますが、一致するものは見つかりません。

# 演習 4：オントロジーを強化

メタデータとルールによって、AI エージェントがデータを正しく解釈するために必要なビジネスコンテキストが提供されます。この演習では、エンティティタイプ、プロパティ、リレーションシップタイプに説明を追加し、ビジネスルールを定義します。

## タスク 1：エンティティタイプのメタデータを追加

1.  Explorer で Store を選択し、次に View Entity Type details を選択します。

    ![](./media/image107.png)

2.  **Entity metadata** までスクロールします。Description に次のテキストを入力し、**Update** を選択します。

    +++Filtered locations binding where LocationType = STORE; priorityDefinition=Tier 1 stores require same-day response.+++

    ![](./media/image108.png)

3.  説明を確認し、［**Home**］を選択します。

    ![](./media/image109.png)

4.  次のエンティティ タイプにも同じ方法で説明を追加します（エンティティ タイプを選択し、［**View Entity Type details**］を選択し、［**Description**］を入力して、［**Update**］を選択します）。

| **エンティティタイプ** | **説明**                                                      |
|------------------------|---------------------------------------------------------------|
| Distribution Center    | +++Filtered locations binding where LocationType = DC.+++     |
| Frozen Product         | +++Filtered items binding where StorageClass = FROZEN.+++     |
| Perishable Product     | +++Filtered items binding where StorageClass = PERISHABLE.+++ |

    ![](./media/image110.png)

    ![](./media/image111.png)

    ![](./media/image112.png)

    ![](./media/image113.png)

    ![](./media/image114.png)

5.  ［**Inventory**］を開きます。［**Additional metadata**］で［+］を選択し、次のキーと値のペアを追加してから、［**Update**］を選択します。

    - **On-Shelf Availability %**: +++On-shelf availability percentage is calculated by dividing the total ShelfAvailableUnits by the total ShelfCapacityUnits. If total ShelfCapacityUnits is zero, the result is blank to avoid division by zero.+++

    - **Low On-Shelf Availability**: +++On-Shelf Availability % less than 95+++

    ![](./media/image115.png)

6.  ［**Sale**］を開きます。セマンティック モデルから追加された［**Description**］と［**Synonyms**］を確認します。変更は必要ありません。

    ![](./media/image116.png)

## タスク 2: プロパティ メタデータを追加

1.  ［**Explorer**］で、**Product** の横にある［...］を選択し、［**Bind data**］を選択します。

    ![](./media/image117.png)

2.  ［**Entity type properties**］を選択します。

    ![](./media/image118.png)

3.  **ProductId** 行で［**Metadata**］を選択します。

    ![](./media/image119.png)

4.  **Description** に「+++Enterprise product identifier; not a supplier SKU or UPC.+++」と入力し、**Update** を選択します。

    ![](./media/image120.png)

5.  **Save** を選択し、「**Entity type updated successfully**」と表示されたら、**Cancel** を選択します。

    ![](./media/image121.png)

    ![](./media/image122.png)

6.  **Refrigeration Telemetry** でも同じ操作を行います。**TemperatureC** 行で **Metadata** を選択し、「+++Temperature in Celsius+++」と入力して **Update** を選択し、その後 **Save** を選択します。

    ![](./media/image123.png)

    ![](./media/image124.png)

    ![](./media/image125.png)

7.  **Inventory** でも同じ操作を行います。**InventoryStatus** 行で **Metadata** を選択し、「+++0 is AT_RISK and 1 is HEALTHY.+++」と入力して **Update** を選択し、その後 **Save** を選択します。

    ![](./media/image126.png)

    ![](./media/image127.png)

## タスク 3: 関係メタデータを追加

1.  **Home**、**Store** の順に選択し、キャンバス上で 「operates」関係を選択します。

    ![](./media/image128.png)

    ![](./media/image129.png)

2.  **Metadata** セクションで **Edit** を選択します。

    ![](./media/image130.png)

3.  **Description** に「+++Identifies the refrigeration equipment operating in a store.+++」と入力し、**Update** を選択します。

    ![](./media/image131.png)

4.  **Save** を選択し、「**Successfully updated the relationship type**」と表示されたら、**Cancel** を選択します。

    ![](./media/image132.png)

    ![](./media/image133.png)

5.  他の relationship types にも同じ方法で説明を追加します：

<table>
<colgroup>
<col style="width: 41%" />
<col style="width: 58%" />
</colgroup>
<thead>
<tr class="header">
<th><strong>関係</strong></th>
<th><strong>説明</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>deliversTo（Shipment &gt; Store）</td>
<td>出荷を受け取る店舗を識別します。</td>
</tr>
<tr class="even">
<td>occursAt（Sale &gt; Store）</td>
<td>販売が発生した場所を特定します。</td>
</tr>
<tr class="odd">
<td>stockedAt（Inventory &gt; Store）</td>
<td>単なる過去の販売ではなく、店舗の現行品揃えと<br />
現在の在庫状況を表します。</td>
</tr>
<tr class="even">
<td>originatesAt（Shipment &gt; Distribution Center）</td>
<td>出荷元の配送センターを特定します。</td>
</tr>
<tr class="odd">
<td>forProduct（Sale &gt; Product）</td>
<td>販売された商品を特定します。</td>
</tr>
<tr class="even">
<td>stockedAt（Product &gt; Inventory）</td>
<td>その商品は店舗の現行品揃えの一部であり、そこで<br />
現在の在庫状況を持っています。</td>
</tr>
<tr class="odd">
<td>suppliedBy（Product &gt; Supplier）</td>
<td>アイテムを担当するサプライヤーを特定します。</td>
</tr>
<tr class="even">
<td>contains（Shipment &gt; Product）</td>
<td>補充されるアイテムを特定します。</td>
</tr>
<tr class="odd">
<td>hasTelemetryReading（Refrigeration Unit &gt; Refrigeration Telemetry）</td>
<td>冷蔵ユニットのセンサーテレメトリ測定値を<br />
特定します。</td>
</tr>
</tbody>
</table>

## タスク 4：ビジネスルールを追加

**Rulesは、** ビジネスにおいて何が真でなければならないか、真であってはならないか、または真であるべきかを自然言語で記述します。エンティティタイプと一致する単語はオントロジーにリンクされます。

1.  ［**Home**］を選択し、エクスプローラーで［**Explorer**］を選択します。

    ![](./media/image134.png)

2.  **+ Create rule**を選択します。

    ![](./media/image135.png)

3.  **Rule name**として +++Cold-chain exception+++ と入力し、［**Create**］を選択します。

    ![](./media/image136.png)

4.  ［**Rule definition**］に以下のテキストを入力します。［**Linked ontology concepts**］で［**Add concept**］を選択し、**Frozen Product** と **Refrigeration Unit** を追加します。［**Save**］を選択します。

    +++A frozen product has a cold-chain exception when the temperature of the refrigeration unit storing it remains above the product's maximum storage temperature for more than 20 minutes.+++

    ![](./media/image137.png)

5.  ［**Rule saved**］と表示されたら、［**Cancel**］を選択します。

    ![](./media/image138.png)

6.  ［**New rule**］を選択し、+++Inventory at risk+++ と入力して、［**Create**］を選択します。

    ![](./media/image139.png)

    ![](./media/image140.png)

7.  定義「+++A store inventory position is at risk when projected on-hand inventory falls below safety stock before the next scheduled delivery+++」を入力し、**Store** と **Inventory** をリンクして、［**Save**］を選択し、その後［**Cancel**］を選択します。

    ![](./media/image141.png)

8.  「**New rule**」を選択し、+++Late replenishment+++と入力して、「**Create**」を選択します。

    ![](./media/image142.png)

9.  定義+++A replenishment shipment is late when its estimated arrival is more than four hours after its scheduled arrival.+++を入力し、**Shipment**にリンクして、「**Save**」を選択し、その後「**Cancel**」を選択します。

    ![](./media/image143.png)

10. **Business rules**の一覧に3つのルールが表示されていることを確認します。

    ![](./media/image144.png)

# 演習5：オントロジーを探索

## タスク1：キャンバスビューとエンティティインスタンスを探索

1.  「**Home**」を選択し、「**Product**」を選択します。キャンバスの右上で「**Full ontology**」を選択すると、すべてのエンティティタイプと関係が表示されます。

    ![](./media/image145.png)

2.  「**Lineage**」を選択すると、継承構造が表示されます。**Product**には、**Frozen Product**と**Perishable Product**という2つの派生タイプがあります。

    ![](./media/image146.png)

3.  「**Relationship**」を選択すると、選択したエンティティタイプの関係のみが表示されます。

    ![](./media/image147.png)

4.  **Product**を選択した状態で、「**View Entity Type details**」を選択します。

    ![](./media/image148.png)

5.  「**Instances**」タブを選択します。一覧には、**dimproducts**テーブルから取り込まれた製品レコードが表示されます。

    ![](./media/image149.png)

## タスク 2: エンティティ タイプ キーを定義

**エンティティ タイプ キー**は、エンティティ タイプの各レコードを一意に識別します。グラフ内のすべてのエンティティ タイプにはキーが必要です。

1.  **Location**を選択し、**View Entity Type details** を選択します。

    ![](./media/image150.png)

2.  **Entity type key** の横にある **Define entity type key** を選択します。

    ![](./media/image151.png)

3.  **LocationId** を選択し、**Save** を選択します。

    ![](./media/image152.png)

4.  **Entity type key** に **LocationId** と表示されていることを確認します。

    ![](./media/image153.png)

5.  他の各エンティティ タイプについても繰り返します。たとえば、**Store** の場合は **LocationId** を選択します。

    ![](./media/image154.png)

| **エンティティタイプ**                      | **キー**           |
|---------------------------------------------|--------------------|
| Location, Store, Distribution Center        | LocationId         |
| Product, Frozen Product, Perishable Product | ProductId          |
| Inventory                                   | 在庫ポジションID列 |
| Supplier                                    | SupplierId         |
| Shipment                                    | 出荷ID列           |
| Refrigeration Unit                          | UnitId             |

- **注: Sale と Refrigeration Telemetry** はスキップしてください。このラボのグラフには含まれていません。

## タスク 3: グラフを具体化

\[!I重要\] オントロジー全体の具体化が完了するまでに 2 時間以上かかる場合があります。これは一時的な問題です。処理時間が長くなるのを避けるには、必要なコンポーネントのみを具体化してください。

1.  ホームを選択し、リボンで「グラフの管理」を選択します。

    ![](./media/image155.png)

2.  「**Configure Graph**」ページで、「**Use the entire Ontology**」が「**Yes**」に設定されています。エンティティを確認します。

    ![](./media/image156.png)

3.  **Sale** と **Refrigeration_Telemetry** を除くすべてのエンティティ タイプが選択されていること（プレビューでは灰色で表示）を確認し、「**Continue**」を選択します。

    ![](./media/image157.png)

    ![](./media/image158.png)

4.  「**Projection summary**」ページで、「**Materialize**」を選択します。

    ![](./media/image159.png)

5.  「**Creating graph model**」という通知が表示されます。グラフ モデルが作成されるまで待ちます。数分かかる場合があります。

    ![](./media/image160.png)

    ![](./media/image161.png)

    重要：オントロジー全体のマテリアライズには、**1時間以上**かかる場合があります。ラボを時間内に完了するには、次の手順で説明するように、3つのエンティティ タイプのみからグラフを構築してください。より小さいグラフは数分で作成され、このラボでの探索には十分です。

1.  「**Use the entire Ontology**」を「**No**」に設定します。「**Entities**」リストで、次の3つのエンティティ タイプのみを選択し、その他すべての選択を解除します：Store、Product、Shipment。プレビューでこの3つだけが青色で強調表示されていることを確認し、「**Continue**」を選択します。

    ![](./media/image162.png)

    注：スクリーンショットには選択操作が表示されています。次のタスクでは **Shipment、Store、Product** 間のリレーションシップを使用するため、**Shipment** が選択されていることを確認してください。リレーションシップは、両方のエンティティ タイプが選択されている場合にのみ含まれます。

    **ヒント：** 時間に余裕がある場合は **、「Use the entire Ontology」** を「**Yes**」のままにして、**Sale** と **Refrigeration_Telemetry**（灰色で表示）を除くすべてのエンティティ タイプをマテリアライズできます。1時間以上かかることが予想されます。

## タスク 4：グラフを探索

1.  リボンで「**Explore graph**」を選択します。このボタンは、グラフがマテリアライズされた後に使用できます。

    ![](./media/image163.png)

2.  グラフのクエリセットが開きます。右側で、パズルのピースのアイコンを選択して「**Components**」ペインを展開します。

    ![](./media/image164.png)

    ![](./media/image165.png)

「**Components** 」ペインには、グラフで使用できるノードとエッジが一覧表示されます。

    ![](./media/image166.png)

3.  「**Nodes**」で「Store」、「Product」、「Shipment」を選択します。「**Edges**」で「Shipment_Store」と「Shipment_Product」を選択します。ノードとエッジがキャンバスに追加されます。

    ![](./media/image167.png)

4.  リボンで「**Path query**」を選択し、プロンプトが表示されたら「**Switch**」を確認します。Seattle ストアとサプライヤー Cascade Fresh Products の間で2ホップ以内のパスを見つけるため、次の詳細を入力してから「**Run**」を選択します。　

    - **Start node**: **Store**

    - **End node**: **Supplier**

    - **Filter start node**: **City** = +++Seattle+++

    - **Filter end node**: **SupplierName** = +++Cascade Fresh Products+++

    - **Max hops**: **2**

    ![](./media/image168.png)

5.  クエリ キャンバスと［**Results**］ペインで結果を確認します。

    ![](./media/image169.png)

# 演習 6：オントロジ エージェントを使用して質問

**オントロジ エージェント（プレビュー）** は、自然言語でオントロジーの構築と使用を支援する AI 搭載の Copilot です。オントロジー（メタデータやルールを含む）について推論し、バインドされたデータ ソースにクエリを実行して質問に回答します。

## タスク 1：自然言語で質問する

1.  ［**Home**］を選択し、リボンで［**Ontology agent**］を選択します。

    ![](./media/image170.png)

2.  エージェントが右側のペインで［**Plan**］モードで開きます。

    ![](./media/image171.png)

3.  +++Which frozen products are stocked at Tier 1 stores in the West?+++ と入力し、［**送信**］を選択します。

    ![](./media/image172.png)

4.  エージェントがしばらく推論した後、オントロジーから回答します。［**Reasoning**］を展開すると、どのように回答に到達したかを確認できます。

    ![](./media/image173.png)

    ![](./media/image174.png)

5.  +++Which of those inventory positions are below safety stock?+++ と入力し、［Send］を選択します。

    ![](./media/image175.png)

6.  手持ち数量、安全在庫、欠品数とともに在庫ポジションが一覧表示される回答を確認します。

    ![](./media/image176.png)

7.  （任意）以下の質問でオントロジーをさらに詳しく調べるか、自分で質問できます：

    - +++Which affected stores had a qualifying refrigeration-temperature exception?+++

    - +++What inbound shipments are expected for the affected products and stores?+++

    - +++What is the on-shelf availability of frozen products for each store?+++

    - +++Which of these stores have low on-shelf availability?+++

    - +++Which of these stores have declining gross margin?+++

## タスク 2：シナリオの質問に回答する

1.  Lakeshore Retail シナリオの主な質問を入力し、「Send」を選択します：

    +++Which high-priority stores in the West have frozen products below safety stock, a recent refrigeration-temperature exception, and on-shelf availability below target? For each store, show the next inbound shipment and its expected arrival.+++

    ![](./media/image177.png)

2.  回答を確認します。エージェントはオントロジーを通じて、在庫、冷蔵テレメトリ、店舗、出荷のデータを組み合わせ、ビジネスルールとメタデータ（たとえば、店頭在庫率の目標）を適用し、条件を満たす店舗と次回の入荷予定の出荷を一覧表示します。

    ![](./media/image178.png)

    ![](./media/image179.png)

    **注:** *recent* や *target* などの用語をエージェントがどのように解釈するかによって、実行”ごとに回答が異なる場合があります。エージェントは回答内で前提を示します。重要な回答は、ソースデータと照合してください。

# 演習 7: リソースをクリーンアップ

1.  左側のナビゲーション バーで、ワークスペース **Fabric IQ Ontology\<number\>**,を選択し、［**Workspace settings**］を選択します。

    ![](./media/image180.png)

2.  ［General］タブで［Delete workspace］までスクロールし、［Remove this workspace］を選択します。削除を確認します。

    ![](./media/image181.png)

3.  「Workspace deleted」という通知が表示されることを確認します。

    ![](./media/image182.png)

# 概要

このラボでは、Microsoft Fabric IQ オントロジ (プレビュー) を使用して、Lakeshore Retail の業務をつなぐ、ビジネスに適したモデルを構築しました。静的データを含むレイクハウス、冷却設備のテレメトリを含むイベントハウス、販売データを含む Power BIセマンティック モデルを準備しました。エンティティ型と継承（Location \> Store と Distribution Center、Product \> Frozen and Perishable Product）を持つ RetailSalesオントロジ を作成し、それらを 3 つすべてのデータソースにバインドしました。また、オントロジ エージェント を使用して、セマンティック モデルから Sale エンティティ型を追加しました。リレーションシップ型でエンティティ型を接続し、エンティティ、プロパティ、リレーションシップのメタデータとビジネス ルールでモデルを拡充しました。さらに、キャンバス ビュー、インスタンス、マテリアライズドグラフ、パスクエリを通じてモデルを探索し、最後にオントロジエージェント を使用して、単一の join も記述せずに、ドメインをまたぐシナリオの質問に自然言語で回答しました。これは、オントロジーが運用データと分析データの橋渡しをし、人々と AI エージェントにビジネスへの共通理解をもたらす方法を示しています。
