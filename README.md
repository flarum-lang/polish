# Polska paczka językowa dla [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/polish?color=success&label=stable)](https://packagist.org/packages/flarum-lang/polish) 
[![Latest Unstable Version](https://img.shields.io/badge/unstable-v2.x--dev-fe7d37)](https://packagist.org/packages/flarum-lang/polish) 
[![License](https://img.shields.io/packagist/l/flarum-lang/polish)](https://packagist.org/packages/flarum-lang/polish) 
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/polish)](https://packagist.org/packages/flarum-lang/polish/stats) 
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/polish)](https://packagist.org/packages/flarum-lang/polish/stats) 

Paczka zawiera tłumaczenia dla Flarum (kompatybilne z wersją `2.0.0` lub nowszą) oraz niemal wszystkich popularnych rozszerzeń. Pełna lista obsługiwanych rozszerzeń dostępna jest poniżej.


## Instalacja

Rozszerzenie instalujemy za pomocą [Composera](https://getcomposer.org/):

```console
composer require "flarum-lang/polish:*"
```

Po czym w panelu admina włączamy rozszerzenie.


## Aktualizacja

Aktualizacje instalujemy za pomocą [Composera](https://getcomposer.org/):

```console
composer update flarum-lang/polish
```

Jeśli lubisz życie na krawędzi, możesz korzystać z wersji niestabilnej (może zawierać niezweryfikowane frazy zaproponowane przez społeczność):

```console
composer require "flarum-lang/polish:@dev"
```

Po aktualizacji czyścimy cache:

```console
php flarum cache:clear
```

## Migracja z `rob006/flarum-lang-polish`

Przy wydaniu wersji `1.0.0` paczka zmieniła nazwę z `rob006/flarum-lang-polish` na `flarum-lang/polish`. Jeśli korzystałeś wcześniej z `rob006/flarum-lang-polish`, musisz odinstalować starą paczkę i zainstalować nową:

```console
composer remove rob006/flarum-lang-polish
composer require "flarum-lang/polish:*"
```

Po czym w panelu admina włączamy nowe rozszerzenie.


## Znalazłem błąd / Brakuje rozszerzenia X

Uwagi oraz błędy można zgłaszać na [GitHubie](https://github.com/flarum-lang/polish/issues) lub na [forum](https://discuss.flarum.org/d/18134-polish-language-pack). Propozycje tłumaczeń można zgłaszać bezpośrednio korzystając z [Weblate](https://weblate.rob006.net/) (wystarczy kliknąć status tłumaczenia na liście poniżej lub na [tej stronie](https://rob006-software.github.io/flarum-translations/flarum2/status/pl.html), aby przejść do tłumaczenia danego rozszerzenia/komponentu).

> [Tłumaczenia można dostosowywać też na poziomie konkretnej instalacji forum](https://rob006.net/blog/jak-nadpisac-lub-dodac-brakujace-tlumaczenia-dla-flarum/). Stworzenie paczki językowej, która będzie odpowiadała każdemu, jest praktycznie niemożliwe. Zmiany specyficzne dla konkretnego forum lepiej ustawiać lokalnie — nie każda fraza jest na tyle uniwersalna, aby mogła znaleźć się w ogólnej paczce językowej.


## Status tłumaczeń głównego silnika Flarum

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum2/pl/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/pl/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum2/pl/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/pl/) |


## Status tłumaczeń dla oficjalnych rozszerzeń

<!-- flarum-extensions-list-start -->

| Rozszerzenie | Status |
| --- | --- |
| [`flarum/ai`](https://github.com/flarum/ai) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-ai/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-ai/pl/) |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/pl/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/pl/) |
| [`flarum/audit`](https://github.com/flarum/audit) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-audit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-audit/pl/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/pl/) |
| [`flarum/deck`](https://github.com/flarum/deck) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-deck/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-deck/pl/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/pl/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/pl/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/pl/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/pl/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/pl/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/pl/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/pl/) |
| [`flarum/mcp`](https://github.com/flarum/mcp) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-mcp/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mcp/pl/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/pl/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/pl/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/pl/) |
| [`flarum/oauth-provider`](https://github.com/flarum/oauth-provider) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-oauth-provider/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-oauth-provider/pl/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/pl/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/pl/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/pl/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/pl/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/pl/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/pl/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/pl/) |

<!-- flarum-extensions-list-stop -->


## Status tłumaczeń dla rozszerzeń od Friends of Flarum

<!-- fof-extensions-list-start -->

| Rozszerzenie | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/pl/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/pl/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/pl/) |
| [`fof/author-change`](https://github.com/FriendsOfFlarum/author-change) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-author-change/pl/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/pl/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/pl/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/pl/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/pl/) |
| [`fof/bookmarks`](https://github.com/FriendsOfFlarum/bookmarks) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-bookmarks/pl/) |
| [`fof/brevo-mail`](https://github.com/FriendsOfFlarum/brevo-mail) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-brevo-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-brevo-mail/pl/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/pl/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/pl/) |
| [`fof/checklist`](https://github.com/FriendsOfFlarum/checklist) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-checklist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-checklist/pl/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/pl/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/pl/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/pl/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/pl/) |
| [`fof/discord-autolink`](https://github.com/FriendsOfFlarum/discord-autolink) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-discord-autolink/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discord-autolink/pl/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/pl/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/pl/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/pl/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/pl/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/pl/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/pl/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/pl/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/pl/) |
| [`fof/first-post-approval`](https://github.com/FriendsOfFlarum/first-post-approval) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-first-post-approval/pl/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/pl/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/pl/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/pl/) |
| [`fof/forum-stats-widget`](https://github.com/FriendsOfFlarum/forum-stats-widget) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-forum-stats-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-stats-widget/pl/) |
| [`fof/forum-widgets-core`](https://github.com/FriendsOfFlarum/forum-widgets-core) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-forum-widgets-core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-widgets-core/pl/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/pl/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/pl/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/pl/) |
| [`fof/github-autolink`](https://github.com/FriendsOfFlarum/github-autolink) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-github-autolink/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-autolink/pl/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/pl/) |
| [`fof/horizon`](https://github.com/FriendsOfFlarum/horizon) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-horizon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-horizon/pl/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/pl/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/pl/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/pl/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/pl/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/pl/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/pl/) |
| [`fof/mailtrap-mail`](https://github.com/FriendsOfFlarum/mailtrap-mail) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-mailtrap-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailtrap-mail/pl/) |
| [`fof/mark-unread`](https://github.com/FriendsOfFlarum/mark-unread) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mark-unread/pl/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/pl/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/pl/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/pl/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/pl/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/pl/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/pl/) |
| [`fof/news-widget`](https://github.com/FriendsOfFlarum/news-widget) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-news-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-news-widget/pl/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/pl/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/pl/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/pl/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/pl/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/pl/) |
| [`fof/pinned-posts`](https://github.com/FriendsOfFlarum/pinned-posts) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-pinned-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pinned-posts/pl/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/pl/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/pl/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/pl/) |
| [`fof/pwa`](https://github.com/FriendsOfFlarum/pwa) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwa/pl/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/pl/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/pl/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/pl/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/pl/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/pl/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/pl/) |
| [`fof/seo`](https://github.com/FriendsOfFlarum/seo) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-seo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-seo/pl/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/pl/) |
| [`fof/signature`](https://github.com/FriendsOfFlarum/signature) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-signature/pl/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/pl/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/pl/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/pl/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/pl/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/pl/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/pl/) |
| [`fof/top-posters-widget`](https://github.com/FriendsOfFlarum/top-posters-widget) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-top-posters-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-top-posters-widget/pl/) |
| [`fof/translate`](https://github.com/FriendsOfFlarum/translate) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-translate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-translate/pl/) |
| [`fof/upgrade-advisor`](https://github.com/FriendsOfFlarum/upgrade-advisor) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-upgrade-advisor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upgrade-advisor/pl/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/pl/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/pl/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/pl/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/pl/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/pl/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/pl/) |

<!-- fof-extensions-list-stop -->


## Status tłumaczeń dla rozszerzeń społeczności

<!-- various-extensions-list-start -->

| Rozszerzenie | Status |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/pl/) |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-mobile-tab/pl/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/pl/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/pl/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/pl/) |
| [`clarkwinkelmann/flarum-ext-popular-discussion-badge`](https://github.com/clarkwinkelmann/flarum-ext-popular-discussion-badge) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/clarkwinkelmann-popular-discussion-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-popular-discussion-badge/pl/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/pl/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/pl/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/pl/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/pl/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/pl/) |
| [`datlechin/flarum-keyboard-shortcuts`](https://github.com/datlechin/flarum-keyboard-shortcuts) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-keyboard-shortcuts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-keyboard-shortcuts/pl/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/pl/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/pl/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/pl/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/pl/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/pl/) |
| [`huseyinfiliz/flarum-diff`](https://github.com/huseyinfiliz/flarum-diff) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/huseyinfiliz-diff/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-diff/pl/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/pl/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/pl/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/pl/) |
| [`ianm/twofactor`](https://github.com/imorland/flarum-ext-twofactor) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/ianm-twofactor/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-twofactor/pl/) |
| [`jslirola/flarum-ext-login2seeplus`](https://github.com/jslirola/flarum-ext-login2seeplus) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/jslirola-login2seeplus/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/jslirola-login2seeplus/pl/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/pl/) |
| [`kbexit/wiki`](https://linkrobins.com/KBExit/flarum-wiki.git) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/kbexit-wiki/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/kbexit-wiki/pl/) |
| [`maicol07/flarum-ext-sso`](https://github.com/maicol07/flarum-ext-sso) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/maicol07-sso/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/maicol07-sso/pl/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/pl/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/pl/) |
| [`michaelbelgium/mybb-to-flarum`](https://github.com/MichaelBelgium/mybb_to_flarum) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/michaelbelgium-mybb-to-flarum/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-mybb-to-flarum/pl/) |
| [`migratetoflarum/fake-data`](https://github.com/migratetoflarum/fake-data) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/migratetoflarum-fake-data/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/migratetoflarum-fake-data/pl/) |
| [`ramon/chat`](https://github.com/ram0ng1/chat) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/ramon-chat/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ramon-chat/pl/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/pl/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/pl/) |
| [`tpokorra/flarum-ext-post-notification`](https://github.com/tpokorra/flarum-ext-post-notification) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/tpokorra-post-notification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/tpokorra-post-notification/pl/) |

<!-- various-extensions-list-stop -->


## Status tłumaczeń dla rozszerzeń premium

<!-- premium-extensions-list-start -->

| Rozszerzenie | Status |
| --- | --- |
| [`datitisev/flarum-backup`](https://flarum.org/extension/datitisev/flarum-backup) | [![Status tłumaczeń](https://weblate.rob006.net/widgets/flarum2/pl/datitisev-backup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-backup/pl/) |

<!-- premium-extensions-list-stop -->


## Credits

Paczka bazuje na [rozszerzeniu stworzonym przez bepropl](https://github.com/bepropl/lang-polish). Tworzona z udziałem społeczności jako część [Kolektywu tłumaczeń Flarum](https://github.com/rob006-software/flarum-translations).

Tłumaczenie dla Day.js pochodzi bezpośrednio ze [źródła](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/pl.js).

Tłumaczenie dla `validation.yml` bazuje na [paczce językowej dla Laravela](https://github.com/Laravel-Lang/lang/blob/8.1.3/src/pl/validation.php).
