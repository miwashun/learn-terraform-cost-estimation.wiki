# 仕様書

親アイテム: BtoBPython自動取得化 (https://www.notion.so/BtoBPython-133a2eba329680a2b451e28a2892ded2?pvs=21)
サブアイテム: 請求書管理コードをどうにか調べる (https://www.notion.so/13ca2eba3296801b8cc0ca37331c24c0?pvs=21)
ステータス : 進行中
担当者: 三輪瞬
期間: 2024/11/07 → 2024/11/19

2024/11/13 件名検索、請求書管理コードの表示に関する記載を追加

2024/11/20 5. に「[**※請求書が表示されない場合**](https://www.notion.so/144a2eba3296801a8d74ebab9dfdb727?pvs=21) 」を追加、11. の「※すべての請求書が存在しない場合」を削除

2024/12/12 追加要件修正

## サイト名

BtoB

## 新規追加（新規or変更）

※コードが既にある状態or条件だけの変更

新規

## 担当者

（例）Kevin

## 全体パターン図

```mermaid
graph TD
  BtoB --> 請求書
  BtoB -.-> 受発注
  請求書 --> 受取TOP
	請求書 -.-> 発行TOP
  受発注 -.-> a[["受発注処理(仮)"]]
  受取TOP --> すべての請求書 & 未処理
  発行TOP -.-> b[["発行TOP処理(仮)"]]
  すべての請求書 --> 処理対象 & 処理対象外
  未処理 --> 処理対象 & 処理対象外
```

- ~~全体フロー図~~
    
    ```mermaid
    flowchart TD
    %% CSVファイルの構造
    subgraph CSV["csvファイル"]
    	CSVContent["№,サイト,ID,パスワード,
    	アカウント名,取引先名"]
    end
    
    %% 読み込み矢印
    CSV -->|"読み込み"| BtoBSystem
    
    %% BToBシステム全体
    subgraph BtoBSystem["BtoBサイト"]
    	Login["ログイン"]-->Invoice
    	
    	subgraph Invoice["請求書"]
    		subgraph ReceiveTop["受取TOP"]
    			subgraph AllInvoices["すべての請求書"]
    				Process1[["条件入力処理"]]-->
    				Process2[["照合処理"]]-->
    				Process3[["ダウンロード処理"]]
    			end
    		
    			subgraph Unprocessed["未処理"]
    				SomeProcessing1[["何らかの処理"]]
    			end
    			AllInvoices-->Processed
    			Processed[["「処理済み」処理"]]
    		end
    	
    		subgraph IssueTop["発行TOP"]
    			SomeProcessing2[["何らかの処理"]]
    		end
    	end
    
    	subgraph Order["受発注"]
    		SomeProcessing3[["何らかの処理"]]
    	end
    	Invoice-->Logout
    	Logout[["ログアウト"]]
    end
    
    ```
    
- ~~条件入力処理~~
    
    ```mermaid
    flowchart TD
    
    %% 条件入力処理の詳細
    subgraph InputConditions["条件入力処理"]
    	Cond1["受取日：
    	「1ヶ月前」～「本日」"]-->
    	Cond2["支払先：全て一覧から選択"]
    	Cond2-->PayeeList
    	PayeeList[["支払先一覧"]]
    	PayeeList-->
    	Cond3["「検索する」クリック"]
    end
    
    ```
    
- ~~支払先一覧手順~~
    
    ```mermaid
    graph TD
      	subgraph PayeeList["支払先一覧"]
    			Step1["支払先：
    			csvファイルから取得"]-->
    			Step2["「検索する」クリック"]-->
    			Step3["「選択▼」クリック"]-->
    			Step4["「表示中の一覧すべて選択」クリック"]-->
    			Step5["「選択する」クリック"]
    		end
    ```
    
- ~~重複照合＋ダウンロード処理~~
    
    ```mermaid
    graph TD
    %% 照合処理の詳細
    
    subgraph DuplicateMatchingHandling["重複照合処理"]
    	DuplicateMatchingHandlingStep1["1.「請求書管理コードを表示する」チェックボックスにチェック"]-->
    	DuplicateMatchingHandlingStep2["2.請求書管理コード：csvファイルからと同じ請求書管理コードがあるレコードは選択しない"]
    end
    %% ダウンロード処理への遷移
    DuplicateMatchingHandling-.->|"重複しない場合ダウンロード処理へ"| Download
    
    subgraph Download["ダウンロード処理"]
        DownloadStep1["1.請求金額（数字のリンク）クリック"]-->
        DownloadStep2["2.「この請求書には添付ファイルがあります。」と表示されているか確認"]
        DownloadStep2-.->|"添付ファイルが有る場合添付ファイル処理へ"|AttachmentProcess
        AttachmentProcess[["添付ファイル処理"]]
        AttachmentProcess-->DownloadStepStep3
        DownloadStepStep3["3.「PDF印刷する」クリック"]-->
        DownloadStepStep4["4.「おもて情報」、「明細情報」、「全て」にチェックがされていることを確認"]-->
        DownloadStepStep5["5.「PDF印刷する」クリック"]-.->|"「処理済み」ボタン表示の場合「処理済み」処理へ"|Process
        Process[["•「処理済み」処理"]]-->
        DownloadStepStep6["6.「戻る」クリック"]
    end
    ```
    
- ~~添付ファイル処理~~
    
    ```mermaid
    graph TD
      subgraph AttachmentProcess["添付ファイル処理"]
          Attach1["1.「確認する」クリック"]-->
          Attach2["2.「おもて情報」、「メーターカウント」、「明細情報」、「全て」にチェックがされていることを確認"]-->
          Attach3["3.「PDF印刷する」クリック"]
      end
    ```
    
- ~~「処理済み」処理~~
    
    ```mermaid
    graph TD
    subgraph DownloadedProcessing["「処理済み」処理"]
    	ProcessedDisplay{"処理済が表示されている？"}
    	ProcessedDisplay--はい-->NotProcessed
    	ProcessedDisplay--いいえ-->何もしない
    	NotProcessed{"処理対象？"}--はい-->Step1["1.「処理済に移動する」クリック"]
    	NotProcessed--いいえ-->何もしない
    end
    ```
    

＜用語＞

- **BtoB：**[https://www.infomart.co.jp/scripts/logon.asp](https://www.infomart.co.jp/scripts/logon.asp)
    
    「BtoBプラットフォーム」という企業間取引を支援するサイトであり、お客様のIDとパスワード（データベース内にある情報）を使用してログインを行う画面です。
    
- **請求書：**[https://wi.infomart.co.jp](https://wi.infomart.co.jp/buyer/mypage/detail.page)
    
    「**BtoB**」ログイン後、ログインを行ったお客様が請求書全般を扱う画面です。
    
- **受発注：**[https://www2.infomart.co.jp](https://www2.infomart.co.jp/mypage/mypage_fb.page?2)
    
    「**BtoB**」ログイン後、ログインを行ったお客様の注文した商品に関して「受注・発注」を扱う画面です。
    
- **受取TOP：**[https://wi.infomart.co.jp/buyer/mypage/detail.page](https://wi.infomart.co.jp/buyer/mypage/detail.page)?
    
    「**請求書**」の画面において、ログインを行ったお客様が取引先より受け取った請求書を処理する画面です。
    
- **発行TOP：**[https://wi.infomart.co.jp/seller/mypage/detail.page](https://wi.infomart.co.jp/seller/mypage/detail.page)?
    
    「**請求書**」の画面において、ログインを行ったお客様自身が作成する請求書を処理する画面です。
    
- **すべての請求書：**[https://wi.infomart.co.jp/buyer/invoicelist/every/list.page?](https://wi.infomart.co.jp/buyer/invoicelist/every/list.page?19542)
    
    「**受取TOP**」の画面の中で、「請求書管理」という項目の中から「すべての請求書」を選択すると表示される画面です。ログインを行ったお客様が取引先より受け取った請求書**すべて**に関して処理を行うことができます（ダウンロード含め）。
    
- **未処理：**[https://wi.infomart.co.jp/buyer/invoicelist/untreated/list.page](https://wi.infomart.co.jp/buyer/invoicelist/untreated/list.page)?
    
    「**受取TOP**」の画面の中で、「請求書管理」という項目の中から「未処理」を選択すると表示される画面です。ログインを行ったお客様が取引先より受け取った請求書の中で、**未処理**のもののみ処理を行うことができます。
    
- **処理対象**：「**すべての請求書**」「**未処理**」から「明細確認」（[https://wi.infomart.co.jp/common/invoice/issue/itemizedetail.page](https://wi.infomart.co.jp/common/invoice/issue/itemizedetail.page)?）の画面で請求書のPDFをダウンロード後に「**処理済みへ移動**」ボタンを押す必要が**ある**場合を示します。
- **処理対象外**：「**すべての請求書**」「**未処理**」から「明細確認」（[https://wi.infomart.co.jp/common/invoice/issue/itemizedetail.page](https://wi.infomart.co.jp/common/invoice/issue/itemizedetail.page)?）の画面で請求書のPDFをダウンロード後に「**処理済みへ移動**」ボタンを押す必要が**ない**場合を示します。

## 処理手順（ボタン、画面等）

ログインサイト：https://www.infomart.co.jp/scripts/logon.asp

データベース：代理取得リスト

[](https://www.appsheet.com/start/7c48199a-b879-4e8d-8bca-c5bf8673c394?platform=desktop#vss=H4sIAAAAAAAAA62SvU7DMBRG3-XOGUGIjKVVQQiEWpQlrpBJritTN45im1JFWaiE2GCCB2DjDRASLxMqXoPr_giGbslmf7aO7vl0S7iVOBtankwgjMu_2ynOIYSSweU8RwYhgyOd2UIrBgGDcz5dh9-fbz_PD8unl-XXa714r-8_6sUjgwqqoCXYVRctl2rFHAVbpkUDYdlgvrBF1wBkipmVQmLhwR5DwA2Enj2Cgp0AagqmzvJrhSsvAlQUNS6rLcF_yEaeG84OXRjo2XrC8SA5uJAYjcXeTe_40CRpH6N9AvcL7fIOfYlpBYa6sNtzFwV3ykZcOb8R8ajy5QmdOINpRP4teZuTrHeX8yw90ynNLLgyWP0CkgSv7T0DAAA=&row=gRc7PieVgf4jEH9scdGeV5&view=%E4%BB%A3%E7%90%86%E5%8F%96%E5%BE%97%E3%83%AA%E3%82%B9%E3%83%88_Detail&appName=%E4%BB%A3%E7%90%86%E5%8F%96%E5%BE%97%E3%83%AA%E3%82%B9%E3%83%88%E7%B5%B1%E5%90%88-6518135)

1. 代理取得リストの「ID」「パスワード」を入力し「ログイン」ボタンをクリック

![スクリーンショット 2024-11-11 173220.png](f47b8fd6-f717-45c3-a42d-10b844b0df8c.png)

※請求書ページが直接表示がされない場合

- MY SERVICEが表示される場合
    
    MY SERVICE > 請求書をクリック
    
    ![image.png](image.png)
    
1. ホーム画面から請求書ページへ移動

2.1 受取TOPから取得する場合

代理取得リストの「BtoB使用欄」を参照し、ステータスに従って処理

2.1.1 BtoB使用欄が未設定、「処理済みへ移動」の場合

「すべての請求書」をクリック

![image.png](image%201.png)

2.1.2 BtoB使用欄が「未処理」「未処理から処理済みへ移動」の場合

「未処理」をクリック

![image.png](image%202.png)

~~2.2 発行TOPから取得する場合~~ ※今回は対応不要

- ~~取得手順~~
    1. ログイン後、発行TOPをクリック
    
    ![image.png](image%203.png)
    
    1. 受信済一覧をクリック
    
    ![image.png](image%204.png)
    
    1. 受取日、または締日と送付元、件名を参照し、対象の帳票か確認する
    
    ![image.png](image%205.png)
    
    1. 対象を確認し、金額をクリック
    
    ![image.png](image%206.png)
    
    1. PDF印刷するにカーソルを合わせると以下出現するのでPDF印刷するをクリック
    （チェックボックス指定、稀にあり）
    
    ![image.png](image%207.png)
    
    1. ダウウンロードされたものが正しいか確認
    
    ![image.png](image%208.png)
    
    1. 戻るで前ページに戻り、対象が複数ない確認
    
    ![image.png](image%209.png)
    

1. 受取日を設定：「1ヶ月前」～「本日」

![image.png](image%2010.png)

1. 支払先>「一覧から選択」

![image.png](image%2011.png)

1. 支払先に、代理取得リストの「取引先名※TOKIUMインボイスに登録したマスタと同じ名称をご記載ください」を入力し「検索する」をクリック（数秒読み込み画面が表示される）

![image.png](image%2012.png)

**※請求書が表示されない場合**

「キャンセル」ボタンをクリック

![image.png](image%2013.png)

「ログアウト」ボタンをクリック

![image.png](image%2014.png)

「OK」ボタンをクリック

![image.png](image%2015.png)

1. 選択>表示中の一覧を全て表示

![image.png](image%2016.png)

1. 「選択する」をクリック

![image.png](image%2017.png)

1. 「検索する」ボタンをクリック

![image.png](image%2018.png)

1. 並び順を「受取日（降順）」に設定

![image.png](image%2019.png)

<aside>
💡

Power Automateでの実行時は上から支払先を照合し、日付範囲外になった時点で取得を終了する設定だったので必須だった。

</aside>

1. 「請求書管理コードを表示する」をクリック

![image.png](image%2020.png)

1. ✍️今回DLすべき対象を確認

<aside>
💡

先月DLしたか否かは**ID（ログイン時に使用したID）_請求書管理コード（下図の赤枠のコード）**で**BtoB_重複チェック**シートに記載の内容と照合させる。
一致するものが存在した場合、既に自動取得済みなので取得不要。

BtoB_重複チェック：https://docs.google.com/spreadsheets/d/1c3evvvNQhALug-Lt4hXa8sgLd4kLl8yA/edit?usp=sharing&ouid=106916609640929986135&rtpof=true&sd=true

![image.png](image%2021.png)

</aside>

1. ✍️「請求金額」をクリック

![image.png](image%2022.png)

1. ✍️「明細情報」>「PDFを印刷する」をクリック

![image.png](image%2023.png)

![image.png](image%2024.png)

- 添付ファイルがある場合
- 取得手順
    1. PDF印刷するをクリック
    
    ![image.png](image%2025.png)
    
    添付ファイルがある場合、下記のようにお知らせが来ている（場合がある）
    
    2.　確認するをクリック
    
    ![image.png](image%2026.png)
    
    1. OKをクリックし、対象の添付ファイルがダウンロードされる
    
    ![image.png](image%2027.png)
    
    下記ダウンロードされたファイル
    
    ![image.png](image%2028.png)
    
    1. ダウンロードされたファイル同士を結合する

- ~~「テナント別税抜計」から取得指示がある場合~~※今回対応不要
- 取得手順
    1. テナント別税抜計
    
    ![image.png](image%2029.png)
    
    1. 物件名を参照し、対象か確かめる
    
    ![image.png](image%2030.png)
    
    1. 対象がないので、一覧へ戻る
    
    ![image.png](image%2031.png)
    
    ![image.png](image%2032.png)
    
    1. 日付と支払先、参照して対象の請求書を確認する
    2. 対象の金額のリンクをクリック
    
    ![image.png](image%2033.png)
    
    1. テナント別税抜計をクリック
    
    ![image.png](image%2034.png)
    
    1. 物件名を参照し、対象か確かめる
    
    ![image.png](image%2035.png)
    
    1. PDF印刷するにカーソルを合わせる
    2. PDF印刷するをクリック
    
    ![image.png](image%2036.png)
    
    ![image.png](image%2037.png)
    

1. ✍️PDFがダウンロードされる

![image.png](image%2038.png)

1. ステータスの変更（ステータス変更が必要な場合のみ）

代理取得リストの「BtoB使用欄」を参照

- 処理済みへ移動
- 未処理から処理済みへ移動　の場合、
    
    →「処理済みに移動する」をクリック
    

![image.png](image%2039.png)

<aside>
💡

「処理済みへ移動」クリック後は修正不可。
テスト段階ではクリックしない。

</aside>

1. 「戻る」をクリック

![image.png](image%2040.png)

以後11~16(✍️)までを、取得期間内で取得対象がある限りループ

1. ログアウト

ログアウト> 「OK」をクリック

![image.png](image%2041.png)

## 指定条件（取得対象、請求書管理）

（例）受取日を設定：「1ヶ月前」～「本日」

## テスト項目（仮）

## 確認者

（例）三輪