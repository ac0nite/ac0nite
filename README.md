# Андрей Сачук: Senior Unity Developer

Русский | [English](README.en.md)

5+ лет разрабатываю мобильные игры под iOS/Android (mid-core и casual),
включая Rush Royale в MY.GAMES (55M+ установок). Фокус: gameplay/meta/UI
системы, оптимизация производительности, live-ops, server-driven системы.

Сейчас использую AI-агентов (Devin CLI, Windsurf) в ежедневной разработке:
разбиваю задачи на части, проектирую решения, проверяю результат
и отвечаю за его качество.

## Избранные проекты

- **[devin-gamedev-harness](https://github.com/ac0nite/devin-gamedev-harness)**:
  агентная инфраструктура разработки для Unity-проектов: UPM-пакет
  с хуками, которые блокируют некорректное завершение задачи,
  агенты-ревьюеры, 95 скиллов, собственный MCP-сервер и аудит-пайплайн.
  v1.0.0 вышла 10.12.2026.
- **[com.template.traps](https://github.com/ac0nite/Gipotesa/tree/main/Packages/com.template.traps)**:
  серверно-авторитарная система ловушек и активаторов для Mirror:
  слоистая asmdef-архитектура, контент через ScriptableObject, EditMode-тесты.
- **[ZooWorldPrototype](https://github.com/ac0nite/ZooWorldPrototype)**:
  Unity-прототип по тестовому ТЗ: архитектура под ~1000 видов, PhysX, uGUI HUD.
- **[EventsService](https://github.com/ac0nite/EventsService)**:
  сервис аналитических событий для Unity: работает офлайн, буферизует
  события на диске, отправляет батчами через UniTask.
- **[Match3Generator](https://github.com/ac0nite/Match3Generator)**:
  консольный генератор и решатель полей match-3 на .NET: пулы на
  unsafe-памяти, многопоточность, дедупликация раскладок.
- **[CoinFlightSystem](https://github.com/ac0nite/CoinFlightSystem)**:
  UPM-пакет анимации наград: полёт монет UI→UI и World→UI, пулинг
  без аллокаций в рантайме.

## Стек

Unity 6 / Unity 2021–2022, C#, Mirror, Zenject, UniTask, Addressables/AssetBundles,
uGUI, Shader Graph, NUnit. Агентный инструментарий: Devin CLI, Windsurf,
MCP-серверы, архитектура skills/hooks.
