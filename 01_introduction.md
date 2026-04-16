# ⚡ EMMET — BÀI 01
# **EMMET LÀ GÌ? TẠI SAO PHẢI HỌC?**

## 🎬 "Gõ 500 Dòng HTML Trong 30 Giây" — Siêu Năng Lực Của Developer

*Ngày thứ 3 thực tập. Minh ngồi cạnh chị Hà, cùng code 1 trang Landing Page.*

*Minh gõ từng thẻ một:*
```
<div class="container">
    <div class="row">
        <div class="col-md-4">
            <div class="card">
                <img src="" alt="">
                <h3></h3>
                <p></p>
            </div>
        </div>
    </div>
</div>
```
*Mất 2 phút cho 1 card. Còn 12 cards nữa.*

*Chị Hà liếc qua, gõ:*
```
.container>.row>.col-md-4*3>.card>img+h3+p
```
*Nhấn Tab. BÙM — 3 cards hoàn chỉnh xuất hiện trong 3 GIÂY.*

*"Cái gì vậy chị?!"*

*"Emmet. Học trong 1 buổi chiều, tiết kiệm CẢ ĐỜI. Welcome to speed coding."*

---

## 🎯 MỤC TIÊU HỌC TẬP

Sau bài này, bạn sẽ:
- Hiểu **Emmet là gì** và tại sao nó là công cụ #1 của mọi Frontend Developer
- Biết cách **kích hoạt Emmet** trong VS Code
- Hiểu **triết lý** đằng sau Emmet: CSS Selector Syntax = HTML Generator

---

## 1. **EMMET LÀ GÌ?**

### 1.1. Định Nghĩa

**Emmet** (trước đây là Zen Coding) là một plugin/toolkit cho text editor giúp viết HTML và CSS **nhanh gấp 10-50 lần** bằng cú pháp viết tắt (abbreviation).

```
Emmet Abbreviation    →    Nhấn Tab/Enter    →    HTML đầy đủ
       (1 dòng)                                    (nhiều dòng)
```

### 1.2. Tại Sao Phải Học?

| Không có Emmet ❌ | Có Emmet ✅ |
|:---:|:---:|
| Gõ từng thẻ `<div>`, `</div>` | Gõ `div` + Tab |
| Gõ lặp lại 10 lần cho 10 items | Gõ `*10` cho 10 items |
| Copy-paste rồi sửa từng cái | Tự generate + auto-numbering |
| **2 phút** cho 1 component | **3 giây** cho 1 component |

### 1.3. Emmet Đã Có Sẵn Trong VS Code!

> 💡 **Tin vui:** Nếu bạn dùng **VS Code**, Emmet đã được cài sẵn. Không cần install gì thêm. Chỉ cần gõ abbreviation → nhấn **Tab** hoặc **Enter**.

**Kiểm tra nhanh:** Mở VS Code → Tạo file `test.html` → Gõ `!` → Nhấn **Tab**

```html
<!-- Kết quả: TOÀN BỘ boilerplate HTML5 xuất hiện -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

*Nếu thấy kết quả trên → Emmet đã sẵn sàng! 🎉*

---

## 2. **TRIẾT LÝ EMMET: CSS SELECTOR = HTML GENERATOR**

### Bí Mật Lớn Nhất

> *Anh Hùng: "Em biết CSS selector `div.container` chọn `<div class="container">` không?"*
> 
> *Minh: "Biết ạ."*
> 
> *"Emmet hoạt động NGƯỢC LẠI. Thay vì selector chọn HTML, abbreviation SINH RA HTML."*

| CSS Selector (chọn) | Emmet Abbreviation (sinh) | Kết quả HTML |
|-----|-----|-----|
| `div.box` | `div.box` + Tab | `<div class="box"></div>` |
| `ul>li` | `ul>li` + Tab | `<ul><li></li></ul>` |
| `p#intro` | `p#intro` + Tab | `<p id="intro"></p>` |

> 💡 **Nếu bạn biết CSS Selectors, bạn đã biết 80% Emmet!** Đây là lý do nên học CSS Selectors trước.

---

## 3. **TỔNG KẾT**

| Khái niệm | Ghi nhớ |
|-----------|---------|
| **Emmet** | Plugin viết tắt HTML/CSS, có sẵn trong VS Code |
| **Cách dùng** | Gõ abbreviation → Tab/Enter |
| **Triết lý** | CSS Selector syntax ngược = HTML generator |
| **Tốc độ** | Nhanh hơn 10-50x so với gõ thủ công |

---

**Bài tiếp theo:** [02. HTML Abbreviations](./02_html_abbreviations.md) — Học tất cả cú pháp Emmet cho HTML từ cơ bản đến nâng cao.
