# QR Code

Стартовый веб-интерфейс QR Code с входом и регистрацией через Firebase Authentication.

## Возможности

- регистрация по email и паролю;
- вход и выход;
- письмо подтверждения email;
- сброс пароля;
- экран личного кабинета;
- ссылка на поддержку: qrcode.support@gmail.com.

## Firebase

Проект: `qr-code-4e32c`  
Веб-приложение: `QR Code Web`  
План: Spark (free).

Firebase web API key хранится в клиентской конфигурации. Это публичный ключ идентификации проекта, а не административный секрет. Не добавляйте в репозиторий Firebase Admin credentials, service-account JSON или ключи других платных Google APIs.

## Firebase Hosting

Конфигурация Hosting находится в `firebase.json`. Для деплоя установите Firebase CLI, войдите через свой Google аккаунт и выполните:

```sh
firebase login
firebase deploy --only hosting --project qr-code-4e32c
```

После первого деплоя сайт будет доступен на `https://qr-code-4e32c.web.app`.

Перед добавлением данных пользователей настройте Firestore Security Rules и App Check. Текущая версия ещё не сохраняет QR-коды в базе.
