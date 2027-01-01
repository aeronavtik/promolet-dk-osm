# Promolet.dk OSM export (Denmark)

Еженедельная выгрузка из OpenStreetMap для [карты магазинов](https://promolet.dk/butikker/) сайта Promolet.dk: магазины датских сетей
(список — `chains.json`), торговые центры, аптеки и ориентиры (вокзалы, автовокзалы, рынки, ратуши, больницы, почта, церкви, музеи).

Раз в неделю, в субботу вечером (запасной запуск — во вторник), GitHub Actions скачивает выгрузку Дании с зеркала
[OpenStreetMap France](https://download.openstreetmap.fr/extracts/europe/) (запасной источник — [Geofabrik](https://download.geofabrik.de/europe/denmark.html)),
отбирает нужные объекты утилитой [osmium](https://osmcode.org/osmium-tool/), обрезает по границе страны (98 коммун, admin_level=7; без Фарер и Гренландии),
`build.php` пишет файлы в формате ответа Overpass API (`food.json`, `other.json`, `places.json`, `meta.json`) и публикует их на GitHub Pages вместе
с `index.html`. Магазинам без номера дома дописывается адрес здания с почтовым городом; если города нет — он берётся по почтовому индексу соседей,
иначе ближайший населённый пункт. Почтовые районы (København Ø, Odense SØ) сводятся к городу, Frederiksberg остаётся отдельным городом.

Список сетей меняется в коде сайта: `app/Stores/Import/Seed.php` → `php docs/osm-export-dk/chains.php` → `chains.json` сюда.
В `meta.json` поле `missed` — самые частые бренды вне списка.

Данные © участники [OpenStreetMap](https://www.openstreetmap.org/copyright), лицензия ODbL.
