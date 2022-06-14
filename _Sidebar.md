# CSS

## CSS語法
![](https://www.w3schools.com/css/img_selector.gif)

`p {
  color: red;
  text-align: center;
}`
* p是 CSS 中的選擇器（它指向要設置樣式的 HTML 元素：<p>）。
* color是一個屬性，並且red是屬性值
* text-align是一個屬性，並且center是屬性值

## CSS 元素選擇器
例子
在這裡，頁面上的所有 <p> 元素都將居中對齊，文本顏色為紅色： 

`p {
  text-align: center;
  color: red;
}`

## CSS顏色
使用預定義的顏色名稱或 RGB、HEX、HSL、RGBA、HSLA 值指定顏色。
`<!DOCTYPE html>`<br>
`<html>`<br>
`<body>`<br>

`<h1 style="background-color:Tomato;">Tomato</h1>`<br>
`<h1 style="background-color:Orange;">Orange</h1>`<br>
`<h1 style="background-color:DodgerBlue;">DodgerBlue</h1>`<br>
`<h1 style="background-color:MediumSeaGreen;">MediumSeaGreen</h1>`<br>
`<h1 style="background-color:Gray;">Gray</h1>`<br>
`<h1 style="background-color:SlateBlue;">SlateBlue</h1>`<br>
`<h1 style="background-color:Violet;">Violet</h1>`<br>
`<h1 style="background-color:LightGray;">LightGray</h1>`<br>

`</body>`<br>
`</html>`<br>



## CSS 背景顏色
`<h1 style="background-color:DodgerBlue;">Hello World</h1>`<br>
`<p style="background-color:Tomato;">Lorem ipsum...</p>`

## CSS背景
* background-color
* background-image
* background-repeat
* background-attachment
* background-position
* background（速記屬性）

## CSS 邊框樣式
* 1. dotted- 定義虛線邊框
* 2. dashed- 定義虛線邊框
* 3. solid- 定義實心邊框
* 4. double- 定義雙邊框
* 5. groove- 定義 3D 凹槽邊框。效果取決於border-color的值
* 6. ridge- 定義 3D 脊狀邊界。效果取決於border-color的值
* 7. inset- 定義 3D 插入邊框。效果取決於border-color的值
* 8. outset- 定義 3D 起始邊界。效果取決於border-color的值
* 9. none- 定義無邊界
* 10. hidden- 定義隱藏邊框

## CSS 邊距
* margin-top
* margin-right
* margin-bottom
* margin-left

## CSS 填充
* padding-top
* padding-right
* padding-bottom
* padding-left

## CSS高度、寬度和最大寬度
CSSheight和width屬性用於設置元素的高度和寬度。
CSSmax-width屬性用於設置元素的最大寬度。

## CSS 高度和寬度值
height和width屬性可能具有以下值：
* auto- 這是默認設置。瀏覽器計算高度和寬度
* length- 以 px、cm 等為單位定義高度/寬度。
* %- 以包含塊的百分比定義高度/寬度
* initial- 將高度/寬度設置為其默認值
* inherit- 高度/寬度將從其父值繼承
### EX:
設置 <div> 元素的高度和寬度：

`div {`
  `height: 200px;`
  `width: 50%;`
  `background-color: powderblue;`
`}`

## CSS圖標
將圖標添加到 HTML 頁面的最簡單方法是使用圖標庫，例如 Font Awesome。
將指定圖標類的名稱添加到任何內聯 HTML 元素（如<i>或 <span>）。

## 引導圖標
要使用 Bootstrap 字形圖標，<head>請在 HTML 頁面的部分中添加以下行：

`<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">`

## CSS鏈接
## 樣式鏈接
可以使用任何 CSS 屬性（例如color、font-family、 background等）對鏈接進行樣式設置。
* a:link- 一個正常的、未訪問的鏈接
* a:visited- 用戶訪問過的鏈接
* a:hover- 用戶將鼠標懸停在鏈接上時的鏈接
* a:active- 點擊時的鏈接
## CSS圓角
使用 CSSborder-radius屬性，您可以給任何元素“圓角”。


