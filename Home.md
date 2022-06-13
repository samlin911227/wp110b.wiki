# HTML
## HTML 文檔
所有 HTML 文檔都必須以文檔類型聲明開頭：<!DOCTYPE html>.

HTML 文檔本身以 . 開頭<html>和結尾</html>。

HTML 文檔的可見部分在<body>和之間</body>。

## HTML 標題
HTML 標題是用<h1>to<h6>標記定義的。
<h1>定義最重要的標題。<h6>定義最不重要的標題。

## HTML 鏈接
HTML鏈接是用<a>標籤定義的：

## HTML 圖像
HTML 圖像是用<img>標籤定義的。

源文件 ( src)、替代文本 ( alt)、 width和height作為屬性提供：

## HTML 圖像語法
HTML<img>標籤用於在網頁中嵌入圖像。

從技術上講，圖像不會插入網頁；圖像鏈接到網頁。該<img>標籤為引用的圖像創建了一個保存空間。

標籤是空的<img>，它只包含屬性，沒有結束標籤。

該<img>標籤有兩個必需的屬性：

src - 指定圖像的路徑
alt - 指定圖像的替代文本


## HTML文件路徑

1. <img src="圖片.jpg"> | “picture.jpg”文件與當前頁面位於同一文件夾中
2. <img src="圖像/圖片.jpg"> | “picture.jpg”文件位於當前文件夾中的images文件夾中
3. <img src="/images/picture.jpg"> | “picture.jpg”文件位於當前網頁根目錄下的 images 文件夾中
4. <img src="../picture.jpg"> | “picture.jpg”文件位於當前文件夾的上一級文件夾中
