# SEO для STUDIO 01

Сайт: https://kablovich2015-maker.github.io/studio-01-portfolio/

## Что уже подготовлено
- Отдельные title и description для главной и каждой страницы кейса.
- Canonical URL для всех HTML-страниц.
- Open Graph и Twitter summary metadata.
- JSON-LD: WebSite, Organization и CreativeWork для страниц кейсов.
- XML Sitemap: https://kablovich2015-maker.github.io/studio-01-portfolio/sitemap.xml
- Внутренние ссылки между главной и страницами проектов.
- Естественные поисковые формулировки: дизайн презентаций PowerPoint, оформление документов Word, рекламные макеты, дизайн постов для соцсетей.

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
1. Откройте https://webmaster.yandex.ru/
2. Добавьте точный URL-prefix сайта:
   `https://kablovich2015-maker.github.io/studio-01-portfolio/`
3. Выберите подтверждение через HTML-метатег.
4. Скопируйте метатег `<meta name="yandex-verification" content="...">` и передайте его для добавления в `<head>`.
5. После подтверждения откройте раздел **Индексирование → Файлы Sitemap** и добавьте:
   `https://kablovich2015-maker.github.io/studio-01-portfolio/sitemap.xml`
6. Используйте «Переобход страниц» для главной и кейсов, если они ещё не попали в поиск.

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
