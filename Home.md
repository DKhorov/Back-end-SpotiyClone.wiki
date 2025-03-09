# 🎵 Wiki проекта Back-end-SpotiyClone

<div align="center">
  
  ![SpotifyClone Logo](https://i.imgur.com/XYZ123.png)
  
  [![GitHub license](https://img.shields.io/github/license/scrollDynasty/Back-end-SpotiyClone?style=flat-square)](LICENSE)
  [![GitHub stars](https://img.shields.io/github/stars/scrollDynasty/Back-end-SpotiyClone?style=flat-square)](https://github.com/scrollDynasty/Back-end-SpotiyClone/stargazers)
  [![GitHub forks](https://img.shields.io/github/forks/scrollDynasty/Back-end-SpotiyClone?style=flat-square)](https://github.com/scrollDynasty/Back-end-SpotiyClone/network)
  [![GitHub issues](https://img.shields.io/github/issues/scrollDynasty/Back-end-SpotiyClone?style=flat-square)](https://github.com/scrollDynasty/Back-end-SpotiyClone/issues)
  [![Version](https://img.shields.io/badge/Version-4.2-green?style=flat-square)](https://github.com/scrollDynasty/Back-end-SpotiyClone)
  
  **Современный бэкенд для музыкального стриминг-сервиса**
</div>

## 👋 Добро пожаловать в Wiki проекта Back-end-SpotiyClone!

Это руководство содержит всю необходимую информацию для разработчиков, которые хотят присоединиться к проекту или использовать его в своих целях. Наша цель — создать мощный, безопасный и масштабируемый бэкенд для музыкального стриминг-сервиса.

## 📑 Содержание

<div align="center">
  
| 📚 Раздел | 📝 Описание |
|---------|------------|
| [🔍 Обзор проекта](#-обзор-проекта) | Общая информация о проекте |
| [🚀 Начало работы](#-начало-работы) | Инструкции по установке и запуску |
| [🏗️ Архитектура](#-архитектура) | Структура и компоненты проекта |
| [📘 API Документация](#-api-документация) | Описание доступных эндпоинтов |
| [⚙️ Функциональность](#-функциональность) | Основные возможности проекта |
| [🤝 Руководство по внесению вклада](#-руководство-по-внесению-вклада) | Как помочь в развитии проекта |
| [❓ Часто задаваемые вопросы](#-часто-задаваемые-вопросы) | Ответы на популярные вопросы |

</div>

---

## 🔍 Обзор проекта

<div align="center">
  <img src="https://i.imgur.com/YourArchitectureDiagram.png" alt="Архитектура проекта" width="600">
</div>

Back-end-SpotiyClone — это серверная часть проекта по созданию клона Spotify. Проект разработан с использованием современного стека технологий Node.js и Express.js и предоставляет полноценный API для работы с пользователями, аутентификацией и аудиофайлами.

### ✨ Основные возможности

<div align="center">
  
| 🔐 Безопасность | 🎧 Медиа | 👥 Пользователи |
|----------------|----------|----------------|
| JWT-аутентификация | Загрузка аудио | Управление профилем |
| Двухфакторная аутентификация | Потоковое воспроизведение | Роли и разрешения |
| Защита от XSS и CSRF | Метаданные треков | Социальные функции |
| Ограничение запросов | Обложки альбомов | Подписки |

</div>

### 🛠️ Технологический стек

<div align="center">
  
| Категория | Технологии |
|-----------|------------|
| **🖥️ Бэкенд** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white) |
| **🗄️ Базы данных** | ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white) |
| **🔐 Аутентификация** | ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white) |
| **📚 Документация** | ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black) |
| **🧪 Тестирование** | ![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white) |

</div>

---

## 🚀 Начало работы

### 📋 Предварительные требования

Перед началом работы убедитесь, что у вас установлены:

- ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) (версия 14.x или выше)
- ![npm](https://img.shields.io/badge/npm-CB3837?style=flat-square&logo=npm&logoColor=white) (версия 6.x или выше)
- ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### 💻 Установка

<details>
<summary>📥 Клонирование репозитория</summary>

```bash
git clone https://github.com/scrollDynasty/Back-end-SpotiyClone.git
cd Back-end-SpotiyClone
```
</details>

<details>
<summary>📦 Установка зависимостей</summary>

```bash
npm install
```
</details>

<details>
<summary>⚙️ Настройка окружения</summary>

Создайте файл `.env` в корне проекта и добавьте необходимые переменные окружения:

```env
# Настройки JWT
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRES_IN=30d

# Настройки электронной почты
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=noreply@spotifyclone.com

# URL фронтенда
FRONTEND_URL=http://localhost:3000
```
</details>

<details>
<summary>▶️ Запуск сервера</summary>

```bash
npm run start:dev
```

После запуска сервер будет доступен по адресу: `http://localhost:4000`
</details>

<div align="center">
  
  ![Swagger UI](https://i.imgur.com/SwaggerUI.png)
  
  *Интерактивная документация API доступна по адресу `http://localhost:4000/api-docs`*
</div>

---

## 🏗️ Архитектура

Проект построен с использованием многослойной архитектуры, которая обеспечивает разделение ответственности, улучшает тестируемость и упрощает поддержку кода.

<div align="center">
  <img src="https://i.imgur.com/ArchitectureDiagram.png" alt="Архитектура проекта" width="700">
</div>

### 🧩 Основные компоненты

#### 1. 🏭 Фабрика баз данных (DBFactory)

`DBFactory` отвечает за выбор и инициализацию репозитория в зависимости от окружения (NODE_ENV). Он позволяет легко переключаться между SQLite и MongoDB без изменения кода приложения.

```javascript
// Пример использования DBFactory
const userRepository = DBFactory.getRepository("user");
```

#### 2. 📦 Репозитории

<div align="center">
  
| Репозиторий | Описание |
|-------------|----------|
| **BaseRepository** | Абстрактный класс с базовыми CRUD-операциями |
| **SQLiteUserRepository** | Реализация для SQLite (разработка) |
| **MongoUserRepository** | Реализация для MongoDB (продакшен) |

</div>

#### 3. 🔧 Сервисы

<div align="center">
  
| Сервис | Описание |
|--------|----------|
| **BaseService** | Абстрактный класс с базовой бизнес-логикой |
| **UserService** | Управление пользователями |
| **EmailService** | Отправка электронных писем |

</div>

#### 4. 🎮 Контроллеры

Контроллеры обрабатывают HTTP-запросы, вызывают соответствующие сервисы и формируют ответы.

#### 5. 🔌 Middleware

Middleware обеспечивают дополнительную функциональность, такую как аутентификация, валидация и защита от атак.

### 📊 Диаграмма потока данных

```mermaid
graph TD
    A[Клиент] <-->|HTTP Request/Response| B[Express.js Server]
    B --> C[Middleware]
    C --> D[Контроллеры]
    D --> E[Сервисы]
    E --> F[Репозитории]
    F --> G[DBFactory]
    G -->|Разработка| H[SQLite]
    G -->|Продакшен| I[MongoDB]
```

---

## 📘 API Документация

Проект включает интерактивную документацию API, созданную с помощью Swagger UI. Документация доступна по адресу `http://localhost:4000/api-docs` после запуска сервера.

### 🔑 Аутентификация

<div align="center">
  
| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/auth/register` | Регистрация нового пользователя |
| `POST` | `/auth/login` | Вход в систему |
| `POST` | `/auth/forgot-password` | Запрос на восстановление пароля |
| `POST` | `/auth/reset-password` | Сброс пароля |

</div>

<details>
<summary>📝 Пример запроса на регистрацию</summary>

```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "fullName": "John Doe",
  "avatarUrl": "https://example.com/avatar.jpg"
}
```
</details>

### 👤 Пользователи

<div align="center">
  
| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `GET` | `/user/me` | Получение информации о текущем пользователе |
| `GET` | `/users` | Получение списка всех пользователей |
| `POST` | `/auth/update-role` | Обновление роли пользователя |

</div>

### 🎵 Аудио

<div align="center">
  
| Метод | Эндпоинт | Описание |
|-------|----------|----------|
| `POST` | `/audio/upload` | Загрузка аудиофайла |
| `GET` | `/audio/get/:songName` | Получение данных об аудиофайле |

</div>

---

## ⚙️ Функциональность

### 🔐 Восстановление пароля

В проекте реализован улучшенный функционал восстановления пароля через электронную почту с двухфакторной аутентификацией:

<div align="center">
  <img src="https://i.imgur.com/PasswordResetFlow.png" alt="Процесс восстановления пароля" width="700">
</div>

<details>
<summary>1️⃣ Запрос на восстановление пароля</summary>

- Пользователь отправляет запрос на `/auth/forgot-password` с указанием email
- Сервер генерирует уникальный токен и код подтверждения
- Сервер отправляет email с ссылкой (содержащей токен) и кодом подтверждения
</details>

<details>
<summary>2️⃣ Двухфакторная аутентификация</summary>

- Пользователь переходит по ссылке из письма (первый фактор - токен в URL)
- Пользователь вводит код подтверждения из письма (второй фактор)
- Система проверяет оба фактора для подтверждения личности пользователя
</details>

<details>
<summary>3️⃣ Сброс пароля</summary>

- После успешной проверки токена и кода, пользователь вводит новый пароль
- Сервер обновляет пароль пользователя в базе данных
- Токен и код становятся недействительными после использования
</details>

### 🛡️ Защита от API-атак

Проект включает несколько уровней защиты от различных типов атак:

<div align="center">
  
| 🔒 Защита | Описание |
|-----------|----------|
| **Helmet** | Устанавливает HTTP-заголовки безопасности |
| **XSS-Clean** | Защита от межсайтового скриптинга |
| **Rate Limiting** | Защита от DoS и Brute Force атак |
| **CORS** | Защита от CSRF-атак |
| **Валидация** | Защита от инъекций и других атак |

</div>

---

## 🤝 Руководство по внесению вклада

<div align="center">
  <img src="https://i.imgur.com/ContributionFlow.png" alt="Процесс внесения вклада" width="600">
</div>

Мы приветствуем вклад в развитие проекта! Вот как вы можете помочь:

### 📋 Процесс внесения изменений

<details>
<summary>1️⃣ Выберите задачу</summary>

Посмотрите список задач в TODO чата или создайте свою.
</details>

<details>
<summary>2️⃣ Создайте ветку</summary>

```bash
git checkout -b feature/your-feature-name
```
</details>

<details>
<summary>3️⃣ Внесите изменения</summary>

Реализуйте новую функциональность или исправьте ошибки.
</details>

<details>
<summary>4️⃣ Следуйте стилю кода</summary>

Убедитесь, что ваш код соответствует стилю проекта.
</details>

<details>
<summary>5️⃣ Тестируйте</summary>

Убедитесь, что ваши изменения работают корректно.
</details>

<details>
<summary>6️⃣ Создайте Pull Request</summary>

Отправьте Pull Request с описанием ваших изменений.
</details>

### 🧠 Добавление новой сущности

<div align="center">
  
| Шаг | Описание |
|-----|----------|
| 1 | Создайте модель в директории `models/` |
| 2 | Создайте репозитории в соответствующих директориях |
| 3 | Добавьте их в `DBFactory.getRepository` |
| 4 | Создайте сервис, наследующий `BaseService` |
| 5 | Создайте контроллеры |
| 6 | Добавьте маршруты в `index.js` |
| 7 | Обновите документацию Swagger |

</div>

---

## ❓ Часто задаваемые вопросы

<details>
<summary>📧 Как настроить отправку электронных писем?</summary>

Для настройки отправки электронных писем необходимо указать параметры SMTP-сервера в файле `.env`. Для Gmail необходимо использовать пароль приложения, который можно получить в настройках безопасности Google-аккаунта.

```env
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_SECURE=false
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password
EMAIL_FROM=noreply@spotifyclone.com
```
</details>

<details>
<summary>🔄 Как переключиться между SQLite и MongoDB?</summary>

Проект автоматически выбирает базу данных в зависимости от переменной окружения `NODE_ENV`. Для разработки используется SQLite, для продакшена - MongoDB. Чтобы использовать MongoDB в режиме разработки, укажите URL MongoDB в файле `.env`:

```env
DB_URL=mongodb://localhost:27017/spotifyclone
```
</details>

<details>
<summary>➕ Как добавить новый эндпоинт?</summary>

1. Создайте контроллер в директории `control/`
2. Добавьте маршрут в `index.js`
3. Добавьте документацию Swagger для нового эндпоинта
</details>

<details>
<summary>📚 Как обновить документацию API?</summary>

Документация API генерируется автоматически из JSDoc-комментариев в коде. Чтобы обновить документацию, добавьте или измените JSDoc-комментарии для соответствующих эндпоинтов в файле `index.js`.

```javascript
/**
 * @swagger
 * /users:
 *   get:
 *     summary: Получение списка всех пользователей
 *     tags: [Пользователи]
 *     responses:
 *       200:
 *         description: Список всех пользователей
 */
app.get("/users", uc.getAllUsers);
```
</details>

---

<div align="center">
  
  ## 📄 Лицензия
  
  Этот проект распространяется под лицензией MIT. Подробности смотрите в файле [LICENSE](LICENSE).
  
  ---
  
  <img src="https://i.imgur.com/YourLogo.png" alt="SpotifyClone Logo" width="150">
  
  **Made with ❤️ by SpotifyClone Pet Community**
  
  [GitHub](https://github.com/scrollDynasty/Back-end-SpotiyClone) • [Documentation](http://localhost:4000/api-docs) • [Issues](https://github.com/scrollDynasty/Back-end-SpotiyClone/issues)
  
</div> 