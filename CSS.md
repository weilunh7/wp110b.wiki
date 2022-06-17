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
盒子模型<br/>
盒子模型<br/>
Margin(外邊距)<br/>
Border(外框)<br/>
Padding(內邊距)<br/>
Content(內容)<br/>
ex.<br/>
div {<br/>
    width: 300px;<br/>
    border: 25px solid green;<br/>
    padding: 25px;<br/>
    margin: 25px;<br/>
}<br/>
總寬度:300寬+50左右填充+50左右邊框+50左右邊距<br/>
<hr>
邊框<br/>
none: 無<br/>
dotted: 一點線邊框<br/>
dashed: 虛線邊框<br/>
solid: 實線邊框<br/>
double: 兩個邊框，與border-width相關<br/>
groove: 定义3D沟槽边框。效果取决于边框的颜色值<br/>
ridge: 3D脊邊框<br/>
inset: 3D嵌入邊框<br/>
outset: 3D突出邊框<br/>
<br/>
邊框寬度<br/>
1.px,em<br/>
2.thick,medium,thin<br/>
ex.<br/>
p.one<br/>
{<br/>
    border-style:solid;<br/>
    border-width:5px;<br/>
}<br/>
p.two<br/>
{<br/>
    border-style:solid;<br/>
    border-width:medium;<br/>
}<br/>
<br/>
邊框顏色<br/>
border-style:solid;<br/>
border-color:red;<br/>
border-color:#98bf21;<br/>
*兩個同時要有<br/>
<br/>