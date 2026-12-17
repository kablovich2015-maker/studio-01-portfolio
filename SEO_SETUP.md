# SEO для STUDIO 01

Сайт: https://kablovich2015-maker.github.io/studio-01-portfolio/

## Что уже подготовлено
- Отдельные `title` и `description` для главной, страниц проектов и практических руководств.
- Самостоятельный canonical URL для каждой индексируемой HTML-страницы.
- Open Graph и Twitter summary metadata.
- JSON-LD: WebSite, Organization, CreativeWork и Article.
- Основная XML Sitemap для Яндекса: `https://kablovich2015-maker.github.io/sitemap.xml`.
- Корневой `robots.txt` разрешает обход и ссылается на основную Sitemap.
- Дополнительная копия Sitemap находится в каталоге проекта: `https://kablovich2015-maker.github.io/studio-01-portfolio/sitemap.xml`.
- Восемь индексируемых URL: главная, четыре демонстрационных кейса и три практических руководства.
- Обычные HTML-ссылки между главной страницей, кейсами и руководствами.
- Основной текст доступен в HTML без необходимости исполнять JavaScript.

## Google Search Console
1. Откройте https://search.google.com/search-console/
2. Добавьте ресурс типа **URL prefix** с точным адресом:
   `https://kablovich2015-maker.github.io/studio-01-portfolio/`
3. Выберите способ подтверждения **HTML tag**.
4. Скопируйте только выданный метатег вида `<meta name="google-site-verification" content="...">` и передайте его для добавления в `<head>`. Не присылайте пароль или коды входа.
5. После подтверждения откройте **Sitemaps** и отправьте:
   `https://kablovich2015-maker.github.io/studio-01-portfolio/sitemap.xml`
6. В URL Inspection проверьте главную и четыре страницы кейсов, затем при необходимости нажмите **Request indexing**.

Отправка sitemap и запрос на переобход не гарантируют индексацию или позиции. Google пишет, что переобход может занять до недели или двух, а запрос сам по себе не гарантирует появления страницы в поиске.

## Яндекс Вебмастер
- Корневой файл подтверждения прав `yandex_13a1069cc2451b3e.html` уже находится в репозитории `kablovich2015-maker.github.io`. Не публикуйте его содержимое отдельно и не передавайте коды входа.
- Основная Sitemap, на которую ссылается корневой `robots.txt`: `https://kablovich2015-maker.github.io/sitemap.xml`.
- В основной Sitemap перечислены восемь URL под каталогом `/studio-01-portfolio/`. Отправлять одновременно обе копии Sitemap не требуется.
- «Переобход страниц» / добавление в список важных страниц помогает сообщить об обновлении и отслеживать URL, но не гарантирует попадание в поиск.
- Инструмент «Анализ индексации страницы» проверяет доступ по `robots.txt` и запрет `noindex`; зелёный результат не означает, что URL уже находится в поисковой базе.
- Для фактической проверки состояния используйте «Проверка страницы» и обычный поиск Яндекса с точным оператором `url:`. Отсутствие результата по `url:` — полезный сигнал, но не объяснение причины исключения.
- Причины исключения следует смотреть в **Индексирование → Страницы в поиске → Исключённые страницы**, когда этот раздел доступен.

## Особенность robots.txt на GitHub Pages
Это проектный сайт на общем хосте `kablovich2015-maker.github.io`, а не отдельный домен. Файл `robots.txt` должен находиться в корне хоста (`https://kablovich2015-maker.github.io/robots.txt`); файл внутри папки проекта не управляет корнем всего хоста. Поэтому отдельный фиктивный robots.txt в каталоге проекта не добавлялся. Для полного контроля над robots.txt в будущем можно подключить собственный домен.

## Что не гарантируется
- Попадание всех URL в индекс.
- Позиции по коммерческим запросам.
- Отображение точного текста title/description в поисковой выдаче.
- Немедленное появление страниц после отправки sitemap.

Официальные справки:
- Google SEO: https://developers.google.com/search/docs/fundamentals/get-started
- Google sitemap: https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview
- Google URL Inspection: https://support.google.com/webmasters/answer/9012289
- Яндекс Вебмастер: https://www.yandex.ru/support/webmaster/ru/service/info
- Яндекс Sitemap: https://yandex.ru/support/webmaster/ru/controlling-robot/sitemap
- Яндекс подтверждение прав: https://yandex.ru/support/webmaster/ru/service/rights


## Alternative plain-text sitemap
A plain-text sitemap is also available at:
`https://kablovich2015-maker.github.io/studio-01-portfolio/sitemap.txt`
It contains one absolute HTML page URL per line. Google supports this format for HTML and other indexable textual pages. If the XML sitemap continues to report a processing error, submit `sitemap.txt` as a separate sitemap in Search Console. Keep the XML version too; the text file is a diagnostic fallback, not a confirmed fix.
