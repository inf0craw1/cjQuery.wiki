# CjQuery
CjQuery는 ES6의 문법을 준수합니다.

## > Methods
### 0. CjQuery Selector
### 1. Color
### 2. Text
### 3. Hide/Show
### 4. Value
### 5. On
### 6. Attr
### 7. Parent

***

## > Methods Usage

### 0. cjQuery Selector
_Ex: $("div.a#a1")<br>
cjQuery는 HTML요소 선택을 쉽게 할 수 있습니다.

### 1. color
_Ex: $("p").color("red");_<br>
Color는 폰트 색상을 설정합니다.

### 2. text
_Ex1: $("p").text();_<br>
_Ex2: $("p").text("abcd");_<br>
text는 엘리먼트의 innerHTML을 가져오거나 설정합니다.

### 3. hide/show
_Ex1: $("div").hide();_<br>
_Ex2: $("div").show();_<br>
hide와 show는 엘리먼트의 display 속성을 "block"하거나 "none"으로 설정합니다.

### 4. value
_Ex1: $("input").value();_<br>
_Ex2: $("input.email").value("example@example.com");_<br>
value는 엘리먼트의 value값을 가져오거나 설정합니다.<br>
이는 6. Attr의 _$("input.email").Attr("value", "example@example.com");_ 으로 대체될 수 있습니다.

### 5. on
_Ex1: $(".submit").on("click", function(){console.log('submit button clicked');});_<br>
_Ex2: $("input").on("keydown", function(e){console.log(e.keyCode);});_<br>
on은 엘리먼트에 이벤트리스너를 설정합니다. "click", "keydown"등 Javascript에서 지원하는 모든 이벤트 리스너를 사용할 수 있습니다.

### 6. attr
Ex1: $("input").attr()