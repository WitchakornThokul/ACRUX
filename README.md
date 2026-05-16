# 🐄 SMART COW TRACKER

**Smart Cow Tracker** คือแอปพลิเคชัน React Native ยุคใหม่สำหรับการจัดการฟาร์มวัว ออกแบบมาเพื่อช่วยเกษตรกรจัดการข้อมูลวัว ประวัติการรักษ, แผนการสัตวแพทย์, และทีมผู้ช่วย อย่างมีประสิทธิภาพ

---

## ✨ ฟีเจอร์หลัก

### 🎯 การจัดการวัว
- ✅ เพิ่ม/แก้ไข/ลบข้อมูลวัวในฟาร์ม
- ✅ ติดตามประวัติการรักษามราคะของแต่ละตัว
- ✅ ดูรายละเอียดของแต่ละสัตว์ (อายุ, น้ำหนัก, สายพันธุ์)
- ✅ ประวัติการรักษาและแนวทางการดูแล

### 📊 แดชบอร์ด และการวิเคราะห์
- 📈 ดูสถิติฟาร์มแบบเรียลไทม์
- 🗺️ แผนภาพรวมของฟาร์มพร้อมสถานะวัว
- 📋 ประวัติการรักษาทั้งหมด

### 👨‍⚕️ การจัดการสัตวแพทย์
- 📅 ตั้งแผนการตรวจสุขภาพและการรักษา
- ⏰ เตือนข้อมูลการนัดหมายที่กำลังมาถึง

### 👥 ระบบการจัดการผู้ช่วย (Assistant)
- 🔐 เพิ่มและจัดการผู้ช่วยในฟาร์ม
- 🔑 ระบบรหัสผ่านที่ปลอดภัย
- 📲 แต่ละผู้ช่วยมีสิทธิ์การเข้าถึงของตนเอง

### 🔒 ระบบความปลอดภัย
- 🔐 การเข้าสู่ระบบที่ปลอดภัยด้วย Email/Password
- 🔑 การเข้ารหัสข้อมูลที่ไวต่อต่อ
- 👤 ระบบ Profile Management

---

## 🛠️ Tech Stack

| เทคโนโลยี | เวอร์ชัน | ลักษณะ |
|-----------|----------|---------|
| React Native | 0.72.10 | Framework หลัก |
| Expo | ~49.0.0 | Build tool |
| Firebase | ^9.22.2 | Backend & Database |
| React Navigation | ^6.x | Navigation system |
| Async Storage | ^1.18.2 | Local storage |

---

## 📱 หน้าจอหลัก

```
HomeScreen
├── LoginScreen / RegistrationScreen
├── MainScreen (Navigation Hub)
│   ├── DashboardScreen 📊
│   ├── CowManagementScreen 🐄
│   │   ├── AddCowScreen ➕
│   │   ├── EditCowScreen ✎️
│   │   └── CowDetailHistoryScreen 📋
│   ├── BreedManagementScreen 🔬
│   ├── FarmOverviewScreen 🗺️
│   ├── AllCowHistoryScreen 📜
│   ├── AppointmentScreen 📅
│   ├── AssistantManagementScreen 👥
│   │   ├── AddAssistantScreen ➕
│   │   └── ChangeAssistantPasswordScreen 🔑
│   ├── EditProfileScreen 👤
│   └── ChangePasswordScreen 🔐
```

---

## 🚀 เริ่มต้นใช้งาน

### ✅ ความต้องการเบื้องต้น
- Node.js >= 14
- npm หรือ yarn
- Expo CLI
- Android Studio หรือ Xcode (สำหรับการทดสอบบนอุปกรณ์จริง)

### 📦 การติดตั้ง

1. **Clone repository**
   ```bash
   git clone https://github.com/WitchakornThokul/ACRUX.git
   cd ACRUX
   ```

2. **ติดตั้ง dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **ตั้งค่า Firebase**
   - สร้าง Firebase project ที่ [firebase.google.com](https://firebase.google.com)
   - อัปเดทไฟล์ `src/config/firebase.js` ด้วย config ของคุณ

4. **เรียกใช้แอปพลิเคชัน**
   ```bash
   npm start
   # for Android
   npm run android
   # for iOS
   npm run ios
   # for Web
   npm run web
   ```

---

## 📋 Structure

```
ACRUX/
├── src/
│   ├── config/
│   │   └── firebase.js          # Firebase configuration
│   ├── contexts/
│   │   └── UserContext.js       # Global user context
│   ├── screens/                 # หน้าจอแอปพลิเคชัน
│   │   ├── AddAssistantScreen.js
│   │   ├── AddCowScreen.js
│   │   ├── LoginScreen.js
│   │   ├── DashboardScreen.js
│   │   └── ... (อื่นๆ)
│   ├── styles/                  # StyleSheets สำหรับหน้าจอ
│   │   ├── AddAssistantScreen.styles.js
│   │   ├── LoginScreen.styles.js
│   │   └── ... (อื่นๆ)
│   └── utils/
│       ├── defaultData.js       # ข้อมูลเริ่มต้น
│       └── logger.js            # Logging utility
├── app.json                     # Expo configuration
├── babel.config.js              # Babel configuration
├── metro.config.js              # Metro bundler configuration
├── firestore.rules              # Firebase security rules
└── package.json
```

---

## 🎯 การใช้งาน

### เข้าสู่ระบบ
1. ระบุ Email และรหัสผ่าน
2. หรือสมัครสมาชิกใหม่ (Signup)

### จัดการวัว
1. ไปที่ **Cow Management**
2. คลิก **เพิ่มวัวใหม่** เพื่อเพิ่มวัวลงในฟาร์ม
3. ดูและแก้ไขข้อมูลวัวได้ในหน้า Cow List

### ดูสถิติฟาร์ม
1. ไปที่ **Dashboard** เพื่อดูข้อมูลสรุป
2. ไปที่ **Farm Overview** เพื่อดูแผนภาพรวม

### จัดการผู้ช่วย
1. ไปที่ **Assistant Management**
2. เพิ่มผู้ช่วยใหม่และกำหนดรหัสผ่าน

---

## 🔐 Security Features

- ✅ Firebase Authentication
- ✅ Encrypted password storage
- ✅ Role-based access control
- ✅ Data validation
- ✅ Session management

---

## 📝 Firestore Rules

แอปพลิเคชันใช้ Firestore database ที่ได้รับการป้องกันด้วย **firestore.rules** เพื่อให้มั่นใจว่าเฉพาะผู้ใช้ที่ได้รับอนุญาตเท่านั้นที่สามารถเข้าถึงข้อมูลได้

---

## 🤝 การมีส่วนร่วม

เรายินดีต้อนรับการมีส่วนร่วมจาก Developer ทั้งหมด! 

1. Fork the repository
2. สร้าง feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. เปิด Pull Request

---

## 📄 License

โปรเจคนี้ใช้ใบอนุญาต **MIT License** - ดูไฟล์ [LICENSE](LICENSE) สำหรับรายละเอียด

---

## 👤 Author

**Witchakorn Thokul**
- GitHub: [@WitchakornThokul](https://github.com/WitchakornThokul)
- Email: witchakorn.thokul@email.com

---

## 📞 Support

หากมีคำถามหรือพบปัญหา กรุณา:
- เปิด [Issue](https://github.com/WitchakornThokul/ACRUX/issues)
- ทำการติดต่อทางอีเมล
- ดูที่ [Discussion](https://github.com/WitchakornThokul/ACRUX/discussions)

---

## 🙏 ขอบคุณ

ขอบคุณ Expo, React Native, และ Firebase ที่ทำให้โปรเจคนี้เป็นไปได้!

---

**⭐ ถ้าชอบโปรเจคนี้ โปรดให้ Star แล้ว! 🌟**
