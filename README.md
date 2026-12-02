# Bundle CRC — SPT 4.1.6

**[Скачать ZIP / Download](https://github.com/cortezi4/Bundle-CRC-SPT-4.1.6/releases/latest/download/Bundle-CRC-SPT-4.1.6.zip)**

Экспериментальное ускорение серверного расчёта CRC бандлов для **SPT 4.1.6 / EFT 0.16.9.5.40743**. Только **Windows x64**, процессор с **PCLMULQDQ и SSE4.1**. Мод проверяет поддержку при загрузке.

## Что делает

Быстрее рассчитывает контрольные суммы новых или изменённых бандлов. Проверка целостности и штатный кэш SPT сохранены. Неизменённые файлы обычно берутся из кэша, поэтому разницы на таком запуске может не быть.

**Не повышает FPS. Ускорение входа в рейд не подтверждено.** Ограничитель параллелизма в этот пакет не включён.

Это новый серверный вариант для 4.1.6, а не старый клиентский LoadBundleFaster с изменённой версией. Серверная адаптация — **cortezi4**; нативная CRC-библиотека — **s8ga**, из [SPT_PatchCrc32](https://github.com/s8ga/SPT_PatchCrc32).

## Установка

1. **Закрой игру и сервер SPT.** Если уже ставил эту экспериментальную версию, сохрани её файлы отдельно. Вторую копию не оставляй.
2. Скачай ZIP по кнопке выше и распакуй его.
3. Скопируй папку **SPT_Runtime** из архива в корень своей SPT, где лежит **EscapeFromTarkov.exe**, с объединением папок. EXE запускать и ничего собирать не нужно.
4. Проверь расположение:

```text
ТВОЯ ПАПКА SPT/
└── SPT_Runtime/
    └── user/
        └── mods/
            └── BundleCRC41-Experimental/
                ├── BundleCRC41.Experimental.dll
                └── native/
                    └── libcrc32_pclmulqdq.dll
```

Если устанавливаешь относительно папки, где лежит SPT.Server.exe, скопируй содержимое архивной SPT_Runtime в эту папку. В BepInEx мод класть не нужно. Старые клиентские ускорители CRC для 4.0.x не требуются.

5. Запусти сервер как обычно. В консоли должно появиться:

```text
[Bundle CRC 4.1] Experimental native stream CRC active; integrity checks and existing cache preserved.
```

При фактическом пересчёте файлов появится `First file CRC calculation intercepted`. Если весь кэш актуален, этой строки может не быть. `Not patched; original CRC retained` означает, что мод не включился и оставил штатный расчёт.

## Что проверено

- Перехват настоящего серверного HashUtil SPT 4.1.6, совпадение CRC, чтение с разных позиций, отмена и время жизни потока.
- Пять замеров на бандле 78 МБ с прогретым файловым кэшем: штатный расчёт **23–26 мс**, прототип **около 14 мс**.
- Контрольный запуск сервера с пересчётом восьми бандлов, всего 252 МБ: без патча **20,7 и 21,4 с**, с одним CRC-патчем **16,7 с**. Это небольшой локальный тест, а не гарантия такого ускорения на любом ПК.
- Повторный запуск с обычным кэшем дошёл до готовности; все **2508** сохранённых CRC совпали. Проверка проводилась в локальной сборке, где отдельно проверялся и другой экспериментальный ограничитель загрузки; в этом релизе находится только CRC.

Проверка на других ПК и полный цикл загрузки рейдов ещё нужны. Экспериментальная версия **0.1.0**.

## Откат

Закрой игру и сервер. Перемести папку `SPT_Runtime/user/mods/BundleCRC41-Experimental` за пределы `user/mods`, затем запусти сервер. Вернётся штатный CRC. Сейвы, профили, настройки ботов и графика в пакет не входят и установкой не меняются.

## English

Experimental **server-only** native streamed CRC for SPT 4.1.6 / EFT 0.16.9.5.40743, Windows x64 with PCLMULQDQ and SSE4.1. Preserves stock integrity checks and hash caching. Helps only when files actually need rehashing; no FPS or raid-loading improvement is claimed.

Close client and server. Extract the release ZIP into the SPT game root and merge SPT_Runtime. Exact paths are shown above. No installer or SDK needed. On initialization failure or unsupported hardware the original method is retained. Remove the mod directory with the server closed to uninstall.

Server adaptation by **cortezi4**. Native library by **s8ga**, from [SPT_PatchCrc32](https://github.com/s8ga/SPT_PatchCrc32). See [LICENSE](LICENSE) and [NATIVE-LICENSE.txt](NATIVE-LICENSE.txt). Original copyright and permission notice are preserved. This is an independent adaptation, not an official s8ga release.
