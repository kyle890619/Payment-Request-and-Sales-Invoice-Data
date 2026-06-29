**窗口：財會部毓晴**

**環境：容器設置於172.17.11.240 jupyter_chi2 容器中**

**頻率：每月一次 待窗口發信**

**資料夾**：/accounting

**支付請求單**

- 資料來源: SQ-> 財會部查詢-> 全台關係人-> 支付請求單資料 -> 日期為上個月一日至最後一日
- 下載數據為EXCEL候傳入jupyterlab
- 執行 AUTOFIN_MARK_X_202602.ipynb(http://172.17.11.240:8852/lab/tree/accounting/requestpayment/AUTOFIN_MARK_X_202602.ipynb)
- 執行後把程式產出的ALL_filter.xlsx  和 ALL_result.xlsx 寄給財會部毓晴


**銷項發票:**
- 資料來源: SQ-> 財會部查詢-> 全台關係人-> 銷項發票資料 -> 日期為上個月一日至最後一日
- 下載數據為EXCEL候傳入jupyterlab
- 執行 sell_invoice.ipynb(http://172.17.11.240:8852/lab/tree/accounting/sellinginvoice/sell_invoice.ipynb)
- 執行後把程式產出的df_type1_type2_final.xlsx 和 df_type1_type2_final_false.xlsx 寄給財會部毓晴
