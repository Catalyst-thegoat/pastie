# 📝 Pastie - Code Snippet Sharing

**Share code instantly with syntax highlighting**

---

## ✨ Features

- 🔥 **Syntax Highlighting** - 20+ languages supported
- ⏱️ **Expiration Options** - 1 hour, 1 day, 1 week, or never
- 📊 **View Statistics** - Track how many times your pastes are viewed
- 🎨 **Dark Theme** - Easy on the eyes
- 🔗 **Short URLs** - Easy to share
- 📋 **One-Click Copy** - Copy code with a single click

---

## 🚀 Quick Start

```bash
cd pastie
npm install
npm start
```

Open: http://localhost:3020

---

## 🛠️ Tech Stack

- **Node.js** - Backend runtime
- **Express** - Web framework
- **SQLite** - Database (better-sqlite3)
- **Highlight.js** - Syntax highlighting
- **Vanilla JS** - Frontend (no frameworks)

---

## 📁 Project Structure

```
pastie/
├── server.js         # Express server + API
├── public/
│   ├── index.html   # Main page (create pastes)
│   └── view.html    # Paste viewer
├── package.json
└── pastie.db       # SQLite database
```

---

## 🌐 Supported Languages

| Category | Languages |
|----------|-----------|
| **Web** | JavaScript, TypeScript, HTML, CSS, JSON |
| **Backend** | Python, Java, Go, Ruby, PHP, Rust, Swift |
| **Systems** | C, C++, C#, Bash, PowerShell |
| **Data** | SQL, YAML, XML, Markdown |

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/pastes` | Create a new paste |
| GET | `/api/pastes/:id` | Get paste by ID |
| GET | `/api/pastes` | List recent pastes |
| GET | `/api/pastes/:id/raw` | Get raw content |
| DELETE | `/api/pastes/:id` | Delete a paste |
| GET | `/api/stats` | Get statistics |

---

## 📄 License

MIT

---

**Share code instantly!** 🚀
