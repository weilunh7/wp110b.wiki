範例:<br/>
body {<br/>
    background-color:#d0e4fe;<br/>
}<br/>
h1 {<br/>
    color:orange;<br/>
    text-align:center;<br/>
}<br/>
p {<br/>
    font-family:"Times New Roman";<br/>
    font-size:20px;<br/>
}<br/>
<hr>
語法<br/>
範例:h1 {color:blue;font-size:12px;}<br/>
h1:選擇器<br/>
color,font-size:屬性<br/>
blue,12px:值<br/>
<hr>
id,class選擇器<br/>
id:<br/>
#para1<br/>
{<br/>
    text-align:center;<br/>
    color:red;<br/>
}<br/>
*id="para1"<br/>
<br/>
class:<br/>
.center {text-align:center;}<br/>
可接在特定html元素後:p.center {text-align:center;}<br/>
<hr>
CSS引用<br/>
1.外部:&lt;link rel="stylesheet" type="text/css" href="mystyle.css"><br/>
2.內部:&lt;style>CSS&lt;style><br/>
3.內聯:&lt;p style="CSS"><br/>
<hr>
背景<br/>
顏色:body {background-color:顏色;}<br/>
圖像:body {background-image:url('paper.gif');}<br/>
簡寫屬性(合併):body {background:#ffffff url('img_tree.png') no-repeat right top;}<br/>
<hr>
文本<br/>
顏色:16,rgb,name<br/>
對齊方式:{text-align:justify;} 每行展開寬度相等，左右邊距對齊<br/>
<hr>
字體:p{font-family:"文字", Times, serif;}<br/>
<hr>
連結<br/>
連結樣式<br/>
a:link{顏色(文字,背景)}未訪問<br/> 
a:visited{顏色(文字,背景)}已訪問<br/>
a:hover{顏色(文字,背景)}鼠標在文字上<br/>
a:active{顏色(文字,背景)}點擊那一刻<br/>
<hr>
列表<br/>
無序(ul):特殊圖形<br/>
有序(ol):數字,字母<br/>
ex.<br/>
ul.a {list-style-type: circle;}<br/>
ol.c {list-style-type: upper-roman;}<br/>
(圖像)ul{list-style-image: url('sqpurple.gif');}<br/>
<hr>
表格<br/>
表格邊框<br/>
table, th, td<br/>
{<br/>
    border: 1px solid black;<br/>
}<br/>
<br/>
摺疊邊框<br/>
table<br/>
{<br/>
    border-collapse:collapse;<br/>
}<br/>
<br/>
table,th, td<br/>
{<br/>
    border: 1px solid black;<br/>
}<br/>
<br/>
寬度,高度<br/>
table <br/>
{<br/>
    width:100%;<br/>
}<br/>
th<br/>
{<br/>
    height:50px;<br/>
}<br/>
<br/>
表格文字對齊<br/>
td<br/>
{<br/>
    text-align:模式;<br/>
}<br/>
<br/>
表格顏色<br/>
table, td, th<br/>
{<br/>
    border:1px solid 顏色;<br/>
}<br/>
th<br/>
{<br/>
    background-color:顏色;<br/>
    color:顏色;<br/>
}<br/>
<hr>
![box-model](https://www.runoob.com/images/box-model.gif)



