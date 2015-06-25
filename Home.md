# 單機版 輸入標籤轉換網站
主要為公司製作標籤產生器，只需填入資訊後按下列印即可轉換成，本公司專屬的出貨標籤，基本列印時會將標籤以每五個為一頁，免伺服器只需瀏覽器開啟即可執行。
![標籤結果](https://lh3.googleusercontent.com/-i8jysksQHXc/VYv8yC3y-5I/AAAAAAAAAFU/fj0qJkq5DNo/s865/tag_print.png)

只需要輸入完正確的內容按下列印，淨重、單位重量可換成小數兩位(輸入20顯示20.00)，即可轉換成標籤格式和正確的數量判斷是否正確輸入數值。
![首頁圖](https://lh3.googleusercontent.com/-kH2zHLKK6iY/VYvJZnrOBjI/AAAAAAAAAEQ/fzwVY2O94Ww/s1204/index_print.png)


計算每5個標籤自動換頁。
![print_code](https://lh3.googleusercontent.com/-VBZlly3kMBc/VYv96wOwvxI/AAAAAAAAAFo/ezSruv2xJ1w/s512/open_print_code.png)

當自動列印時需要換頁，遇到此css會自動換頁。<br>
`<p style="page-break-after: always">`


開啟新視窗將此新視窗內容寫入此標籤格式和內容<br>
`var mywindow = window.open("","mywindow","width=300","height=500");
		mywindow.document.write('<html><head><meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />');
		mywindow.document.write('<style type="text/css">table{border-collapse: collapse;width:12.26cm;height: 3.82cm;}td{font-size: 15px;font-family: "標楷體";width: 3.065cm;}tr.border_top{border:solid;border-width:1px 1px 0px 1px;border-color:black;height: 0.63cm;}tr.border_between{border:solid;border-width:0px 1px 0px 1px;border-color:black;height: 0.63cm;}tr.border_bottom {border:solid;border-width:0px 1px 1px 1px;border-color:black;height: 0.63cm;}div.border_dash{border:dashed;border-width:1px 1px 1px 0px;height: 3.82cm;width:13.1cm;padding-bottom: 0.6cm;padding-top: 0.6cm;}');
		mywindow.document.write('</style></head><body onload="window.print();window.close()">'+new_paper+'</body></html>');`

其實標籤格式已存在輸入介面中，隱藏在背景底部中....<br>
`<div class="paper" id="paper" style="visibility:hidden">`