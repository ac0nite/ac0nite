# Андрей Сачук — Senior Unity Developer

Русский | [English](README.en.md)

5+ лет разрабатываю мобильные игры под iOS/Android (mid-core и casual),
включая Rush Royale в MY.GAMES (55M+ установок). Фокус: gameplay/meta/UI
системы, performance engineering, live-ops, server-driven архитектура.

Сейчас работаю в agent-native режиме: бо́льшую часть кода пишут AI-агенты
(Devin CLI, Windsurf), я ставлю задачи, ревьюю и отвечаю за результат.

## Избранные проекты

- **[devin-gamedev-harness](https://github.com/ac0nite/devin-gamedev-harness)** —
  агентная инфраструктура разработки для Unity-проектов: UPM-пакет
  с enforceable хуками, агентами-ревьюерами, 95 скиллами, собственным
  MCP-сервером и аудит-пайплайном. v1.0.0 вышла 10.12.2026.
- **[com.template.traps](https://github.com/ac0nite/Gipotesa/tree/main/Packages/com.template.traps)** —
  серверно-авторитарная система ловушек и активаторов для Mirror:
  слоистая asmdef-архитектура, контент через ScriptableObject, EditMode-тесты.
- **[ZooWorldPrototype](https://github.com/ac0nite/ZooWorldPrototype)** —
  Unity-прототип по тестовому ТЗ: архитектура под ~1000 видов, PhysX, uGUI HUD.
- **[EventsService](https://github.com/ac0nite/EventsService)** —
  offline-first сервис аналитических событий для Unity: буферизация на диске,
  батчинг, доставка через UniTask.
- **[Match3Generator](https://github.com/ac0nite/Match3Generator)** —
  консольный генератор/решатель match-3 полей на .NET: unsafe-пулы памяти,
  многопоточность, хэширование.
- **[CoinFlightSystem](https://github.com/ac0nite/CoinFlightSystem)** —
  UPM-пакет системы полёта монет (reward feedback), пулинг без аллокаций.

## Стек

Unity 6 / Unity 2021–2022, C#, Mirror, Zenject, UniTask, Addressables/AssetBundles,
uGUI, Shader Graph, NUnit. Агентный инструментарий: Devin CLI, Windsurf,
MCP-серверы, архитектура skills/hooks.
