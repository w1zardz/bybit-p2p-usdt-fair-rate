---
description: "Unified agent guidelines for w1zardz/bybit-p2p-usdt-fair-rate (public GitHub Pages static app): 4-tier P2P maker classifier, RISKY_GATE invariants, localStorage seller history & bait-detector, and zero PII/AI trailers."
---

# `AGENTS.md` — единые правила `bybit-p2p-usdt-fair-rate` (декабрь 2026)

## Навигация (`CodeGraph` первым) и правила Git

- **CodeGraph — СТРОГО ПЕРВЫМ:** перед `grep`/`rg`/`find` и массовым чтением файлов вызывай MCP `codegraph_explore` или `codegraph explore "<символы или вопрос>"` (после новых модулей — `codegraph sync -q`; `.codegraph/` в Git не коммитить).
- **Git (`master`) и приватность:** работаем напрямую в `master`, коммитим и пушим автоматически только свои явные пути (`git add -- <пути> && git commit -m "Русский заголовок по сути" -- <пути> && git push origin master`). Git identity строго `w1zardz <28670589+w1zardz@users.noreply.github.com>` (личная почта и ПДн запрещены везде; без `fix:`/`feat:` и без `Co-Authored-By`; **репозиторий ПУБЛИЧНЫЙ** — строго запрещены любые секреты, внутренние IP, скрытые AI-трейлеры и отсылки к закрытым проектам!).

## Правила публичного репозитория (`w1zardz/bybit-p2p-usdt-fair-rate`, GitHub Pages)

- ⛔ **Публичный репозиторий (`isPrivate = false`):** никаких секретов, приватных ссылок/упоминаний закрытых проектов, личной почты/ПДн (только `w1zardz <28670589+w1zardz@users.noreply.github.com>`) и никаких AI-трейлеров (`Co-Authored-By`, `Generated-by` и др.)!
- **Архитектура (`index.html` — автономное статическое Vanilla JS приложение без бэкенда):**
  - 4-уровневый классификатор мейкеров `classify()` (`clean` / `acceptable` / `suspicious` / `dirty`), словари `REMARK_TAGS` (`hard` = авто-`dirty`, `soft` + пользовательские слова в `localStorage`), `RISKY_GATE` (процент завершения `>= 99%`, сделки `>= 3000`, свежие `>= 100`, верификация `BA`, лимит `>= 50 000`, защита от burst) и расчёт `trustScore` относительно курса ЦБ / медианы стакана.
  - Снапшоттер истории продавцов (`first_seen`, смены ника, прирост `finishNum`) и детектор приманок (спред цен в профиле продавца) работают полностью на клиенте через `localStorage`.
  - Пороги `classify()` и `RISKY_GATE` являются строгим контрактом безопасности против сомнительных контрагентов — не ослаблять их без явного запроса владельца.

---

Перед пушем в `master` проверять отсутствие синтаксических ошибок JS и корректную вёрстку на мобильных и десктопных экранах (деплой через `.github/workflows/pages.yml`).
