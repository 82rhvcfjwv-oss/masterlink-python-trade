# Masterlink Python 交易 API — 範例與說明

本檔為把官方文件（https://mlapi.masterlink.com.tw/web_api/service/document/python-trade）中與 Python 程式撰寫相關的內容整理成單一 GitHub README（繁體中文、已整理、保留原始範例與程式片段）。

> 注意：原始文件為外部網站內容。若要完整開發與驗證，請依官方下載的 API 元件與認證流程操作。

---

## 目錄
- 簡介與驗證流程
- 系統需求
- 環境準備（安裝套件）
- 執行 sample 範例
- 事件回報（OnReport / OnReqResult / OnSystemEvent / OnError）
- 主要 API 範例（登入、下單、改量、改價、查詢等）
- Order 物件欄位說明
- 委託狀態對照表
- 參考連結與資源

---

## 簡介與驗證流程
1. 先至官方下載 API 元件（參考頁面或主站的 Download 區）：
   - 官方文件首頁 / 下載：https://mlapi.masterlink.com.tw/web_api/service/home#download
2. 開發流程大致：
   - STEP1：下載 API 元件並於驗證環境登入測試。
   - STEP2：使用 ROD、IOC、FOK 等下單 API 在程式中下單。
   - STEP3：於數位API網站的「線上驗證」頁面回填委託書號並驗證。
   - STEP4：驗證成功並通過人工審核後可開通正式使用權限。

官方驗證頁：
- 線上驗證（示範）：https://mlec.masterlink.com.tw/amserver/UI/Login?goto=https://mlapi.masterlink.com.tw/web_api/service/api-test-online

---

## 系統需求
- Python 3.6 以上
- 交易用的 Python 套件（MasterTradePy）

---

## 環境準備（安裝套件）
官方提供 wheel 檔：
- 32 位元 Windows：
```bash
pip install MasterTradePy-X.X.X-py3-none-win32.whl
```
- 64 位元 Windows：
```bash
pip install MasterTradePy-X.X.X-py3-none-win_amd64.whl
```
註：X.X.X 版本號請依下載檔名為準。

建議先執行 sample 範例確認環境與帳號可下單，再以該環境為基礎開發。

---

## 執行 Sample
範例啟動指令：

```cmd
python sample.py {使用者名稱} {密碼} {是否連驗證(True/False)} {是否單一帳號通過強制登入(True/False)} {是否連接競賽主機(True/False)}
```

範例：
```cmd
python sample.py N123456789 1234 True True False
```

- 第一次執行須先驗證（線上驗證流程），驗證成功並通過後方可正式使用。正式下單示例：
```cmd
python sample.py N123456789 1234 False True False
```

執行 sample 後可在程式互動選單中選擇：下單 / 改量 / 改價 / 查詢回報 / 查庫存 / 查券源等操作（官方文件內含畫面截圖示例）。

---

## 事件回報（Event Handlers）
範例程式片段如下，供參考並可整合到你的 handler 類別裡：

### OnReport
```python
def OnReport(self, data) -> None:
    if type(data) is ReportOrder:
        # 回報資料
        print(data.order.tableName)
    if data.order.tableName == "ORD:TwsOrd":
        print(f'回報資料: 委託書號={data.order.ordNo}, 股票代號={data.order.symbol}, 委託股數={data.orgOrder.qty}, 成交股數={data.order.cumQty}, 訊息={data.lastMessage}, 狀態={data.order.status}')
    elif data.order.tableName == "RPT:TwsDeal":
        print(f'回報資料: 委託書號={data.order.ordNo}, 股票代號={data.order.symbol}, 成交價格={data.order.dealPri}, 成交股數={data.order.cumQty}, 剩餘股數={data.order.leavesQty} 訊息={data.lastMessage}, 狀態={data.order.status}')
    elif data.order.tableName == "RPT:TwsNew":
        print(f'回報資料: 委託書號={data.order.ordNo}, 股票代號={data.order.symbol}, 委託價格={data.orgOrder.price}, 委託股數={data.orgOrder.qty}, 訊息={data.lastMessage}, 狀態={data.order.status}')
    else:
        print(f'回報資料: 委託書號={data.order.ordNo}, 股票代號={data.order.symbol}, 委託價格={data.orgOrder.price}, 委託股數={data.orgOrder.qty}, 成交股數={data.order.cumQty}, 訊息={data.lastMessage}, 狀態={data.order.status}')
```

#### 輸出示例（可能的回報）
- 新單回報 (RPT:TwsNew)
- 成交回報 (RPT:TwsDeal)
- 改量/改價 (RPT:TwsChg)

---

### OnReqResult
```python
def OnReqResult(self, workID: str, data) -> None:
    if type(data) is Basic:
        # 證券基本資料
        print(f'workid={workID}, 證券基本資料: 股票代號={data.symbol}, 參考價={data.refPrice}, 漲停價={data.riseStopPrice}, 跌停價={data.fallStopPrice}')
    if type(data) is Inventory:
        # 庫存資料
        print(f'workid={workID}, 庫存資料={data}')
```

- Basic 物件包含：symbol, name, refPrice, riseStopPrice, fallStopPrice
- Inventory 物件包含：symbol, qty, qtyCredit, qtyDebit, qtyZero

---

### OnSystemEvent
```python
def OnSystemEvent(self, data: SystemEvent) -> None:
    print(f'OnSystemEvent{data}')
```

### OnError
```python
def OnError(self, data):
    print(data)
```

---

## 主要 API 範例
以下為常用 API 的 Python 介面示例與參數說明。

### 1) 登入（Login）
```python
rc = api.Login(username, password, is_sim, is_force, is_event)
```
參數：username, password, is_sim(bool), is_force(bool), is_event(bool)
回傳：rc (RCode Enum)

---

### 2) 下單（NewOrder）
```python
order = Order(
    tradingSession=TradingSession.NORMAL,
    side=Side.Buy,
    symbol=symbol,
    priceType=priceType,
    price=price,
    tradingUnit=TradingUnit.COMMON,
    qty=qty,
    orderType=OrderType.ROD,
    tradingType=tradingType,
    dayTradeFlag=dayTradeFlag,
    tradingAccount=account,
    userDef=''
)
rcode = api.NewOrder(order)
```
參數重點：tradingSession, side, symbol, priceType (LMT/MKT), price, tradingUnit, qty, orderType (ROD/IOC/FOK), tradingType, dayTradeFlag, tradingAccount

---

### 3) 改量（Change Order Qty）
```python
replaceOrder = OrderQtyChange(ordNo=ordNo, qty=qty, tradingAccount=account)
rcode = api.ChangeOrderQty(replaceOrder)
```

---

### 4) 改價（Change Order Price）
```python
replaceOrder = OrderPriceChange(ordNo=ordNo, price=price, tradingAccount=account)
rcode = api.ChangeOrderPrice(replaceOrder)
```

---

### 5) 查詢委託回報
```python
api.QryRepAll(account)
```

### 6) 查詢成交回報
```python
api.QryRepDeal(account)
```

### 7) 查詢期初庫存
```python
api.ReqInventoryOpen(account)
```

### 8) 查詢庫存
```python
api.ReqInventoryRayinTotal(account)
```

### 9) 查詢或有券源
```python
api.QrySecInvQty_Rayin(account, symbol)
```

### 查詢資券配額
```python
api.QryProdCrQty_Rayin(account, symbol)
```

---

## Order 物件欄位說明（精簡）
- sorRID (str)
- exchange (str)
- tradingSession (str)
- side (str)
- symbol (str)
- priceType (str)
- price (str)
- tradingUnit (int)
- qty (str)
- orderType (str)
- tradingType (str)
- userDef (str)
- tradingAccount (str)
- ordNo (str)
- trxTime (str)
- status (str)
- leavesQty, cumQty, dealPri, tableName

---

## 委託狀態對照（重點）
- TReqStep_Pending = '0' (委託要求處理中)
- TReqStep_BackConfirm = '3' (退回給使用者/主管確認)
- TReqStep_Queuing = '5' (排隊中)
- TReqStep_Sending = '6' (傳送中)
- TReqStep_Sent = '7' (已送出)
- TReqStep_PartFinish = '89' (部份完成)
- TReqStep_Finished = '90' (結束)
- TReqStep_RptFullFilled = '111' (全部成交)
- 其他狀態請參考原始文件表格。

---

## 參考連結與資源
- 原始文件（Python 交易 API）：https://mlapi.masterlink.com.tw/web_api/service/document/python-trade
- 官方下載頁（API 元件）：https://mlapi.masterlink.com.tw/web_api/service/home#download
- 線上驗證頁面（登入/回填委託書號）：https://mlec.masterlink.com.tw/amserver/UI/Login?goto=https://mlapi.masterlink.com.tw/web_api/service/api-test-online

---

## 建議開發流程（步驟化）
1. 下載官方 wheel 並建立虛擬環境（venv）
2. 先執行 sample.py 並在驗證環境完成一次驗證流程
3. 依需求實作事件 handler（OnReport / OnReqResult / OnSystemEvent / OnError）以取得即時回報
4. 先在模擬/驗證環境跑足測試（含 ROD/IOC/FOK 與改價/改量/查詢）
5. 申請並通過正式上線審核後切正式環境金鑰/帳號

---

## 檔案說明
- 此 README 已整理官方 Python 範例與 API 列表，建議把它放到 GitHub 專案 root（README.md），並在 repo 中加入 sample.py 與一個 `examples/` 目錄存放常用腳本。

---

*自動整理自：mlapi.masterlink.com.tw - Python 交易 API 文件*