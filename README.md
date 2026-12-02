# Serviam Data (`serviam-data`)

Публичный статический хостинг расписаний онлайн-месс для приложения **Serviam!** (GitHub Pages).

URL: `https://serviam-app.github.io/serviam-data/mass_streams.json`

## Схема `mass_streams.json`
- `schemaVersion`: `1` (не менять без обновления приложения).
- `dataVersion`: целое число `>= 1`, увеличивать на `+1` при каждом обновлении.
- `updatedAt`: дата обновления (`YYYY-MM-DD`).
- `channels`: список каналов (`<= 100`), у каждого обязательны `id`, `name`, `city`, `country`, `lang` (`ru|en|es|pl|kk`), `streamsUrl` (`https://` на `youtube.com`/`www.youtube.com`/`m.youtube.com`/`youtu.be`), `timezone` (IANA), `schedule`, `verifiedAt`, опционально `isPapalLiturgies`, `enabled` (`false` скрывает канал).

## Как публиковать обновление
1. Отредактируйте `mass_streams.json`, увеличьте `dataVersion` и обновите `updatedAt`.
2. Запустите локальную проверку:
   ```bash
   python validate_mass_streams.py mass_streams.json
   ```
3. Закоммитьте и запушьте в `main` — GitHub Actions проверит схему, а GitHub Pages опубликует файл.

## Чек-лист ручной проверки перед публикацией
- [ ] `dataVersion` строго больше предыдущей опубликованной версии.
- [ ] Все `streamsUrl` открывают живой раздел `/streams` на YouTube.
- [ ] Расписание сверено с сайтом прихода/епархии.
- [ ] `python validate_mass_streams.py mass_streams.json` завершился с `OK`.
