# ⚔️ Han Chess — Dark Fantasy 3D Action Chess

เกมหมากรุกฝรั่งแนว **Dark Fantasy** (**The Radiant Order** ฝ่ายขาว vs **The Obsidian Legion** ฝ่ายดำ) สร้างเป็นเว็บเกม HTML แบบจบในตัว รองรับทั้ง **มุมมอง 3D พร้อมท่าโจมตี (Capture Action VFX)** และ **มุมมอง 2D** เล่นได้ทั้ง 2 คน หรือแข่งกับบอท AI ปรับระดับความยากได้ 4 ระดับ

![The Radiant Order vs The Obsidian Legion](assets/chess_factions_faceoff.jpg)

---

## 🎮 ฟีเจอร์หลัก (Features)

- **3D Action Arena (`index.html`):**
  - กระดาน 3D แท่นหิน-ทองมีมิติความหนา พร้อมตัวหมากยืนตั้งตรงบนฐานกลม (Pedestal)
  - ปรับมุมกล้อง **Tilt (ก้ม/เงย)**, **Orbit (หมุนซ้าย/ขวา)** และสลับโหมด `3D เฉียง`, `3D สูง`, `2D บน` ได้ทันที
  - **Capture Action VFX เฉพาะตัว:** ท่าโจมตีตอนกินศัตรูแยกตามตำแหน่ง (King กระโดดฟันคลื่นดาบ, Queen หมุนฟาด 360°, Knight กระโจนโค้งกลางอากาศ, Rook พุ่งชนคลื่นกระแทก, Bishop ยิงลำแสงเวท/เพลิงคำสาป) พร้อมเอฟเฟกต์แตกเป็นชิ้นส่วน กล้องสั่น และเสียงปะทะสังเคราะห์
- **2D Classic & Fantasy Arena (`chess-2d.html`):**
  - กระดาน 2D สัดส่วนสมดุล เปลี่ยนธีมกระดานได้ 3 แบบ (`Obsidian & Gold`, `Royal Marble`, `Classic Wood`) และสลับตัวหมาก Dark Fantasy / Classic ได้
- **2 โหมดการเล่น:**
  - **1 คน vs บอท AI:** ปรับความยากได้ 4 ระดับ (`ง่าย Novice`, `ปานกลาง Knight`, `ยาก Warlord`, `โหดสุด Overlord`) ใช้ Alpha-Beta Pruning + Piece-Square Tables เลือกเล่นฝั่งขาวหรือฝั่งดำได้
  - **เล่น 2 คน (Local Pass & Play):** รองรับตัวเลือกสลับมุมกระดานอัตโนมัติ
- **กติกาหมากรุกสากลครบถ้วน:** Castling, En Passant, Pawn Promotion Modal, Check / Checkmate / Stalemate, กฎ 50 ตาเดิน, ซ้ำตำแหน่ง 3 ครั้ง, ปุ่มใบ้ตาเดิน (Hint), ย้อนกลับ (Undo), แถบวัดความได้เปรียบ (Evaluation Bar) และประวัติการเดินแบบ SAN

---

## 🚀 วิธีเปิดเล่น (How to Play)

1. โคลนหรือดาวน์โหลดโปรเจกต์นี้
2. เปิดไฟล์ [`index.html`](index.html) (เวอร์ชัน 3D Action) หรือ [`chess-2d.html`](chess-2d.html) (เวอร์ชัน 2D) ด้วยเว็บเบราว์เซอร์ได้ทันที
3. หรือเปิด **GitHub Pages** (`Settings > Pages > Branch: main / root`) เพื่อเล่นและแชร์ลิงก์ออนไลน์ได้เลย

---

## 🎨 Concept Art & 3D Model Design Guide

ดูรายละเอียดดีไซน์ตัวละครทั้ง 2 ฝั่ง สัดส่วนสำหรับปั้น 3D Model ดีไซน์กระดาน ฉากสนามประลอง และท่าโจมตีทั้งหมดได้ที่ **[DESIGN_GUIDE.md](DESIGN_GUIDE.md)**

| ฝ่ายขาว: The Radiant Order | ฝ่ายดำ: The Obsidian Legion |
| :---: | :---: |
| ![White Faction](assets/white_faction_lineup.jpg) | ![Black Faction](assets/black_faction_lineup.jpg) |

| ดีไซน์กระดาน (Chessboard) | สนามประลอง (Arena) |
| :---: | :---: |
| ![Chessboard Design](assets/dark_fantasy_chessboard_design.jpg) | ![Arena Scene](assets/dark_fantasy_arena_scene.jpg) |

---

## 📱 App Icon, Splash Screen & PWA Manifest

โปรเจกต์รองรับการติดตั้งเป็น **PWA (Progressive Web App)** บนมือถือ (iOS / Android) และเดสก์ท็อปผ่าน [`manifest.webmanifest`](manifest.webmanifest) และ [`sw.js`](sw.js)

| App Icon (1024×1024) | App Splash / Store Banner (1280×720) |
| :---: | :---: |
| <img src="assets/app_icon_1024.png" width="220" alt="Han Chess App Icon" /> | ![Han Chess Splash](assets/app_splash_banner.jpg) |
