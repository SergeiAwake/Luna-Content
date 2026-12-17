# Luna-Content

Публичный репозиторий каталогов контента приложения **Luna / Osnova** (`meditation.json`, `reconciliation.v1.json`, `music.json`, `atmospheres.v1.json`, `SHA256SUMS.txt`).

## Структура

- `meditation.json` — активный каталог медитаций «Созерцание» (уровни 0–7, RU, мужской и женский голос).
- `reconciliation.v1.json` — отдельный каталог второй ветки медитаций «Примирение» (ступени 1–8, включая 4 варианта 5-й ступени `5a–5d`, RU, женский и мужской голос, `recon-ru-v1`; ступень 9 использует общий таймер тишины Luna).
- `music.json` — каталог длинных композиций для сна и отдыха (`6` треков, 12–14 мин, `music-v1`).
- `atmospheres.v1.json` — каталог атмосфер (`13` групп, `36` бесшовных вариантов, упорядоченных от 4 к 2, `atmospheres-v1`).
- `CREDITS.md` — атрибуция сторонних аудиозаписей (`CC BY 4.0`, `CC0 1.0`, `Suno Pro Plan`) и описание фактических изменений.
- `SHA256SUMS.txt` — контрольные суммы SHA-256 всех аудиофайлов релизов.

Аудиофайлы (`.mp3`, `.ogg`) **не хранятся** в git-истории и распространяются исключительно через GitHub Releases:
- [`contemplation-ru-v1`](https://github.com/SergeiAwake/Luna-Content/releases/tag/contemplation-ru-v1) — 16 MP3 медитаций («Созерцание»)
- [`recon-ru-v1`](https://github.com/SergeiAwake/Luna-Content/releases/tag/recon-ru-v1) — 22 MP3 медитаций («Примирение»)
- [`music-v1`](https://github.com/SergeiAwake/Luna-Content/releases/tag/music-v1) — 6 MP3 длинной музыки
- [`atmospheres-v1`](https://github.com/SergeiAwake/Luna-Content/releases/tag/atmospheres-v1) — 36 OGG атмосферных петель

## Важное уточнение по лицензиям

Лицензии **Creative Commons Attribution 4.0 International (CC BY 4.0)** и **CC0 1.0** относятся **исключительно** к соответствующим сторонним звуковым записям, перечисленным в `CREDITS.md`.

Голосовые записи, тексты медитаций, композиции `Aurora Stillness`, `Dawn After the Storm`, `Monastic Stone Silence` и само приложение Luna / Osnova **не** распространяются под лицензией CC BY 4.0.
