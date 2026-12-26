# Политика безопасности / Security Policy

## Поддерживаемые версии / Supported Versions

Обновления безопасности выпускаются для актуального публичного релиза в разделе [Releases](https://github.com/consolexe-lucifer/ConsoleXAll/releases).

Security updates are provided for the latest public release available in [Releases](https://github.com/consolexe-lucifer/ConsoleXAll/releases).

## Как сообщить об уязвимости / Reporting a Vulnerability

Пожалуйста, **не публикуйте** детали уязвимостей безопасности в открытых GitHub Issues или обсуждениях.

Please **do not** disclose security vulnerabilities in public GitHub Issues or discussions.

### Рекомендуемый способ / Preferred Channel

Используйте приватное сообщение об уязвимости прямо в GitHub:

1. Откройте вкладку **Security → Advisories** в репозитории `consolexe-lucifer/ConsoleXAll`.
2. Нажмите **Report a vulnerability** (GitHub Private Vulnerability Reporting).
3. Опишите проблему максимально конкретно:
   - версию ConsoleXAll и контрольную сумму SHA-256 исполняемого файла;
   - версию Windows (например, Windows 11 24H2 x64);
   - шаги воспроизведения и ожидаемое влияние;
   - при наличии — безопасный пример воспроизведения без личных данных и ключей.

*(Если кнопка «Report a vulnerability» временно недоступна в интерфейсе репозитория, создайте короткий Issue без технических подробностей и эксплойта с пометкой `[Security] Request private contact`, чтобы владелец репозитория открыл приватный канал.)*

### Что ожидать / What to Expect

- Подтверждение получения отчёта и первичная оценка проблемы.
- Согласование сроков исправления и публикации информации после выпуска обновлённого релиза.
- Никогда не отправляйте в отчётах реальные API-ключи, токены, пароли или личные файлы профиля.
