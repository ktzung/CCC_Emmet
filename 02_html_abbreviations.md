# ⚡ EMMET — BÀI 02
# **HTML ABBREVIATIONS — TỪ CƠ BẢN ĐẾN NÂNG CAO**

## 🎬 "Bảng Cheat Sheet Duy Nhất Em Cần" — Emmet HTML Syntax

*Minh dán cheat sheet Emmet lên tường bàn làm việc. Anh Hùng: "2 tuần nữa em sẽ gỡ nó xuống — vì đã thuộc lòng."*

---

## 🎯 MỤC TIÊU

Sau bài này, bạn sẽ thành thạo **100% cú pháp Emmet cho HTML**:
- Tạo elements, classes, IDs
- Nesting (con), Sibling (anh em), Climb-up (leo lên)
- Multiplication (nhân bản) + Numbering (đánh số)
- Grouping + Text content
- Implicit tag names

---

## 1. **CƠ BẢN: ELEMENTS, CLASS, ID**

### 1.1. Element đơn giản

| Abbreviation | Tab → | Kết quả |
|-------------|-------|---------|
| `div` | → | `<div></div>` |
| `p` | → | `<p></p>` |
| `h1` | → | `<h1></h1>` |
| `button` | → | `<button></button>` |
| `img` | → | `<img src="" alt="">` (self-closing!) |
| `input` | → | `<input type="text">` |
| `br` | → | `<br>` |

### 1.2. Class (dấu chấm `.`)

| Abbreviation | Kết quả |
|-------------|---------|
| `div.container` | `<div class="container"></div>` |
| `p.text-center` | `<p class="text-center"></p>` |
| `div.card.shadow.rounded` | `<div class="card shadow rounded"></div>` |
| `.box` | `<div class="box"></div>` ← div là mặc định! |

> 💡 **Mẹo:** Gõ `.classname` mà không có tên thẻ → Emmet tự hiểu là `div`

### 1.3. ID (dấu thăng `#`)

| Abbreviation | Kết quả |
|-------------|---------|
| `div#hero` | `<div id="hero"></div>` |
| `#app` | `<div id="app"></div>` |
| `section#about.py-5` | `<section id="about" class="py-5"></section>` |

### 1.4. Kết hợp Class + ID

```
nav#main-nav.navbar.fixed-top
```
→
```html
<nav id="main-nav" class="navbar fixed-top"></nav>
```

---

## 2. **NESTING: QUAN HỆ CHA-CON-ANH EM**

### 2.1. Child `>` (Con trực tiếp)

```
ul>li
```
→
```html
<ul>
    <li></li>
</ul>
```

**Nesting sâu hơn:**
```
nav>ul>li>a
```
→
```html
<nav>
    <ul>
        <li><a href=""></a></li>
    </ul>
</nav>
```

### 2.2. Sibling `+` (Anh em cùng cấp)

```
h1+p+button
```
→
```html
<h1></h1>
<p></p>
<button></button>
```

### 2.3. Climb-up `^` (Leo lên cấp cha)

```
div>p>span^a
```
→
```html
<div>
    <p><span></span></p>
    <a href=""></a>       <!-- Leo lên 1 cấp, cùng cấp với <p> -->
</div>
```

**Leo 2 cấp:**
```
div>ul>li^^p
```
→
```html
<div>
    <ul>
        <li></li>
    </ul>
</div>
<p></p>     <!-- Leo 2 cấp, ra ngoài div -->
```

> 💡 **Mẹo:** Thay vì dùng `^` nhiều lần, hãy dùng **Grouping** `()` — dễ đọc hơn.

---

## 3. **MULTIPLICATION `*` VÀ NUMBERING `$`**

### 3.1. Multiplication (Nhân bản)

```
ul>li*5
```
→
```html
<ul>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
    <li></li>
</ul>
```

**Thực tế — 3 cards Bootstrap:**
```
.row>.col-md-4*3>.card>img+h3+p
```
→
```html
<div class="row">
    <div class="col-md-4">
        <div class="card">
            <img src="" alt="">
            <h3></h3>
            <p></p>
        </div>
    </div>
    <div class="col-md-4">
        <div class="card">
            <img src="" alt="">
            <h3></h3>
            <p></p>
        </div>
    </div>
    <div class="col-md-4">
        <div class="card">
            <img src="" alt="">
            <h3></h3>
            <p></p>
        </div>
    </div>
</div>
```

*⏱ Thời gian: 3 giây. Bằng tay: 3 phút.*

### 3.2. Numbering `$` (Đánh số tự động)

```
ul>li.item-$*5
```
→
```html
<ul>
    <li class="item-1"></li>
    <li class="item-2"></li>
    <li class="item-3"></li>
    <li class="item-4"></li>
    <li class="item-5"></li>
</ul>
```

**Padding zeros (`$$`):**
```
ul>li.item-$$*5
```
→ `item-01`, `item-02`, ..., `item-05`

**Đánh số ngược (`@-`):**
```
ul>li.item-$@-*5
```
→ `item-5`, `item-4`, ..., `item-1`

**Đánh số từ N (`@N`):**
```
ul>li.item-$@3*5
```
→ `item-3`, `item-4`, ..., `item-7`

---

## 4. **GROUPING `()` VÀ TEXT `{}`**

### 4.1. Grouping (Nhóm)

```
(header>nav>a*3)+(main>h1+p)+(footer>p)
```
→
```html
<header>
    <nav>
        <a href=""></a>
        <a href=""></a>
        <a href=""></a>
    </nav>
</header>
<main>
    <h1></h1>
    <p></p>
</main>
<footer>
    <p></p>
</footer>
```

*🎯 Toàn bộ page structure trong 1 dòng Emmet!*

### 4.2. Text Content `{}`

```
a{Click me}
```
→
```html
<a href="">Click me</a>
```

**Kết hợp numbering:**
```
ul>li{Item $}*3
```
→
```html
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>
```

**Thực tế — Navigation:**
```
nav>ul>li*4>a{Menu $}
```
→
```html
<nav>
    <ul>
        <li><a href="">Menu 1</a></li>
        <li><a href="">Menu 2</a></li>
        <li><a href="">Menu 3</a></li>
        <li><a href="">Menu 4</a></li>
    </ul>
</nav>
```

---

## 5. **ATTRIBUTES `[]`**

```
a[href="https://google.com" target="_blank"]{Google}
```
→
```html
<a href="https://google.com" target="_blank">Google</a>
```

```
input[type="email" placeholder="Enter email" required]
```
→
```html
<input type="email" placeholder="Enter email" required>
```

**Kết hợp tất cả:**
```
form#login>input[type="email" placeholder="Email"]+input[type="password" placeholder="Password"]+button[type="submit"]{Login}
```
→
```html
<form id="login">
    <input type="email" placeholder="Email">
    <input type="password" placeholder="Password">
    <button type="submit">Login</button>
</form>
```

---

## 6. **IMPLICIT TAG NAMES (THẺ NGẦM HIỂU)**

Emmet đủ thông minh để đoán thẻ phù hợp:

| Ngữ cảnh | Abbreviation | Kết quả |
|----------|-------------|---------|
| Mặc định | `.box` | `<div class="box">` |
| Trong `<ul>` | `ul>.item*3` | `<li class="item">` |
| Trong `<table>` | `table>.row>.cell*3` | `<tr>` + `<td>` |
| Trong `<select>` | `select>.opt*3` | `<option class="opt">` |
| Inline context | `em>.highlight` | `<span class="highlight">` |

---

## 7. **BÀI TẬP THỰC HÀNH**

### BT1: Giải mã Emmet (đọc → đoán kết quả)
```
1. div.wrapper>header>h1{My Site}+nav>ul>li*4>a{Link $}
2. .container>.row>.col-lg-3.col-md-6*4>.card.h-100>img.card-img-top+.card-body>h5.card-title{Product $}+p.card-text{Description}+a.btn.btn-primary{Buy Now}
3. table>thead>tr>th{Column $}*5^tbody>(tr>td{Data $-$}*5)*3
```

### BT2: Viết Emmet (mô tả → viết abbreviation)
1. Một `<section>` id "features" chứa 3 `<article>`, mỗi article có icon `<i>`, title `<h3>`, và mô tả `<p>`
2. Một form đăng ký gồm: input tên, input email, select chọn thành phố (3 options), textarea, nút Submit
3. Footer 4 cột (dùng Bootstrap grid) — mỗi cột có `<h4>` title và `<ul>` 5 links

---

## 📝 TỔNG KẾT CÚ PHÁP

| Ký hiệu | Ý nghĩa | Ví dụ |
|---------|---------|-------|
| `.` | class | `div.box` |
| `#` | id | `div#app` |
| `>` | child (con) | `ul>li` |
| `+` | sibling (anh em) | `h1+p` |
| `^` | climb up (leo lên) | `div>p^a` |
| `*` | multiplication (nhân) | `li*5` |
| `$` | numbering (đánh số) | `li.item-$*3` |
| `()` | grouping (nhóm) | `(div>p)*3` |
| `{}` | text content | `a{Click}` |
| `[]` | attributes | `a[href="#"]` |
| `!` | HTML5 boilerplate | `!` → full page |

---

**Bài tiếp theo:** [03. CSS Abbreviations](./03_css_abbreviations.md) — Emmet cho CSS — viết styles nhanh gấp 5 lần.
