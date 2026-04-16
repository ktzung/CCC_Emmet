# ⚡ EMMET — BÀI 03
# **CSS ABBREVIATIONS — VIẾT CSS NHANH GẤP 5 LẦN**

## 🎬 "margin-bottom: 20px Mất 18 Ký Tự. mb20 Mất 4" — CSS Emmet

*Minh viết CSS cho landing page:*
```css
.hero {
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    margin-bottom: 30px;
    background-color: #333;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}
```
*Mất 3 phút gõ từng property.*

*Chị Hà:*
```
.hero {
    d:f
    jc:c
    ai:c
    p:20
    mb:30
    bgc:#333
    bdrs:8
    bxsh:0 4px 6px rgba(0,0,0,0.1)
}
```
*Mỗi dòng gõ xong nhấn Tab → expand ra property đầy đủ. Mất 40 giây.*

---

## 🎯 MỤC TIÊU

Sau bài này bạn sẽ thuộc **50 CSS abbreviations phổ biến nhất** — đủ cho 95% công việc hàng ngày.

---

## 1. **QUY TẮC CHUNG**

### 1.1. Chữ cái đầu mỗi từ

```
Property CSS dài         →    Abbreviation
margin-bottom            →    mb
padding-top              →    pt
background-color         →    bgc
border-radius            →    bdrs
font-size                →    fz
text-align               →    ta
```

### 1.2. Giá trị kèm theo (không cần dấu `:` và `;`)

```
mb20    →    margin-bottom: 20px;
p10-20  →    padding: 10px 20px;
w100p   →    width: 100%;
h50vh   →    height: 50vh;
```

### 1.3. Đơn vị tự nhận diện

| Suffix | Đơn vị | Ví dụ |
|--------|-------|-------|
| Không ghi | `px` | `m10` → `margin: 10px` |
| `p` | `%` | `w100p` → `width: 100%` |
| `e` | `em` | `fz1.5e` → `font-size: 1.5em` |
| `r` | `rem` | `fz1.2r` → `font-size: 1.2rem` |

---

## 2. **TOP 50 CSS ABBREVIATIONS**

### 📦 Box Model

| Abbreviation | Kết quả | Ghi nhớ |
|-------------|---------|---------|
| `m:0` | `margin: 0;` | **m**argin |
| `m:10-20` | `margin: 10px 20px;` | 2 giá trị |
| `m:10-20-30-40` | `margin: 10px 20px 30px 40px;` | 4 giá trị (T-R-B-L) |
| `mt:20` | `margin-top: 20px;` | **m**argin-**t**op |
| `mr:auto` | `margin-right: auto;` | |
| `mb:0` | `margin-bottom: 0;` | |
| `ml:auto` | `margin-left: auto;` | |
| `p:20` | `padding: 20px;` | **p**adding |
| `pt:10` | `padding-top: 10px;` | |
| `w:100p` | `width: 100%;` | **w**idth |
| `w:auto` | `width: auto;` | |
| `h:100vh` | `height: 100vh;` | **h**eight |
| `maw:1200` | `max-width: 1200px;` | **ma**x-**w**idth |
| `mih:100vh` | `min-height: 100vh;` | **mi**n-**h**eight |

### 🎨 Display & Flexbox

| Abbreviation | Kết quả |
|-------------|---------|
| `d:n` | `display: none;` |
| `d:b` | `display: block;` |
| `d:f` | `display: flex;` |
| `d:g` | `display: grid;` |
| `d:if` | `display: inline-flex;` |
| `fxd:c` | `flex-direction: column;` |
| `jc:c` | `justify-content: center;` |
| `jc:sb` | `justify-content: space-between;` |
| `jc:sa` | `justify-content: space-around;` |
| `ai:c` | `align-items: center;` |
| `ai:fs` | `align-items: flex-start;` |
| `fw:w` | `flex-wrap: wrap;` |
| `g:10` | `gap: 10px;` |

### 🖌️ Typography

| Abbreviation | Kết quả |
|-------------|---------|
| `fz:16` | `font-size: 16px;` |
| `fw:700` | `font-weight: 700;` |
| `ff:sans` | `font-family: sans-serif;` |
| `ta:c` | `text-align: center;` |
| `ta:r` | `text-align: right;` |
| `td:n` | `text-decoration: none;` |
| `tt:u` | `text-transform: uppercase;` |
| `lh:1.5` | `line-height: 1.5;` |
| `ls:2` | `letter-spacing: 2px;` |
| `c:#333` | `color: #333;` |

### 🎨 Background & Visual

| Abbreviation | Kết quả |
|-------------|---------|
| `bg:#f5f5f5` | `background: #f5f5f5;` |
| `bgc:#333` | `background-color: #333;` |
| `bgi:url()` | `background-image: url();` |
| `bgz:cover` | `background-size: cover;` |
| `bgp:c` | `background-position: center;` |
| `op:0.5` | `opacity: 0.5;` |
| `bdrs:8` | `border-radius: 8px;` |
| `bd:1px solid #ddd` | `border: 1px solid #ddd;` |
| `bxsh:0 2px 4px rgba(0,0,0,.1)` | `box-shadow: ...` |

### 📐 Positioning

| Abbreviation | Kết quả |
|-------------|---------|
| `pos:r` | `position: relative;` |
| `pos:a` | `position: absolute;` |
| `pos:f` | `position: fixed;` |
| `pos:s` | `position: sticky;` |
| `t:0` | `top: 0;` |
| `r:0` | `right: 0;` |
| `b:0` | `bottom: 0;` |
| `l:0` | `left: 0;` |
| `z:10` | `z-index: 10;` |
| `ov:h` | `overflow: hidden;` |

### 🎭 Transitions & Transforms

| Abbreviation | Kết quả |
|-------------|---------|
| `trs:all .3s ease` | `transition: all 0.3s ease;` |
| `trf:rotate(45deg)` | `transform: rotate(45deg);` |
| `cur:p` | `cursor: pointer;` |

---

## 3. **COMBO THỰC TẾ: VIẾT CLASS HOÀN CHỈNH**

### Ví dụ: Card Component

Gõ từng dòng + Tab:
```
/* Gõ abbreviation bên trái, nhấn Tab để expand */
.card {
    d:f           → display: flex;
    fxd:c         → flex-direction: column;
    bdrs:12       → border-radius: 12px;
    ov:h          → overflow: hidden;
    bxsh:0 2px 8px rgba(0,0,0,.1) → box-shadow: ...;
    trs:all .3s   → transition: all 0.3s;
}

.card:hover {
    trf:translateY(-4px) → transform: translateY(-4px);
    bxsh:0 8px 24px rgba(0,0,0,.15) → box-shadow: ...;
}
```

---

## 4. **BÀI TẬP**

### BT1: Đọc abbreviation → đoán CSS output
```
1. d:f + jc:sb + ai:c + p:20-40
2. pos:f + t:0 + l:0 + w:100p + z:999 + bgc:rgba(0,0,0,.8)
3. fz:2r + fw:700 + c:#fff + ta:c + tt:u + ls:3
```

### BT2: Viết CSS cho class `.navbar` chỉ bằng abbreviation
Yêu cầu: `display: flex`, `justify-content: space-between`, `align-items: center`, `padding: 15px 30px`, `background-color: #1a1a2e`, `position: sticky`, `top: 0`, `z-index: 100`

---

## 📝 TỔNG KẾT

| Category | Key abbreviations |
|---------|------------------|
| Box | `m`, `p`, `w`, `h`, `maw`, `mih` |
| Flex | `d:f`, `jc`, `ai`, `fxd`, `fw`, `g` |
| Typography | `fz`, `fw`, `ta`, `c`, `lh`, `td` |
| Visual | `bg`, `bgc`, `bdrs`, `bxsh`, `op` |
| Position | `pos`, `t`, `r`, `b`, `l`, `z` |

---

**Bài tiếp theo:** [04. Emmet Workflows](./04_workflows_tips.md) — Kết hợp Emmet vào quy trình làm việc thực tế.
