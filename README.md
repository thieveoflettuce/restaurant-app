# Прованс — сайт ресторана

Исходники сайта [provansgomel.by](https://provansgomel.by/).

Актуальная версия долго правилась прямо на сервере, поэтому этот репозиторий отставал. Сюда сохранена сборка с сервера от 12 декабря 2026.

## Что внутри

- `client/` — React-сайт: главная, галерея, прелоадер, отзывы
- `server/` — API бронирований, отзывов и меню

## Видео на главной

Файл `client/public/herovideo.mp4` весит около 373 МБ и в GitHub не кладётся. На живом сайте он уже есть: `https://provansgomel.by/herovideo.mp4`. Для локального запуска скачайте его в `client/public/herovideo.mp4`.

## Локально

```bash
cd client
npm install
npm start
```

Сервер:

```bash
cd server
npm install
npm start
```

Для отзывов фронтенд ходит на `/api/reviews`. Если API крутится отдельно, задайте `REACT_APP_API_URL`.
