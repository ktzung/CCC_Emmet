# ⚡ EMMET — BÀI 04
# **EMMET WORKFLOWS & PRO TIPS**

## 🎬 "Tôi Code 1 Trang Landing Trong 10 Phút" — Emmet + Live Server + DevTools

*Demo cuối khóa. Chị Hà bấm Start timer → chia sẻ màn hình. 10 phút. 1 landing page hoàn chỉnh.*

*Phút 0-2: Emmet generate toàn bộ HTML structure*
*Phút 2-7: Emmet CSS abbreviations + Live Server preview realtime*
*Phút 7-10: Fine-tune responsive + polish*

*"Không có Emmet, việc này mất 45 phút. Với Emmet + đúng workflow = 10 phút."*

---

## 1. **WORKFLOW: TỪ FIGMA ĐẾN CODE**

### Step 1: Phân tích bố cục → Viết Emmet 1 dòng

```
Figma:                      Emmet:
┌─ Header ─────────┐        (header>.container>a.logo{Brand}+nav>ul>li*4>a{Link $})
├─ Hero ───────────┤        +(main>section#hero>.container>.row>.col-md-6*2)
├─ Features 3 cols ┤        +(section#features>.container>h2{Features}+.row>.col-md-4*3>.card>i.icon+h3{Feature $}+p{Description})
├─ CTA ────────────┤        +(section#cta>.container>h2{Ready?}+p+a.btn{Get Started})
└─ Footer ─────────┘        +(footer>.container>.row>.col-md-3*4>h4{Section $}+ul>li*4>a{Link})
```

### Step 2: Generate HTML → Mở Live Server

```bash
# VS Code: mở index.html → Ctrl+Shift+P → "Live Server: Open"
# Mỗi thay đổi → browser cập nhật REAL-TIME
```

### Step 3: Viết CSS bằng abbreviations

```css
/* Gõ tắt → Tab → expand → save → browser cập nhật */
.hero { d:f → jc:c → ai:c → mih:100vh → bgc:#1a1a2e → c:#fff }
```

---

## 2. **PRO TIPS — MẸO CỦA SENIOR DEVELOPER**

### Tip 1: Wrap with Abbreviation (Ctrl+Shift+P)

Có sẵn nhiều `<li>` text, muốn bọc mỗi dòng trong `<li><a>`:
1. Select text
2. `Ctrl+Shift+P` → "Emmet: Wrap with Abbreviation"
3. Gõ `ul>li*>a`

### Tip 2: Balance Tag (Ctrl+D patterns)

Emmet tự đóng thẻ. Nhưng nếu code có sẵn, dùng:
- `Ctrl+Shift+P` → "Emmet: Balance Outward" → Select cả thẻ bao ngoài
- Giúp nhanh chóng select component

### Tip 3: Lorem Ipsum tự động

```
p>lorem        → <p> + 30 từ lorem ipsum
p>lorem10      → <p> + 10 từ
ul>li*3>lorem5 → 3 <li>, mỗi cái 5 từ
```

### Tip 4: Custom Snippets

File `emmet.json` trong VS Code settings:
```json
{
    "html": {
        "snippets": {
            "card": "div.card>img.card-img-top+div.card-body>h5.card-title+p.card-text+a.btn.btn-primary{Learn more}",
            "hero": "section.hero>div.container>div.row>div.col-lg-6>h1+p+a.btn.btn-lg"
        }
    }
}
```
Giờ gõ `card` + Tab → generate card component chuẩn!

### Tip 5: Emmet trong JSX (React)

VS Code settings (`settings.json`):
```json
{
    "emmet.includeLanguages": {
        "javascript": "javascriptreact",
        "typescript": "typescriptreact"
    }
}
```
→ Emmet hoạt động trong `.jsx` và `.tsx`!

---

## 3. **REAL-WORLD EXAMPLES**

### Landing Page Structure (1 dòng Emmet)

```
!
```
Rồi trong `<body>`:
```
(header.navbar>.container>a.navbar-brand{🚀 StartupName}+nav>ul.nav>li.nav-item*4>a.nav-link{Link $})+(main>(section#hero.py-5>.container>.row>(div.col-lg-6>h1.display-4{Build Something Amazing}+p.lead{Description here}+div.d-flex.gap-3>a.btn.btn-primary.btn-lg{Get Started}+a.btn.btn-outline-secondary.btn-lg{Learn More})+(div.col-lg-6>img.img-fluid[src="hero.png"]))+(section#features.py-5>.container>h2.text-center.mb-5{Features}+div.row.g-4>div.col-md-4*3>div.card.h-100.text-center.p-4>div.card-body>i.fs-1.mb-3+h5.card-title{Feature $}+p.card-text>lorem20))+(footer.bg-dark.text-white.py-4>.container>.row>div.col-md-3*4>h5{Section $}+ul.list-unstyled>li*4>a.text-white-50{Link})
```

### Bootstrap Dashboard Sidebar

```
aside#sidebar.bg-dark.text-white.vh-100.p-3>a.d-flex.mb-3>img[src="logo.png" width="30"]+span.fs-4{Admin}^hr+ul.nav.flex-column>li.nav-item*6>a.nav-link.text-white>i.me-2+span{Menu $}
```

---

## 4. **BÀI TẬP TỔNG HỢP**

### BT1: Speed Challenge ⚡
Đặt timer 5 phút. Dùng THUẦN Emmet để tạo:
- Hoàn chỉnh page structure (header, 3 sections, footer)
- Mỗi section có cấu trúc grid Bootstrap
- Tối thiểu 20 elements

### BT2: E-Commerce Product Page
Chỉ dùng Emmet, tạo trang sản phẩm gồm:
- Breadcrumb navigation
- Product gallery (1 ảnh lớn + 4 thumbnails)
- Product info (title, price, rating stars, description, add-to-cart button)
- Related products grid (4 cards)
- Footer 4 cột

---

## 📝 TỔNG KẾT KHÓA HỌC EMMET

| Bài | Nội dung | Key takeaway |
|-----|---------|-------------|
| 01 | Giới thiệu | Emmet = viết HTML/CSS nhanh 10-50x |
| 02 | HTML Abbreviations | `>`, `+`, `*`, `$`, `{}`, `[]`, `()` |
| 03 | CSS Abbreviations | `d:f`, `jc:c`, `m`, `p`, `fz`, `bgc` |
| 04 | Workflows & Tips | Figma → Emmet → Live Server. Custom snippets |

> 💡 **Lời cuối từ Chị Hà:** *"Emmet không phải tool để SHOW OFF tốc độ. Nó giúp em TẬP TRUNG VÀO TƯ DUY thay vì lãng phí thời gian gõ boilerplate. Khi tay không phải nghĩ 'đóng thẻ chưa', đầu được rảnh để nghĩ 'layout này có hợp lý không'."*
