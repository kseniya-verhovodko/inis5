# ОпасностьИРИСКИ — React + Redux Toolkit (ЛР №22)

Проект ЛР №19, в который добавлено глобальное хранилище на Redux Toolkit.

## Требования
- Node.js 18+
- npm

## Запуск
```bash
git clone <ссылка-на-репозиторий>
cd ohrana-app-redux
npm install
npm run dev
```
Открыть http://localhost:5173

## Хранилище (src/store)
- `index.js` — configureStore, подключение срезов
- `slices/voiceSlice.js` — состояние записи (isRecording)
- `slices/reportSlice.js` — текст пояснения и статус отправки (idle / loading / success / error)
- `slices/violationsSlice.js` — список нарушений
- `reportThunks.js` — асинхронное действие submitReport (имитация отправки)

## Как проверить
1. Нажать «Зафиксировать» с пустым полем — уведомление об ошибке.
2. Ввести текст и нажать «Зафиксировать» — «Отправка…», затем «Нарушение зафиксировано»; в список добавляется карточка, счётчик растёт.
3. Включить «Голосовая фиксация» и зафиксировать — запись выключается после отправки.

## Технологии
React, Vite, Redux Toolkit, react-redux, PropTypes, CSS Modules.
