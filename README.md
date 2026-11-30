Telegram-мессенджер с аудиозвонками
Запуск (самый простой путь — Render.com)
1. Перевыпустите токен бота: @BotFather → /mybots → ваш бот → API Token → Revoke.
3. На render.com: New → Web Service → выберите репозиторий. Build Command: npm install   Start Command: npm start
4. В Environment добавьте:

BOT_TOKEN = новый токен

APP_URL   = адрес сервиса, который выдаст Render (https://....onrender.com)
5. Откройте бота в Telegram и отправьте /start — появится кнопка «Открыть мессенджер».
Звонки через мобильный интернет
Часть сетей требует TURN-сервер. Добавьте переменные TURN_URL (turn:host:3478), TURN_USER, TURN_PASS (можно взять у любого TURN-провайдера или поднять coturn).
Локальная проверка
npm install && BOT_TOKEN=... APP_URL=https://... npm start Приложение работает только внутри Telegram (проверяется подпись данных).
