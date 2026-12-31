# Suomenkielinen kielipaketti [Flarum](https://flarum.org/)-alustalle

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/finnish?color=success&label=stable)](https://packagist.org/packages/flarum-lang/finnish)
[![License](https://img.shields.io/packagist/l/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish/stats)

Suomenkieliset käännökset Flarumille ja suosituille lisäosille ([täydellinen luettelo](#käännösten-tila)). Vaatii Flarumin version <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> tai uudemman.

[Read in English](https://github.com/flarum-lang/finnish/blob/2.x/README.md)

<!-- flarum-lines-start -->

Katselet **Flarum 2.x** -version kielipakettia. Voit tarkistaa foorumisi käyttämän version hallintapaneelin kojelaudalta.

Käyttääkö foorumisi versiota Flarum 1.x? [Siirry version Flarum 1.x kielipakettiin](https://github.com/flarum-lang/finnish/tree/master).

<!-- flarum-lines-stop -->


## Kääntäminen

**[Käännä suomeksi Weblatessa](https://weblate.rob006.net/languages/fi/flarum2/)**

Käännökset tehdään Weblatessa, eikä ohjelmointi- tai Git-osaamista tarvita. Voit myös avata pull requestin täällä: [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (haara `flarum2`, hakemisto `translations/fi/`). Älä muokkaa tämän repositorion käännöstiedostoja: ne luodaan automaattisesti, ja muutoksesi korvattaisiin.


## Ylläpitäjät

<!-- maintainers-start -->

Tämän kielipaketin ylläpitäjät: [@MarkoKaartinen](https://github.com/MarkoKaartinen). Uudet versiot julkaistaan ylläpitäjän hyväksynnän jälkeen tai automaattisesti noin viikon kuluttua, jos kukaan ei vastaa.

<!-- maintainers-stop -->


## Asennus

Käytä [Composer](https://getcomposer.org/)-työkalua foorumisi hakemistossa:

<!-- install-command-start -->

```console
composer require "flarum-lang/finnish:*"
```

<!-- install-command-stop -->

Tai käytä [Extension Manager](https://github.com/flarum/extension-manager)-lisäosaa: etsi `flarum-lang/finnish` hallintapaneelista ja asenna se.

Ota sitten kielipaketti käyttöön hallintapaneelissa. Voit asettaa sen oletuskieleksi sivulla *Yleiset* (*Basics*).


## Päivitys

```console
composer update flarum-lang/finnish
php flarum cache:clear
```

Extension Manager tyhjentää välimuistin itse.


## Epävakaa versio

Epävakaa versio sisältää uusimmat käännökset ennen kuin ne on tarkistettu ja julkaistu. Asenna se Composerilla:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/finnish:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Voit palata vakaisiin versioihin suorittamalla komennon osiosta [Asennus](#asennus) ja tyhjentämällä välimuistin.


## Ongelmat ja ehdotukset

Ilmoita niistä [GitHubissa](https://github.com/flarum-lang/finnish/issues) tai [foorumilla](https://discuss.flarum.org/d/28810).


## Käännösten tila

### Flarumin ydin

| Komponentti | Tila |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/fi/) |
| Validation | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/fi/) |

### Viralliset lisäosat

<!-- flarum-extensions-list-start -->

| Lisäosa | Tila |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/fi/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/fi/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/fi/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/fi/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/fi/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/fi/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/fi/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/fi/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/fi/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/fi/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/fi/) |
| [`flarum/messages`](https://github.com/flarum/messages) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-messages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-messages/fi/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/fi/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/fi/) |
| [`flarum/realtime`](https://github.com/flarum/realtime) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-realtime/fi/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/fi/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/fi/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/fi/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/fi/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/fi/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarumin lisäosat

<!-- fof-extensions-list-start -->

| Lisäosa | Tila |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-amazon-affiliation/fi/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/fi/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/fi/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ban-ips/fi/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/fi/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/fi/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/fi/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-categories/fi/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-clockwork/fi/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/fi/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/fi/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-user-preferences/fi/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-language/fi/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-templates/fi/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/fi/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-views/fi/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/fi/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-doorman/fi/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/fi/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-filter/fi/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/fi/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/fi/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/fi/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/fi/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-gamification/fi/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-geoip/fi/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-github-sponsors/fi/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/fi/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-ignore-users/fi/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/fi/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/fi/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/fi/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mason/fi/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/fi/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/fi/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/fi/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-warnings/fi/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-move-posts/fi/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-oauth/fi/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/fi/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-open-collective/fi/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/fi/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-photoswipe/fi/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/fi/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-prevent-necrobumping/fi/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/fi/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pwned-passwords/fi/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/fi/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/fi/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-rich-text/fi/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-secure-https/fi/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sentry/fi/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/fi/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-sitemap/fi/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/fi/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/fi/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/fi/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-synopsis/fi/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/fi/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/fi/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/fi/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/fi/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-usercard-stats/fi/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-username-request/fi/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-webhooks/fi/) |

<!-- fof-extensions-list-stop -->

### Yhteisön lisäosat

<!-- various-extensions-list-start -->

| Lisäosa | Tila |
| --- | --- |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-my-tags/fi/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/antoinefr-money/fi/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-likes-received/fi/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-prominent-post-numbers/fi/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-selective-mediaembed/fi/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/clarkwinkelmann-who-read/fi/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datitisev-post-galleries/fi/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-bbcode-hide-content/fi/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-birthdays/fi/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-copy-links/fi/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-discussion-overview/fi/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-link-preview/fi/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-more-discussions/fi/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-envato/fi/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-oauth-spotify/fi/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/fi/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-pronouns/fi/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-scroll-buttons/fi/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/fi/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/fi/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-tag-passwords/fi/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-title-length/fi/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flectar-turnstile/fi/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-author-filter/fi/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/glowingblue-password-strength/fi/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-private-profile/fi/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/huseyinfiliz-sort-changer/fi/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-follow-users/fi/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-html-head/fi/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-log-viewer/fi/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-amazon/fi/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-reddit/fi/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-oauth-twitch/fi/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-online-guests/fi/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ianm-syndication/fi/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-welcomebox/fi/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/fi/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-profile-views/fi/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/ralkage-hcaptcha/fi/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/rob006-last-post-avatar/fi/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/shebaoting-repost/fi/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-advanced-extension-categories/fi/) |
| [`sycho/flarum-move-posts`](https://github.com/SychO9/flarum-move-posts) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/sycho-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-move-posts/fi/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-private-facade/fi/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/fi/) |

<!-- various-extensions-list-stop -->

### Premium-lisäosat

<!-- premium-extensions-list-start -->

| Lisäosa | Tila |
| --- | --- |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Käännöksen tila](https://weblate.rob006.net/widgets/flarum2/fi/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/justoverclock-related-discussions/fi/) |

<!-- premium-extensions-list-stop -->


## Kiitokset

Tämä kielipaketti on osa [Flarumin käännösyhteisöä](https://github.com/rob006-software/flarum-translations).

Päivämäärien käännökset ovat peräisin [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/fi.js)-kirjastosta.
