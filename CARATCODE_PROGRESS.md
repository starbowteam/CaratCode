# CaratCode — журнал прогресса

## Текущий статус
- Этап 1 — аудит репозитория: **COMPLETE**. Репозиторий `origin/dev` изучен; проверены основные workspace-пакеты, AI provider, MCP, plugin API, конфигурация и правила сборки/тестирования.
- Этап 2 — матрица возможностей: **COMPLETE (первичный аудит)**. Подробности в `CARATCODE_FEATURE_MATRIX.md`; статусы не означают, что функциональность CaratCode дополнительно сертифицирована.
- Этап 3 — ребрендинг: **IN PROGRESS**. Выполнен безопасный первый слой; полный аудит пользовательских строк и переезд CLI/runtime metadata ещё не выполнен.
- Этапы 4–10: **NOT STARTED / IN PROGRESS** согласно матрице.

## Git и окружение
- Рабочая ветка: `caratcode-audit`, создана от `origin/dev`.
- Рабочее дерево до изменений было чистым, кроме новых файлов плана.
- Bun 1.4.4 установлен; `bun install --frozen-lockfile` завершился успешно. Bun сообщил о трёх не применившихся lockfile patches и пропущенных optional-platform packages, не относящихся к Windows.

## Изменённые файлы
- `CARATCODE_PROGRESS.md` — журнал.
- `CARATCODE_FEATURE_MATRIX.md` — матрица возможностей.
- `README.md` — начальный branded intro и адрес заглушки будущего сайта.
- `packages/app/src/app.tsx` — заголовок окна/вкладки CaratCode.
- `packages/app/src/servers/connect/screen.tsx` — accessibility label бренда.
- `packages/app/src/shell/titlebar/windows-menu.tsx` — видимый заголовок меню.
- `packages/desktop/electron-builder.config.ts` — product names CaratCode и protocol alias `caratcode` с сохранением legacy `opencode`.
- `packages/desktop/package.json` — placeholder homepage/author metadata.
- `packages/desktop/resources/linux/opencode-desktop.desktop` — видимое launcher name.

## Проверки
- `packages/app`: `bun typecheck` — PASS (2,607 файлов).
- `packages/desktop`: `bun typecheck` — PASS (3,871 файлов).
- `packages/desktop/electron-builder.config.test.ts` — PASS (22 теста, 242 assertions).
- `packages/app/src/runtime/plugin/app-links.test.ts` — PASS (9 тестов).
- `bun run lint:changed` — PASS, 0 проблем.
- `git diff --check` — PASS.
- Два пробных запуска тестов были заданы без `./` и не нашли файлы; затем повторены с корректными путями и пройдены.
- Сборка EXE ещё не запускалась.

## Блокеры и риски
- `caratcode.dev` и `hello@caratcode.dev` пока placeholder metadata; домен/почта не подтверждены. До публикации их нужно заменить на фактические адреса.
- Нельзя удалять все упоминания `OpenCode` без аудита и compatibility layer: `@opencode/*`, env vars, provider IDs, storage keys, config filenames, OAuth integrations, protocol scheme и license/attribution выполняют runtime- и миграционные функции.
- Публикация GitHub-репозитория, загрузка EXE/лендинга не подключены: нет подтверждённого целевого аккаунта/репозитория или домена в окружении.
- Build scripts и GitHub workflows пока обращаются к инфраструктуре upstream; потребуется отдельный supply-chain/release audit перед production build.

## Следующий шаг
1. Провести пофайловый инвентарь брендинга с классификацией user-facing, runtime compatibility, third-party/license и upstream-only mentions.
2. Определить минимальный слой хранения и data migration, чтобы новый CaratCode профиль не терял старые пользовательские данные.
3. Проверить status providers/MCP/plugins по первичным локальным реализациям и тестам, обновить матрицу.
4. Продолжить ребрендинг UI/native strings без изменений компоновки и с compatibility alias.

