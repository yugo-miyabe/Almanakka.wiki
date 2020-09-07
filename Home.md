## 機能一覧

| 機能名 | 概要 | スクショ |
----|----|----
| 単一日付<br>選択 | 一つの日付を選択する | <img width="420" src="https://user-images.githubusercontent.com/55953256/92352525-3e4e0b80-f119-11ea-8b21-836411b423b7.png">|
| 範囲日付<br>選択 | 日付を範囲選択する | <img width="420" src="https://user-images.githubusercontent.com/55953256/92352534-46a64680-f119-11ea-9a93-333f2d7de368.png">|
| スクロール方向 | カレンダーのスクロール方向を<br>縦か横に指定する ||

## カレンダの種類

| View | Popup |
|----|----|
| <img src ="https://user-images.githubusercontent.com/55953256/92352762-c6341580-f119-11ea-8f2b-6405a7861797.png" width="320" height="620"> | <img src ="https://user-images.githubusercontent.com/55953256/92352825-ecf24c00-f119-11ea-9c97-b7bf06daf0fe.png" width="320" height="620"> |

| FullScreen<br>(Viewを利用してライブラリ利用者が<br>実装する必要あり) |
|----|
| <img src ="https://user-images.githubusercontent.com/55953256/92352843-f7144a80-f119-11ea-8d42-84badb24cbcf.png" alt="NormalSelection" width="320" height="620">  |

## テキストスタイル

<img src ="https://user-images.githubusercontent.com/55953256/92353071-7144cf00-f11a-11ea-88e4-6fead387f4c2.png" width="320" height="600">   
<img src ="https://user-images.githubusercontent.com/55953256/92353074-76098300-f11a-11ea-96de-21561d1143b7.png" width="320" height="600">
<img src ="https://user-images.githubusercontent.com/55953256/92353272-df899180-f11a-11ea-9ed4-837f9a816985.png" width="320" height="600"> 
<img src ="https://user-images.githubusercontent.com/55953256/92353326-fe882380-f11a-11ea-8b52-7da238a2e81d.png" width="320" height="600">

| スクショ | 項目名 | 対応パラメーター | デフォルト値 |
----|----|----|----
|1| 通常時の平日の文字 | weekdayTextAppearance | ##000000 |
|2| 通用時の土曜日の文字 | saturdayTextAppearance | #00B0FF |
|3| 通常時の日曜日の文字 | saturdayTextAppearance | #FF1744 |
|4| 選択時の平日の文字 | weekdaySelectedTextAppearance | #FFFFFF |
|5| 選択時の土曜日の文字 | saturdaySelectedTextAppearance | #FFFFFF |
|6| 選択時の日曜日の文字 | sundaySelectedTextAppearance | #FFFFFF |
|7| 非アクティブの平日の文字 | weekdayDisabledTextAppearance | #BDBDBD |
|8| 非アクティブの土曜日の文字 | saturdayDisabledTextAppearance | #BDBDBD |
|9| 非アクティブの日曜日の文字 | sundayDisabledTextAppearance | #BDBDBD |
|10| 範囲指定時の点 | colorAccent | #FF4081 |
|11| 前後の月の平日の文字色 | weekdayOfDifferentMonthTextAppearance | #9E9E9E |
|12| 前後の月の土曜日の文字色 | saturdayOfDifferentMonthTextAppearance | #9E9E9E |
|13| 前後の月の日曜日の文字 | sundayOfDifferentMonthTextAppearance | #9E9E9E |
|14| 平日のラベル | weekdayLabelTextAppearance | #000000 | 
|15| 土曜日のラベル | saturdayLabelTextAppearance | #00B0FF |
|16| 日曜日のラベル | sundayLabelTextAppearance | #FF1744 |
|17| 年月のフォントサイズ | monthLabelTextAppearance | 20sp |
|17| 年月の文字色 | monthLabelTextAppearance | #000000 |
|18| 日付とラベルのフォントサイズ | TextAppearance.AppCompat.Body1 | 16sp |
|19| ボタンの色 | colorAccent | #FF4081 |

## 背景色
<img src ="https://user-images.githubusercontent.com/55953256/92353914-40fe3000-f11c-11ea-819c-46441ced8fc4.png" width="310" height="600">

| スクショ | 項目名 | 対応パラメーター | デフォルト値 |
----|----|----|----
|1| 選択時の背景色 | colorPrimary | #1976D2 |
|2| ヘッダーの背景色 | background | #4B0082 |

## パディング、マージン
<img src ="https://user-images.githubusercontent.com/55953256/92353928-48253e00-f11c-11ea-834d-92a279e196fd.png" width="310" height="600">

| 項目名 | 対応パラメータ | デフォルト値 | スクショ |
----|----|----|----
| パディング | defaultDayPaddingDp | 8 | - |
| マージン | defaultDayMarginDp | 4 | - |