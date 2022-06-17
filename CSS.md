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
# 語法<br/>
範例:h1 {color:blue;font-size:12px;}<br/>
h1:選擇器<br/>
color,font-size:屬性<br/>
blue,12px:值<br/>
<hr>
# id,class選擇器<br/>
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
# CSS引用<br/>
1.外部:&lt;link rel="stylesheet" type="text/css" href="mystyle.css"><br/>
2.內部:&lt;style>CSS&lt;style><br/>
3.內聯:&lt;p style="CSS"><br/>
<hr>
# 背景<br/>
顏色:body {background-color:顏色;}<br/>
圖像:body {background-image:url('paper.gif');}<br/>
簡寫屬性(合併):body {background:#ffffff url('img_tree.png') no-repeat right top;}<br/>
<hr>
# 文本<br/>
顏色:16,rgb,name<br/>
對齊方式:{text-align:justify;} 每行展開寬度相等，左右邊距對齊<br/>
<hr>
# 字體:p{font-family:"文字", Times, serif;}<br/>
<hr>
# 連結<br/>
連結樣式<br/>
a:link{顏色(文字,背景)}未訪問<br/> 
a:visited{顏色(文字,背景)}已訪問<br/>
a:hover{顏色(文字,背景)}鼠標在文字上<br/>
a:active{顏色(文字,背景)}點擊那一刻<br/>
<hr>
# 列表<br/>
無序(ul):特殊圖形<br/>
有序(ol):數字,字母<br/>
ex.<br/>
ul.a {list-style-type: circle;}<br/>
ol.c {list-style-type: upper-roman;}<br/>
(圖像)ul{list-style-image: url('sqpurple.gif');}<br/>
<hr>
# 表格<br/>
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
# 盒子模型<br/>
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
# 邊框<br/>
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
邊框單邊<br/>
border-位置-style:形式;<br/>
<br/>
邊框簡寫<br/>
ex.border:5px solid red;
<hr>
# 輪廓(outline)<br/>
outline:所有輪廓屬性<br/>
outline-color:顏色<br/>
outline-style:樣式<br/>
outline-width:寬度<br/>
<hr>
# 外邊距(margin)<br/>
值:auto,length,%<br/>
<br/>
單邊<br/>
ex.margin-邊:值;<br/>
<br/>
簡寫<br/>
margin:值<br/>
1.上下左右<br/>
2.上(左右)下<br/>
3.(上下)(左右)<br/>
4.(上下左右)<br/>
<hr>
# *填充(padding)同margin<br/>
<hr>
# 分組,嵌套選擇器<br/>
分組:h1,h2,p{color:green;}<br/>
嵌套:p{ },.marked{ },.marked p{ },p.marked{ }<br/>
<hr>
# 尺寸<br/>
height:元素高度<br/>
line-height:行高<br/>
max-height:元素最大高度<br/>
max-width:元素最大寬度<br/>
min-height:元素最小高度<br/>
min-width元素最小寬度<br/>
width:寬度<br/>
<hr>
# 顯示<br/>
隱藏 ex.h1.hidden {visibility:hidden;}<br/>
更改內聯元素和塊元素<br/>
ex.內聯:li {display:inline;}<br/>
ex.塊:span {display:block;}<br/>
<hr>
# 定位(position)<br/>
1.static<br/>
ex.<br/>
div.static(默認，不會受到 top, bottom, left, right影響) {<br/>
    position: static;<br/>
    border: 3px solid #73AD21;<br/>
}<br/>
2.fixed(視窗是滚動的它也不会移動)<br/>
ex.<br/>
p.pos_fixed<br/>
{<br/>
    position:fixed;<br/>
    top:30px;<br/>
    right:5px;<br/>
}<br/>
3.relative(相對其正常位置)<br/>
ex.<br/>
h2.pos_left<br/>
{<br/>
    position:relative;<br/>
    left:-20px;<br/>
}<br/>
4.absolute(绝對定位的元素的位置相對于最近的已定位父元素，如果元素没有已定位的父元素，那麼它的位置相對于<html>)<br/>
ex.<br/>
h2<br/>
{<br/>
    position:absolute;<br/>
    left:100px;<br/>
    top:150px;<br/>
}<br/>
5.sticky(基于用户的滚動位置來定位)<br/>
ex.<br/>
div.sticky {<br/>
    position: -webkit-sticky; /* Safari */<br/>
    position: sticky;<br/>
    top: 0;<br/>
    background-color: green;<br/>
    border: 2px solid #4CAF50;<br/>
}<br/>
<br/>
重疊元素<br/>
ex.<br/>
img<br/>
{<br/>
    position:absolute;<br/>
    left:0px;<br/>
    top:0px;<br/>
    z-index:-1;<br/>
}<br/>
*z-index:-1:最後面<br/>
*沒z-，越後設置越前後設置越前<br/>
<hr>
# 布局(overflow)<br/>
1.visible:默認，內容不會被修剪，元素框外<br/>
2.hidden:會被修剪，其餘內容不可見<br/>
3.scroll<:會被修剪，滑鼠滾動調看其餘內容br/>
4.auto:如果會被修剪，滑鼠滾動調看其餘內容<br/>
5.inherit:父元素繼承<br/>
<hr>
# 浮動(float)<br/>
ex.img{float:right;}<br/>
*多個浮動放一起會相鄰<br/>
*清除 .text_line{clear:both;}<br/>
<hr>
# 對齊<br/>
元素居中對齊(margin: auto;)<br/>
文本居中對齊(text-align: center;)<br/>
圖片居中對齊(margin: auto;)<br/>
左右對齊(定位)(position: absolute;)<br/>
左右對齊(float)(float: right;)<br/>
垂直居中(padding)(padding: 70px 0;)<br/>
垂直居中(line-height)(line-height: 1.5;display: inline-block;vertical-align: middle;)<br/>
垂直居中(position 和 transform) (margin: 0;position: absolute;op: 50%;left: 50%;transform: translate(-50%, -50%);)<br/>
水平和垂直都居中(padding 和 text-align: center)<br/>
<hr>
# 選擇器<br/>
後代選擇器(以空格     分隔)<br/>
子元素選擇器(以大於 > 號分隔）<br/>
相鄰兄弟選擇器（以加號 + 分隔）<br/>
普通兄弟選擇器（以波浪號 ～ 分隔）<br/>

