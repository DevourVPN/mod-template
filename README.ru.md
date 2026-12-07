# Шаблон мода Devour

[English](README.md) · Русский

Создайте свой репозиторий через **Use this template → Create a new repository**.
Задайте имя и выберите **Public**, чтобы Devour мог установить мод по URL.

1. В корневом файле `devour-mod.json` укажите имя и версию своего мода.
2. В `tools` укажите нужные операции. Стартовый пример добавляет инструмент проверки маршрута к активному MCP-моду.
3. Сохраните изменения в ветке по умолчанию. В Devour откройте **Настройки → Моды**, вставьте URL своего репозитория и нажмите **Установить или обновить мод**.
4. Чтобы проверить, как агент видит инструмент, включите MCP-мод, запустите `devour-cli mcp` в MCP-клиенте и запросите список инструментов.

Чтобы сделать мод, который сам предоставляет MCP-сервер, добавьте `"provides": "mcp"` и объявите нужные инструменты.
Рабочие поля и поддерживаемые операции описаны в спецификации.
[Стандарт модов](https://github.com/DevourVPN/mod-spec/blob/main/README.ru.md) · [JSON Schema](https://github.com/DevourVPN/mod-spec/blob/main/contracts/devour-mod.schema.json) · [Пример MCP-сервера](https://github.com/DevourVPN/mod-spec/blob/main/examples/mcp-server/devour-mod.json)
