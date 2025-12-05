# 📦 Orders & Products Management System

Fullstack веб-приложение для управления заказами и продуктами с real-time обновлениями через WebSocket.

---

## ⚡ Возможности

- ✅ Аутентификация через session cookies (httpOnly, secure)
- ✅ JWT токены для авторизации (опционально Google OAuth)
- ✅ CRUD операции для заказов и продуктов
- ✅ Real-time обновления через WebSocket
- ✅ Загрузка изображений (Cloudinary / локально)
- ✅ Фильтрация по типу

---

## 🛠 Технологический стек

### Frontend
- **Next.js 16** - React фреймворк
- **React 19** - UI библиотека
- **TypeScript 5** - Типизация
- **Tailwind CSS 4** - Стилизация
- **Socket.io Client** - WebSocket

### Backend
- **Node.js 20** - Runtime
- **Express 5** - Web фреймворк
- **MongoDB 7** - База данных
- **Mongoose** - ODM
- **Socket.io** - WebSocket сервер

### DevOps
- **Docker & Docker Compose**

---

## 📋 Требования

- Ubuntu/Debian VPS
- Docker & Docker Compose
- Открытые порты: 3000, 3001
- Минимум 2GB RAM

---

## 🚀 Установка и запуск

### Требования
- Ubuntu/Debian VPS
- Root доступ
- Открытые порты: 22, 3000, 3001

---

### Полная инструкция по развертыванию
```bash
# 1. Подключаемся к серверу
ssh root@YOUR_SERVER_IP

# 2. Устанавливаем Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
rm get-docker.sh
docker --version

# 3. Устанавливаем Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version

# 4. Клонируем проект
git clone https://github.com/KostenkoAndrey/orders-products-app.git
cd orders-products-app

# 5. Настраиваем переменные окружения
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# Редактируем .env (замените YOUR_SERVER_IP и пароли)
nano .env
nano backend/.env
nano frontend/.env

# 6. Настраиваем Next.js конфигурацию (для работы с Cloudinary)
nano frontend/next.config.js
```

**⚠️ ВАЖНО: Если `frontend/next.config.js` пустой или использует TypeScript синтаксис, замените содержимое на:**
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'res.cloudinary.com',
        port: '',
        pathname: '/**',
      },
    ],
  },
};

module.exports = nextConfig;
```

**Сохранить:** `CTRL + O`, `Enter`, `CTRL + X`
```bash
# 7. Открываем порты
sudo ufw allow 22
sudo ufw allow 3000
sudo ufw allow 3001
sudo ufw enable

# 8. Запускаем приложение (5-10 минут)
docker-compose up -d --build

# 9. Проверяем статус
docker-compose ps

# 10. Смотрим логи (опционально)
docker-compose logs -f
```

### Конфигурация .env файлов

**`.env`:**
```bash
VPS_IP=YOUR_SERVER_IP
MONGO_ROOT_PASSWORD=YOUR_SECURE_PASSWORD
MONGO_DATABASE=ordersproducts
```

**`backend/.env`:**
```bash
APP_DOMAIN=http://YOUR_SERVER_IP:3001
PORT=3000

MONGODB_USER=admin
MONGODB_PASSWORD=YOUR_SECURE_PASSWORD
MONGODB_URL=mongodb://admin:YOUR_SECURE_PASSWORD@mongo:27017/ordersproducts
MONGODB_DB=ordersproducts

CLOUDINARY_NAME=your_name
CLOUDINARY_API_KEY=your_key
CLOUDINARY_API_SECRET=your_secret
ENABLE_CLOUDINARY=true
```

**`frontend/.env`:**
```bash
NEXT_PUBLIC_API_URL=http://YOUR_SERVER_IP:3000
NODE_ENV=production
PORT=3001
```

### Доступ к приложению

- 🌐 Frontend: `http://YOUR_SERVER_IP:3001`
- 🔌 Backend API: `http://YOUR_SERVER_IP:3000`

### Полезные команды
```bash
# Просмотр логов
docker-compose logs -f

# Перезапуск
docker-compose restart

# Остановка
docker-compose down

# Обновление после изменений
git pull
docker-compose up -d --build
```

🎉 **Готово! Приложение запущено!**