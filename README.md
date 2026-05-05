# 🚀 MYC - Intelligent AI Chat Platform

## 📚 Languages / Langues / اللغات / Lingue / 语言

- [🇬🇧 English](#english)
- [🇫🇷 Français](#français)
- [🇸🇦 العربية](#العربية)
- [🇮🇹 Italiano](#italiano)
- [🇨🇳 中文](#中文)

---

## 🇬🇧 English

### Overview
MYC is a modern, full-stack AI chat platform built with Next.js and FastAPI. It features a beautiful UI inspired by Vercel and Linear, with support for 5 languages including RTL layout for Arabic.

### Features
✨ **Modern SaaS Dashboard** - Clean, minimal design with smooth animations  
💬 **ChatGPT-like Interface** - Intelligent chat with streaming effects  
🌍 **Multi-Language Support** - English, French, Arabic (RTL), Italian, Chinese  
🎨 **Light/Dark Mode** - Seamless theme switching  
📊 **Analytics Dashboard** - Real-time statistics and charts  
⚡ **Real-time UX** - No page reloads, smooth transitions  
🔐 **Secure Backend** - Input validation with Pydantic  

### Tech Stack
**Frontend:**
- Next.js 14 (App Router)
- React 18
- TailwindCSS
- Zustand (State Management)
- i18next (Multi-language)
- Framer Motion (Animations)
- Recharts (Charts)

**Backend:**
- FastAPI
- Python 3.8+
- SQLite
- Pydantic (Validation)

### Quick Start

#### Prerequisites
- Node.js 18+ and npm
- Python 3.8+
- Git

#### Installation & Running

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```
The frontend will be available at `http://localhost:3000`

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```
The backend will be available at `http://localhost:8000`

### File Structure

```
/
├── frontend/
│   ├── app/
│   │   ├── layout.js
│   │   ├── page.js (Dashboard)
│   │   ├── chat/page.js
│   │   ├── history/page.js
│   │   └── settings/page.js
│   ├── components/
│   │   ├── Sidebar.jsx
│   │   ├── ChatWindow.jsx
│   │   ├── MessageBubble.jsx
│   │   ├── LanguageSelector.jsx
│   │   ├── ThemeToggle.jsx
│   │   └── StatsCards.jsx
│   ├── lib/
│   │   ├── i18n.js
│   │   └── mycClient.js
│   ├── store/
│   │   └── useStore.js
│   ├── locales/ (5 languages)
│   ├── package.json
│   └── global.css
│
├── backend/
│   ├── main.py
│   ├── config.py
│   ├── routers/
│   │   ├── chat.py
│   │   └── history.py
│   ├── services/
│   │   └── myc_service.py
│   ├── models/
│   │   └── conversation.py
│   └── requirements.txt
│
├── .env.example
└── README.md
```

### API Endpoints

#### POST /api/chat
Send a message to the AI

**Request:**
```json
{
  "message": "Hello, how are you?",
  "language": "en"
}
```

**Response:**
```json
{
  "reply": "I'm doing great! How can I help you today?",
  "confidence": 0.95,
  "tokens_used": 120,
  "timestamp": "2024-01-01T12:00:00"
}
```

#### GET /api/history
Retrieve conversation history

#### POST /api/settings
Save user settings (language, theme, notifications)

### Configuration

Create a `.env` file in the root directory (copy from `.env.example`):

```env
DATABASE_URL=sqlite:///./myc.db
API_HOST=0.0.0.0
API_PORT=8000
DEBUG=True
CORS_ORIGINS=http://localhost:3000,http://localhost:8000
```

### Pages

- **Dashboard** (`/`) - Overview with statistics and charts
- **Chat** (`/chat`) - Main chat interface
- **History** (`/history`) - Conversation history
- **Settings** (`/settings`) - User preferences

### Language Support

Supported languages:
- English (en)
- Français (fr)
- العربية (ar) - Full RTL support
- Italiano (it)
- 中文 (zh)

Language preference is saved in localStorage and persists across sessions.

### Troubleshooting

**Frontend not connecting to backend?**
- Ensure backend is running on port 8000
- Check `NEXT_PUBLIC_API_URL` in `.env.local`
- Check CORS settings in backend config

**Missing dependencies?**
```bash
# Frontend
npm install

# Backend
pip install -r requirements.txt
```

**Port already in use?**
- Frontend: Change port in `npm run dev`
- Backend: Change API_PORT in `.env`

### Performance

- Response time < 2 seconds
- Smooth 60fps animations
- Optimized bundle size
- Lazy loading components
- Efficient state management

---

## 🇫🇷 Français

### Aperçu
MYC est une plateforme de chat IA moderne et complète construite avec Next.js et FastAPI. Elle offre une interface magnifique inspirée par Vercel et Linear, avec support pour 5 langues incluant la mise en page RTL pour l'arabe.

### Caractéristiques
✨ **Tableau de Bord SaaS Moderne** - Design propre et minimal avec animations fluides  
💬 **Interface de Type ChatGPT** - Chat intelligent avec effets de streaming  
🌍 **Support Multilingue** - Anglais, Français, Arabe (RTL), Italien, Chinois  
🎨 **Mode Clair/Sombre** - Changement de thème fluide  
📊 **Tableau de Bord Analytique** - Statistiques et graphiques en temps réel  
⚡ **Expérience en Temps Réel** - Pas de rechargement de page, transitions fluides  
🔐 **Backend Sécurisé** - Validation d'entrée avec Pydantic  

### Installation Rapide

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### Points Clés

- **Performance**: Temps de réponse < 2 secondes
- **Compatibilité**: Entièrement réactif (mobile + bureau)
- **Langue**: Détection automatique du navigateur
- **Persistent**: Les préférences sauvegardées dans localStorage
- **Sécurité**: Validation CORS et Pydantic

---

## 🇸🇦 العربية

### نظرة عامة
MYC هي منصة دردشة ذكية حديثة وكاملة مبنية باستخدام Next.js و FastAPI. تتميز بواجهة جميلة مستوحاة من Vercel و Linear، مع دعم 5 لغات بما في ذلك تخطيط RTL كامل للعربية.

### المميزات
✨ **لوحة تحكم SaaS حديثة** - تصميم نظيف وبسيط مع رسوم متحركة سلسة  
💬 **واجهة تشبه ChatGPT** - دردشة ذكية مع تأثيرات البث  
🌍 **دعم متعدد اللغات** - الإنجليزية والفرنسية والعربية (RTL) والإيطالية والصينية  
🎨 **الوضع الفاتح/الداكن** - تبديل سلس للموضوع  
📊 **لوحة تحكم التحليلات** - الإحصائيات والرسوم البيانية في الوقت الفعلي  
⚡ **تجربة في الوقت الفعلي** - بدون إعادة تحميل الصفحة، انتقالات سلسة  
🔐 **خادم آمن** - التحقق من الإدخال باستخدام Pydantic  

### البدء السريع

**الواجهة الأمامية:**
```bash
cd frontend
npm install
npm run dev
```

**الخادم:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### ملاحظات مهمة

- **دعم RTL كامل** للغة العربية
- **الكشف التلقائي** للغة المتصفح
- **الحفاظ على التفضيلات** في localStorage
- **وقت الاستجابة** أقل من ثانيتين

---

## 🇮🇹 Italiano

### Panoramica
MYC è una moderna piattaforma di chat IA full-stack costruita con Next.js e FastAPI. Presenta un'interfaccia bellissima ispirata da Vercel e Linear, con supporto per 5 lingue incluso il layout RTL per l'arabo.

### Caratteristiche
✨ **Dashboard SaaS Moderno** - Design pulito e minimalista con animazioni fluide  
💬 **Interfaccia Simile a ChatGPT** - Chat intelligente con effetti di streaming  
🌍 **Supporto Multilingue** - Inglese, Francese, Arabo (RTL), Italiano, Cinese  
🎨 **Modalità Chiara/Scura** - Cambio tema senza soluzione di continuità  
📊 **Dashboard Analitico** - Statistiche e grafici in tempo reale  
⚡ **UX in Tempo Reale** - Nessun ricaricamento della pagina, transizioni fluide  
🔐 **Backend Sicuro** - Convalida dell'input con Pydantic  

### Avvio Veloce

**Frontend:**
```bash
cd frontend
npm install
npm run dev
```

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### Punti Chiave

- **Performance**: Tempo di risposta < 2 secondi
- **Responsive**: Completamente adatto a mobile e desktop
- **Lingue**: Rilevamento automatico del browser
- **Persistenza**: Preferenze salvate in localStorage
- **Sicurezza**: Convalida CORS e Pydantic

---

## 🇨🇳 中文

### 概述
MYC 是一个用 Next.js 和 FastAPI 构建的现代全栈 AI 聊天平台。它具有受 Vercel 和 Linear 启发的漂亮界面，支持 5 种语言，包括阿拉伯语的完整 RTL 布局。

### 特征
✨ **现代 SaaS 仪表板** - 干净的极简设计，具有流畅的动画  
💬 **类似 ChatGPT 的界面** - 智能聊天，具有流媒体效果  
🌍 **多语言支持** - 英文、法文、阿拉伯文（RTL）、意大利文、中文  
🎨 **浅色/深色模式** - 无缝主题切换  
📊 **分析仪表板** - 实时统计和图表  
⚡ **实时 UX** - 无页面重载，流畅过渡  
🔐 **安全后端** - 使用 Pydantic 进行输入验证  

### 快速开始

**前端:**
```bash
cd frontend
npm install
npm run dev
```

**后端:**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload
```

### 关键点

- **性能**: 响应时间 < 2 秒
- **响应式**: 完全适配移动和桌面
- **语言**: 自动浏览器语言检测
- **持久化**: 在 localStorage 中保存偏好设置
- **安全**: CORS 和 Pydantic 验证

---

## 🤝 Contributing

Contributions are welcome! Feel free to submit issues and pull requests.

## 📝 License

MIT License - feel free to use this project for personal or commercial purposes.

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Made with ❤️ for the AI community**
#   M Y C - B e a u t y - I n n o v a t i o n - C a r t o g r a p h i e - g - n - r a l e - d e s - p r o c e s s u s  
 