# 🚀 نظام إدارة المشاريع – بيزنس جيت

## ⚡ تشغيل محلي (على جهازك)

### المتطلب الوحيد: Docker Desktop
1. حمّل Docker Desktop من: https://www.docker.com/products/docker-desktop/
2. شغّله وانتظر حتى تظهر الأيقونة خضراء

### تشغيل المشروع
```bash
docker compose up -d
```

### فتح التطبيق
- الرابط: http://localhost:3000
- اسم المستخدم: `admin`
- كلمة المرور: `admin123`

### إيقاف المشروع
```bash
docker compose down
```

---

## ☁️ نشر على Railway (الإنترنت)

### المتغيرات المطلوبة في Railway Dashboard:
| المتغيّر | القيمة |
|---------|--------|
| `JWT_SECRET` | أي نص سري طويل |
| `JWT_EXPIRES_IN` | `7d` |
| `NODE_ENV` | `production` |

> ملاحظة: `DATABASE_URL` تُضاف تلقائياً عند إضافة PostgreSQL service

---

## 📁 هيكل المشروع

```
projectmanager/
├── server/          ← Backend (Node.js + Express)
│   ├── schema.sql   ← قاعدة البيانات
│   └── src/         ← الكود
├── client/          ← Frontend (React)
│   └── src/         ← الكود
├── docker-compose.yml
└── railway.json
```

---

## 🔐 بيانات الدخول الافتراضية
- **المستخدم:** admin
- **كلمة المرور:** admin123
- **غيّرها فوراً من الإعدادات بعد أول دخول**
