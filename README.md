# Using Deep Learning to Predict House Prices

## 專案簡介

本專案以房價預測為主題，建立一套從資料前處理、特徵工程、模型訓練到預測評估的 Deep Learning 迴歸模型流程。專案目標是透過神經網路學習房屋特徵與價格之間的關係，並應用於房地產價格預測、商業資料分析與機器學習模型實作練習。

This project focuses on house price prediction using deep learning. It demonstrates a complete machine learning workflow, including data preprocessing, feature engineering, model training, prediction, and evaluation for regression problems.

## 專案目標

* 建立房價預測模型，學習房屋條件與價格之間的關聯。
* 熟悉迴歸型機器學習問題的完整開發流程。
* 練習資料清理、缺失值處理、特徵轉換與模型評估。
* 使用 Deep Learning / Neural Network 方法解決預測問題。
* 將模型訓練流程整理為可展示於履歷與作品集的專案。

## 技術重點

* Data Preprocessing：資料清理、缺失值處理、欄位轉換。
* Feature Engineering：數值特徵標準化、類別特徵編碼。
* Deep Learning Regression：以神經網路建立房價預測模型。
* Model Evaluation：使用 MAE、MSE、RMSE、R² 等指標評估模型表現。
* Python Workflow：使用 Python 完成資料分析與模型訓練流程。

## 預計使用技術

* Python
* Pandas
* NumPy
* Scikit-learn
* TensorFlow / Keras 或 PyTorch
* Matplotlib
* Jupyter Notebook

## 建議專案流程

1. 載入房價資料集。
2. 檢查欄位型態、缺失值與異常值。
3. 進行資料清理與特徵工程。
4. 切分訓練集與測試集。
5. 建立 Deep Learning 迴歸模型。
6. 訓練模型並觀察 loss 變化。
7. 使用測試資料進行預測。
8. 以 MAE、RMSE、R² 等指標評估模型表現。
9. 視覺化預測結果與實際房價差異。

## 專案價值

本專案可展示機器學習與深度學習在商業預測問題上的應用能力，適合用於資料分析師、機器學習工程師、AI 工程師與金融科技相關職位作品集。


##總結
預測房價:

Title
→ Title_BHK
→ Title_property_type
→ Title_place
BHK 代表房間數
Studio Apartment 視為特殊房型
Apartment、Flat、Builder Floor 等作為房屋類型
Title_place 保留地點資訊，後續用 frequency encoding
Description_word_count
location：one-hot encoding
Carpet Area：轉成 Carpet_Area_numeric，保留 Carpet_Area_missing
Super Area：轉成 Super_Area_numeric，保留 Super_Area_missing
Floor：拆成 Floor_number、Total_floors、Floor_type
Transaction：one-hot encoding
Furnishing：ordinal + one-hot
facing：one-hot encoding
overlooking：multi-hot encoding
Society：frequency encoding
Bathroom / Balcony：轉成數值
Car Parking：轉成停車數量與停車型態
Ownership：one-hot encoding
Dimensions / Plot Area：缺失過多，刪除

因為房價分布非常右偏，所以沒有直接預測原始房價，而是使用：
y = np.log1p(Amount_numeric)

資料切分方式：
train：70%
validation：15%
test：15%

特徵處理：
X 使用 StandardScaler 標準化
y 使用 log1p 轉換

模型使用 Dense Neural Network：
Dense 256
BatchNormalization
Dropout

Dense 128
BatchNormalization
Dropout

Dense 64
BatchNormalization
Dropout

Dense 1

使用Huber loss來降低極端值對模型訓練的干擾。

原始尺度的 RMSE 和 R2 很差，原因是少數極端高價房把誤差放大
Median Relative Error = 5.6%
Mean Relative Error   = 15.0%
90% Relative Error    = 35.2%
95% Relative Error    = 49.6%

比較兩種模型:
模型 A：Full data + Huber
模型 B：Without top 1% price + Huber

Without top 1% price + Huber

Log MAE  = 0.135
Log RMSE = 0.234
Log R2   = 0.914

Median Relative Error = 6.35%
Mean Relative Error   = 14.39%
P90 Relative Error    = 36.02%
P95 Relative Error    = 50.30%

MAE  = 1,436,802
RMSE = 3,363,132
R2   = 0.892


一般住宅預測：
使用排除最高價 1% 的模型

完整市場預測：
不建議只用單一模型，應該做分段建模
Without top 1% price + Huber

它能讓一半房子的預測誤差控制在約 6.35% 以內，平均相對誤差約 14.39%，原始尺度 R2 約 0.892，整體效果很有說服力。
本研究發現，房價資料具有明顯右偏與極端高價物件。透過 log 轉換、Huber loss 以及排除最高價 1% 的策略，深度學習模型能有效預測一般住宅房價，並在測試集上達到 Log R2 = 0.914、原始尺度 R2 = 0.892 的表現。
