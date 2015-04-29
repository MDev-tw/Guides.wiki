## 開發環境

按照 [[Mac 開發環境 裝機指南]] 的指引設置基本開發環境。

## 撰寫風格

按照 [[Ruby 撰寫風格|撰寫風格#ruby]] 的規範來寫 code。

## 版本控管

使用 Git 做版本控管，並遵循 [[Git Protocol|Protocol#git]] 的工作流。

## 基本建設

- 使用 dotenv 管理開發階段使用的環境變數。
- 將 development setup 所需的步驟都寫進 `README.md`，或以 shell script 撰寫自動化的 setup script，並放置在 `bin/setup`。
  - 以其他人 clone 回專案，做完 development setup 程序就可以跑 test 並 pass 為目標。

## 測試

- 使用 RSpec 撰寫自動化測試。
- 使用 factory_girl 生成測試時需要的 model 資料。
- 使用 simplecov 監測測試覆蓋率。
- 使用 capybara-webkit 搭配 database_cleaner 來做需要 JavaScript 的 feature test。
- 使用 webmock 在測試中模擬真實環境需要的第三方 web API 溝通。

## 監控

> 監控是營運之母

至少使用 New Relic 來監控 app 的效能、錯誤狀況。

## 程式碼品質監測

- 使用 Code Climate 自動分析程式碼品質。