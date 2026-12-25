# FUN.PosPlugins.Releases

Готовые сборки кассовых плагинов FUN и инструкции по установке.

Исходный код — в репозитории разработки `FUN.PosPlugins` (приватный). Сюда CI
публикует только релизные архивы и копирует актуальные инструкции — скачивание
не требует доступа к коду.

## Сборки (GitHub Releases → Latest)

- **FUN.Pos.IikoFront.zip** — плагин для iikoFront (iikoRMS), .NET Framework 4.8, iikoFront API V8:
  скан карты гостя на кассе, автоматические награды за чеки, погашение купонов,
  оплата балансом «FUN баланс». В архиве: DLL плагина, `FUN.Pos.IikoFront.dll.config`,
  [INSTALL-IIKO.md](docs/INSTALL-IIKO.md).
- **FUN.Pos.RKeeper.zip** — ExtDLL для r_keeper 7 (интеграция через FarCards), нативный C++:
  идентификация гостя, награды за чеки, погашение купонов, оплата балансом.
  В архиве: `FUN.Pos.RKeeper.dll`, шаблон `ExtDLL.ini`, [INSTALL-RKEEPER.md](docs/INSTALL-RKEEPER.md).

Прямые ссылки (stable URL, всегда актуальная версия):

```
https://github.com/koskapan/FUN.PosPlugins.Releases/releases/latest/download/FUN.Pos.IikoFront.zip
https://github.com/koskapan/FUN.PosPlugins.Releases/releases/latest/download/FUN.Pos.RKeeper.zip
```

## Установка

- iiko: [docs/INSTALL-IIKO.md](docs/INSTALL-IIKO.md)
- r_keeper 7: [docs/INSTALL-RKEEPER.md](docs/INSTALL-RKEEPER.md)

Перед установкой создайте API-ключ кассы в кабинете FUN: заведение → «Кассы (POS)».
Установку r_keeper выполняет инженер r_keeper по инструкции.

## Публикация релизов

Релиз собирается CI приватного репозитория `FUN.PosPlugins` из тега `v*` и
публикуется сюда (`.github/workflows/release.yml`, шаг Create Release с
`repository: koskapan/FUN.PosPlugins.Releases`).
