# COPRUDES — Minecraft Launcher

Лаунчер Minecraft на Windows: все версии, Fabric, Quilt, Forge, NeoForge, OptiFine, моды с Modrinth и сборки.

## Установка

1. Скачайте `COPRUDES-Setup.exe` из [последнего релиза](../../releases/latest).
2. Запустите, нажмите «Установить».
3. Ярлык появится на рабочем столе.

Нужен [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0) — установщик сам скажет, если его нет.

## Обновления

Лаунчер проверяет файл `latest.json` в этом репозитории. Если версия новее — показывает кнопку «Установить обновление».

Выпуск обновления:

1. Соберите новый `COPRUDES-Setup.exe`.
2. Создайте релиз с тегом `vX.Y.Z` и прикрепите установщик как asset.
3. В `latest.json` обновите `version` и `notes`.

```json
{
  "version": "1.2.0",
  "url": "https://github.com/kashapovbagdan-ops/coprudes/releases/latest/download/COPRUDES-Setup.exe",
  "notes": "Что нового"
}
```
