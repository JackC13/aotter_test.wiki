<br />功能測試：
<br />1.nodeJs run 起server.js
<br />2.index.html 用webserver工具建置

<br />網頁使用sdk需載入
 - ./dist/sdk.bundle.js
 - ./dist/main.css

<br />sdk簡易說明：
<br />廣告最外層為id=ad_box class="container-fluid"的div
 - ad-type=>指定顯示廣告類別(VIDEO,BANNER)，沒指定的話會全部廣告都帶出來
 - is-done=>廣告是否載入完

<br />廣告欄位會在class="row"的div內
<br />每個廣告欄位為class="ad-block col-4"的div,可以調整bootstrap的col變更每列顯示數量
<br />有幾個廣告欄位就會取幾則廣告

<br />指定顯示VIDEO類型的廣告，兩則範例如下：
<br />`<div id="ad_box" class="container-fluid" ad-type="VIDEO" is-done="n">`
<br />&nbsp;&nbsp;`<div class="row">`
<br />&nbsp;&nbsp;&nbsp;&nbsp;`<div class="ad-block col-4"></div>`
<br />&nbsp;&nbsp;&nbsp;&nbsp;`<div class="ad-block col-4"></div>`
<br />&nbsp;&nbsp;`</div>`
<br />`</div>`
