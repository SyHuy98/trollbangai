# 🎮 TRANG WEB TROLL BẠN GÁI - HƯỚNG DẪN DEPLOY

## 📦 CÁC FILE CẦN THIẾT

Đảm bảo bạn có các file sau trong thư mục:
```
troll-ban-gai/
├── index.html          (file chính)
├── meme1.png          (như thế là khum đc zòi)
├── meme2.png          (9,5 điểm)
├── meme3.png          (Hông bé ơi!!)
├── meme4.png          (Đùa tí / Làm gì căng)
└── meme5.png          (ĐẠI CA! XIN HÃY BỚT GIẬN)
```

## 🚀 CÁCH DEPLOY LÊN GITHUB PAGES

### Bước 1: Tạo Repository trên GitHub

1. Đăng nhập vào GitHub (https://github.com)
2. Click nút **"New"** hoặc **"+"** góc trên bên phải → **"New repository"**
3. Đặt tên repository: `troll-ban-gai` (hoặc tên bạn muốn)
4. Chọn **Public** 
5. **KHÔNG** tick vào "Add a README file"
6. Click **"Create repository"**

### Bước 2: Đổi tên các file meme

Đổi tên 5 file ảnh bạn có thành:
- Ảnh 1 (như thế là khum đc zòi) → `meme1.png`
- Ảnh 2 (9,5 điểm) → `meme2.png`
- Ảnh 3 (Hông bé ơi!!) → `meme3.png`
- Ảnh 4 (Đùa tí / Làm gì căng) → `meme4.png`
- Ảnh 5 (ĐẠI CA!) → `meme5.png`

### Bước 3: Upload file lên GitHub

#### Cách 1: Upload trực tiếp trên web (DỄ NHẤT)

1. Vào repository vừa tạo
2. Click **"uploading an existing file"** 
3. Kéo thả tất cả file vào (index.html + 5 file meme)
4. Kéo xuống dưới, gõ commit message: "Add troll website"
5. Click **"Commit changes"**

#### Cách 2: Dùng Git (nếu bạn biết dùng)

```bash
# Tạo thư mục và chuyển vào
mkdir troll-ban-gai
cd troll-ban-gai

# Khởi tạo git
git init

# Copy file index.html và các meme vào đây

# Thêm file
git add .
git commit -m "Add troll website"

# Link với GitHub (thay YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/troll-ban-gai.git
git branch -M main
git push -u origin main
```

### Bước 4: Bật GitHub Pages

1. Vào repository của bạn
2. Click tab **"Settings"** 
3. Kéo xuống phần **"Pages"** (menu bên trái)
4. Tại **"Source"**, chọn **"main"** branch
5. Click **"Save"**
6. Đợi 1-2 phút, refresh lại trang
7. Sẽ có thông báo: **"Your site is published at: https://YOUR_USERNAME.github.io/troll-ban-gai/"**

### Bước 5: Gửi link cho bạn gái 😈

Link sẽ có dạng:
```
https://YOUR_USERNAME.github.io/troll-ban-gai/
```

## 🎯 CHIẾN THUẬT GỬI LINK

### Cách 1: Ngây thơ
"Em ơi, anh làm cái web nhỏ để hỏi em mấy câu. Em vào giúp anh nhé 🥺"

### Cách 2: Bí ẩn  
"Em thử vào link này xem, có điều gì đó em cần biết ❤️"

### Cách 3: Thẳng thắn
"Em vào đây trả lời cho anh mấy câu hỏi nha 😘"

## ⚠️ LƯU Ý QUAN TRỌNG

1. **Đảm bảo tên file meme đúng** (meme1.png, meme2.png, v.v.)
2. **File ảnh phải là PNG hoặc JPG**
3. **Repository phải để PUBLIC** thì mới dùng GitHub Pages được
4. Nếu muốn đổi tên repo sau này, vào Settings → đổi Repository name

## 🔧 NÂNG CAO: TÙY CHỈNH THÊM

### Thay đổi câu hỏi
Mở file `index.html`, tìm đoạn:
```javascript
const questions = [
    { text: "Em có yêu anh không? 💕", meme: null },
    // Thêm hoặc sửa câu hỏi ở đây
];
```

### Thay đổi màu nền
Tìm đoạn:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```
Đổi mã màu theo ý muốn.

### Thêm nhạc nền
Thêm trước `</body>`:
```html
<audio autoplay loop>
    <source src="nhac-nen.mp3" type="audio/mp3">
</audio>
```

## 🆘 TROUBLESHOOTING

### Trang không hiển thị ảnh?
- Kiểm tra tên file meme có đúng không
- Đảm bảo đã upload đủ 5 ảnh meme

### Trang không mở được?
- Đợi 2-3 phút sau khi enable GitHub Pages
- Clear cache trình duyệt (Ctrl + F5)
- Kiểm tra link có đúng không

### Button "Không" không chạy?
- Thử trên desktop, trên mobile có thể khác
- Refresh lại trang

## 📱 TEST TRƯỚC KHI GỬI

1. Mở trang trên điện thoại
2. Thử click button "Không" xem có chạy không
3. Thử chạy hết 5 câu hỏi
4. Kiểm tra tất cả meme có hiện đúng không

## 💡 MẸO HAY

- Gửi link vào buổi tối khi bạn gái đang rảnh
- Đừng spoil trước kẻo mất vui
- Chuẩn bị sẵn lời xin lỗi sau khi cô ấy "phát hiện" 😂
- Nhớ screenshot phản ứng của cô ấy!

---

**Chúc bạn troll thành công! 🎮😈**

*Lưu ý: Đùa vừa thôi, đừng làm bạn gái giận thật nhé!*
