# Sidebar Navigation Project

โปรเจกต์เว็บไซต์ที่มีเมนูด้านข้าง (Sidebar) พร้อมฟังก์ชันพับเก็บและเปิดได้

## คุณสมบัติ

- ✨ Sidebar ที่สามารถพับเก็บและขยายได้
- 📱 Responsive Design
- 🎯 เมนูย่อย (Sub-menu) แบบดรอปดาวน์
- 🎨 ไอคอน SVG ที่สวยงาม
- 🔄 Smooth animations และ transitions

## โครงสร้างไฟล์

```
Sidebar/
├── index.html          # หน้าหลัก (Home)
├── dashboard.html      # หน้าแดชบอร์ด
├── profile.html        # หน้าโปรไฟล์
├── project_ideas.html  # หน้าไอเดียโปรเจกต์
├── style.css           # ไฟล์สไตล์หลัก
├── app.js              # JavaScript สำหรับฟังก์ชัน sidebar
├── icons/              # โฟลเดอร์เก็บไอคอน
└── README.md           # ไฟล์นี้
```

## การติดตั้งและใช้งาน

1. **Clone หรือ Download โปรเจกต์**
   ```bash
   git clone https://github.com/K-Khe/Sidebar.git
   cd Sidebar
   ```

2. **เปิดไฟล์ index.html ในเบราว์เซอร์**
   - ดับเบิลคลิกที่ไฟล์ `index.html`
   - หรือคลิกขวาและเลือก "Open with" เบราว์เซอร์ที่ต้องการ

3. **ไม่ต้องติดตั้งอะไรเพิ่มเติม**
   - โปรเจกต์นี้ใช้ HTML, CSS, และ JavaScript ธรรมดา
   - ไม่ต้องใช้ frameworks หรือ dependencies เพิ่มเติม

## ฟังก์ชันหลัก

### 1. Toggle Sidebar
```javascript
toggleSidebar()
```
- ใช้สำหรับพับและขยาย sidebar
- กดปุ่มด้านบนซ้ายเพื่อใช้งาน

### 2. Toggle Sub-Menu
```javascript
toggleSubMenu(button)
```
- ใช้สำหรับเปิด-ปิดเมนูย่อย
- รองรับการมีเมนูย่อยหลายตัว

### 3. Close All Sub-Menus
```javascript
closeAllSubMenus()
```
- ปิดเมนูย่อยทั้งหมดพร้อมกัน
- ถูกเรียกใช้อัตโนมัติเมื่อพับ sidebar

## หน้าต่างๆ ในโปรเจกต์

| หน้า | คำอธิบาย |
|------|----------|
| `index.html` | หน้าแรกของเว็บไซต์ |
| `dashboard.html` | แดชบอร์ดสำหรับดูข้อมูลภาพรวม |
| `profile.html` | หน้าโปรไฟล์ผู้ใช้ |
| `project_ideas.html` | หน้าสำหรับจัดการไอเดียโปรเจกต์ |

## การปรับแต่ง

### เปลี่ยนสี
แก้ไขในไฟล์ `style.css`:
```css
/* ปรับสีหลักของ sidebar */
#sidebar {
  background-color: #yourcolor;
}
```

### เพิ่มเมนูใหม่
เพิ่มใน `index.html` (และหน้าอื่นๆ):
```html
<li>
  <a href="your-page.html">
    <svg><!-- ไอคอน --></svg>
    <span>Your Menu</span>
  </a>
</li>
```

### เพิ่ม Sub-Menu
```html
<li>
  <button onclick=toggleSubMenu(this) class="dropdown-btn">
    <svg><!-- ไอคอน --></svg>
    <span>Menu Name</span>
    <svg><!-- ลูกศรลง --></svg>
  </button>
  <ul class="sub-menu">
    <div>
      <li><a href="#">Sub Item 1</a></li>
      <li><a href="#">Sub Item 2</a></li>
    </div>
  </ul>
</li>
```

## เทคโนโลยีที่ใช้

- **HTML5** - โครงสร้างหน้าเว็บ
- **CSS3** - การจัดรูปแบบและ animations
- **Vanilla JavaScript** - ฟังก์ชันการทำงาน
- **SVG Icons** - ไอคอนจาก Material Design

## เบราว์เซอร์ที่รองรับ

- ✅ Google Chrome (แนะนำ)
- ✅ Firefox
- ✅ Microsoft Edge
- ✅ Safari
- ✅ Opera

## การพัฒนาต่อ

แนวคิดสำหรับการพัฒนาเพิ่มเติม:
- [ ] เพิ่ม dark/light mode
- [ ] บันทึกสถานะ sidebar ใน localStorage
- [ ] เพิ่ม responsive design สำหรับมือถือ
- [ ] เพิ่ม keyboard shortcuts
- [ ] เพิ่ม search functionality

## License

โปรเจกต์นี้เป็น open source สามารถนำไปใช้และแก้ไขได้อย่างอิสระ

## ติดต่อ

หากมีคำถามหรือข้อเสนอแนะ สามารถติดต่อได้ที่:
- GitHub: [K-Khe](https://github.com/K-Khe)
- Email: [Your Email]

---

⭐ ถ้าชอบโปรเจกต์นี้ อย่าลืมกด Star ด้วยนะครับ/ค่ะ!
