# Finnish language pack for [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/finnish?color=success&label=stable)](https://packagist.org/packages/flarum-lang/finnish)
[![License](https://img.shields.io/packagist/l/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/finnish)](https://packagist.org/packages/flarum-lang/finnish/stats)

Finnish translations for Flarum and popular extensions ([full list](#translation-status)). Requires Flarum <!-- flarum-version-start -->`1.0.0`<!-- flarum-version-stop --> or newer.

[Lue suomeksi](https://github.com/flarum-lang/finnish/blob/master/README-fi.md)

<!-- flarum-lines-start -->

You are viewing the language pack for **Flarum 1.x**. You can check which version your forum uses on the dashboard of the admin panel.

Does your forum use Flarum 2.x? [Go to the language pack for Flarum 2.x](https://github.com/flarum-lang/finnish/tree/2.x).

<!-- flarum-lines-stop -->


## Translating

**[Translate to Finnish on Weblate](https://weblate.rob006.net/languages/fi/flarum/)**

Translations are made on Weblate, no coding or Git knowledge is needed. You can also open a pull request in [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (`master` branch, `translations/fi/` directory). Do not edit translation files in this repository, they are generated and your changes would be overwritten.


## Maintainers

<!-- maintainers-start -->

This language pack is maintained by [@MarkoKaartinen](https://github.com/MarkoKaartinen). New versions are published after a maintainer approves them, or automatically after about a week if nobody responds.

<!-- maintainers-stop -->


## Installation

With [Composer](https://getcomposer.org/), in the directory of your forum:

<!-- install-command-start -->

```console
composer require "flarum-lang/finnish:*"
```

<!-- install-command-stop -->

With [Extension Manager](https://github.com/flarum/extension-manager): find `flarum-lang/finnish` in the admin panel and install it.

Then enable the language pack in the admin panel. You can make it the default language on the *Basics* page.


## Updating

```console
composer update flarum-lang/finnish
php flarum cache:clear
```

After updating with Extension Manager, clear the cache in the admin panel: open the *Tools* menu on the dashboard and select *Clear Cache*.


## Unstable version

The unstable version has the newest translations, before they are reviewed and released. Install it with Composer:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/finnish:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

To go back to stable releases, run the command from [Installation](#installation) and clear the cache.


## Problems and suggestions

Report them in [GitHub issues](https://github.com/flarum-lang/finnish/issues) or on the [forum](https://discuss.flarum.org/d/28810).


## Translation status

### Flarum core

| Component | Status |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/fi/) |
| Validation | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/fi/) |

### Official extensions

<!-- flarum-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/fi/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/fi/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/fi/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/fi/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/fi/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/fi/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/fi/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/fi/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/fi/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/fi/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/fi/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/fi/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/fi/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/fi/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/fi/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/fi/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/fi/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/fi/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum extensions

<!-- fof-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`fof/amazon-affiliation`](https://github.com/FriendsOfFlarum/amazon-affiliation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-amazon-affiliation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-amazon-affiliation/fi/) |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/fi/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-anti-spam/fi/) |
| [`fof/ban-ips`](https://github.com/FriendsOfFlarum/ban-ips) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-ban-ips/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ban-ips/fi/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/fi/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/fi/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/fi/) |
| [`fof/categories`](https://github.com/FriendsOfFlarum/categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-categories/fi/) |
| [`fof/clockwork`](https://github.com/FriendsOfFlarum/clockwork) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-clockwork/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-clockwork/fi/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/fi/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/fi/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/fi/) |
| [`fof/default-user-preferences`](https://github.com/FriendsOfFlarum/default-user-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-default-user-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-user-preferences/fi/) |
| [`fof/discussion-language`](https://github.com/FriendsOfFlarum/discussion-language) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-discussion-language/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-language/fi/) |
| [`fof/discussion-templates`](https://github.com/FriendsOfFlarum/discussion-templates) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-discussion-templates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-templates/fi/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/fi/) |
| [`fof/discussion-views`](https://github.com/FriendsOfFlarum/discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-views/fi/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/fi/) |
| [`fof/doorman`](https://github.com/FriendsOfFlarum/doorman) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-doorman/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-doorman/fi/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/fi/) |
| [`fof/filter`](https://github.com/FriendsOfFlarum/filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-filter/fi/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/fi/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/fi/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/fi/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/fi/) |
| [`fof/gamification`](https://github.com/FriendsOfFlarum/gamification) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-gamification/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-gamification/fi/) |
| [`fof/geoip`](https://github.com/FriendsOfFlarum/geoip) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-geoip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-geoip/fi/) |
| [`fof/github-sponsors`](https://github.com/FriendsOfFlarum/github-sponsors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-github-sponsors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-github-sponsors/fi/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/fi/) |
| [`fof/ignore-users`](https://github.com/FriendsOfFlarum/ignore-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-ignore-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-ignore-users/fi/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/fi/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/fi/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/fi/) |
| [`fof/mason`](https://github.com/FriendsOfFlarum/mason) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-mason/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mason/fi/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-masquerade/fi/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/fi/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/fi/) |
| [`fof/moderator-warnings`](https://github.com/FriendsOfFlarum/moderator-warnings) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-moderator-warnings/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-warnings/fi/) |
| [`fof/move-posts`](https://github.com/FriendsOfFlarum/move-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-move-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-move-posts/fi/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/fi/) |
| [`fof/oauth`](https://github.com/FriendsOfFlarum/oauth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-oauth/fi/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-online-users-widget/fi/) |
| [`fof/open-collective`](https://github.com/FriendsOfFlarum/open-collective) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-open-collective/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-open-collective/fi/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/fi/) |
| [`fof/passport`](https://github.com/FriendsOfFlarum/passport) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-passport/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-passport/fi/) |
| [`fof/photoswipe`](https://github.com/FriendsOfFlarum/photoswipe) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-photoswipe/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-photoswipe/fi/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/fi/) |
| [`fof/pretty-mail`](https://github.com/FriendsOfFlarum/pretty-mail) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-pretty-mail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pretty-mail/fi/) |
| [`fof/prevent-necrobumping`](https://github.com/FriendsOfFlarum/prevent-necrobumping) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-prevent-necrobumping/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-prevent-necrobumping/fi/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-profile-image-crop/fi/) |
| [`fof/pwned-passwords`](https://github.com/FriendsOfFlarum/pwned-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-pwned-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pwned-passwords/fi/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/fi/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/fi/) |
| [`fof/rich-text`](https://github.com/FriendsOfFlarum/rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-rich-text/fi/) |
| [`fof/secure-https`](https://github.com/FriendsOfFlarum/secure-https) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-secure-https/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-secure-https/fi/) |
| [`fof/sentry`](https://github.com/FriendsOfFlarum/sentry) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-sentry/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sentry/fi/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/fi/) |
| [`fof/sitemap`](https://github.com/FriendsOfFlarum/sitemap) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-sitemap/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-sitemap/fi/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/fi/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/fi/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/fi/) |
| [`fof/synopsis`](https://github.com/FriendsOfFlarum/synopsis) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-synopsis/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-synopsis/fi/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/fi/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/fi/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/fi/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/fi/) |
| [`fof/usercard-stats`](https://github.com/FriendsOfFlarum/usercard-stats) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-usercard-stats/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-usercard-stats/fi/) |
| [`fof/username-request`](https://github.com/FriendsOfFlarum/username-request) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-username-request/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-username-request/fi/) |
| [`fof/webhooks`](https://github.com/FriendsOfFlarum/webhooks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/fof-webhooks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-webhooks/fi/) |

<!-- fof-extensions-list-stop -->

### Community extensions

<!-- various-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/fi/) |
| [`acpl/my-tags`](https://github.com/android-com-pl/my-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/acpl-my-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-my-tags/fi/) |
| [`akr/chevereto`](https://github.com/AKR-Developers/flarum-chevereto) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/akr-chevereto/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/akr-chevereto/fi/) |
| [`annonny/flarum-dice`](https://github.com/mizhiyugan529/flarum-dice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/annonny-dice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/annonny-dice/fi/) |
| [`antoinefr/flarum-ext-money`](https://github.com/AntoineFr/flarum-ext-money) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/antoinefr-money/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/antoinefr-money/fi/) |
| [`archlinux-de/flarum-click-image`](https://github.com/archlinux-de/flarum-click-image) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/archlinux-de-click-image/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/archlinux-de-click-image/fi/) |
| [`askvortsov/flarum-article-series`](https://github.com/askvortsov1/flarum-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-article-series/fi/) |
| [`askvortsov/flarum-auto-moderator`](https://github.com/askvortsov1/flarum-automod) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-auto-moderator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-auto-moderator/fi/) |
| [`askvortsov/flarum-help-tags`](https://github.com/askvortsov1/flarum-help-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-help-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-help-tags/fi/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/fi/) |
| [`askvortsov/flarum-pwa`](https://github.com/askvortsov1/flarum-pwa) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-pwa/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-pwa/fi/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/fi/) |
| [`blomstra/conversations`](https://github.com/blomstra/flarum-ext-conversations) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-conversations/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-conversations/fi/) |
| [`blomstra/flag-duplicates`](https://github.com/blomstra/flarum-ext-flag-duplicate) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-flag-duplicates/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-flag-duplicates/fi/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/fi/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/fi/) |
| [`blomstra/oauth-slack`](https://github.com/blomstra/flarum-ext-oauth-slack) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-oauth-slack/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-oauth-slack/fi/) |
| [`blomstra/secondary-tags-toggler`](https://github.com/blomstra/flarum-ext-secondary-tags-toggler) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-secondary-tags-toggler/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-secondary-tags-toggler/fi/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/fi/) |
| [`blomstra/welcome-login`](https://github.com/blomstra/flarum-ext-welcome-login) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-welcome-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-welcome-login/fi/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/fi/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/fi/) |
| [`clarkwinkelmann/flarum-ext-composer-page`](https://github.com/clarkwinkelmann/flarum-ext-composer-page) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-composer-page/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-composer-page/fi/) |
| [`clarkwinkelmann/flarum-ext-create-user-modal`](https://github.com/clarkwinkelmann/flarum-ext-create-user-modal) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-create-user-modal/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-create-user-modal/fi/) |
| [`clarkwinkelmann/flarum-ext-default-image-alt`](https://github.com/clarkwinkelmann/flarum-ext-default-image-alt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-default-image-alt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-default-image-alt/fi/) |
| [`clarkwinkelmann/flarum-ext-discussion-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-discussion-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-discussion-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-discussion-bookmarks/fi/) |
| [`clarkwinkelmann/flarum-ext-editable-user-attributes`](https://github.com/clarkwinkelmann/flarum-ext-editable-user-attributes) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-editable-user-attributes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-editable-user-attributes/fi/) |
| [`clarkwinkelmann/flarum-ext-email-as-display-name`](https://github.com/clarkwinkelmann/flarum-ext-email-as-display-name) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-email-as-display-name/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-email-as-display-name/fi/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/fi/) |
| [`clarkwinkelmann/flarum-ext-first-post-approval`](https://github.com/clarkwinkelmann/flarum-ext-first-post-approval) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-first-post-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-first-post-approval/fi/) |
| [`clarkwinkelmann/flarum-ext-follow-tags-prompt`](https://github.com/clarkwinkelmann/flarum-ext-follow-tags-prompt) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-follow-tags-prompt/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-follow-tags-prompt/fi/) |
| [`clarkwinkelmann/flarum-ext-group-invitation`](https://github.com/clarkwinkelmann/flarum-ext-group-invitation) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-group-invitation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-invitation/fi/) |
| [`clarkwinkelmann/flarum-ext-group-list`](https://github.com/clarkwinkelmann/flarum-ext-group-list) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-group-list/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-group-list/fi/) |
| [`clarkwinkelmann/flarum-ext-ipsum-autocomplete`](https://github.com/clarkwinkelmann/flarum-ext-ipsum-autocomplete) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-ipsum-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-ipsum-autocomplete/fi/) |
| [`clarkwinkelmann/flarum-ext-likes-received`](https://github.com/clarkwinkelmann/flarum-ext-likes-received) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-likes-received/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-likes-received/fi/) |
| [`clarkwinkelmann/flarum-ext-mass-actions`](https://github.com/clarkwinkelmann/flarum-ext-mass-actions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-mass-actions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-mass-actions/fi/) |
| [`clarkwinkelmann/flarum-ext-meilisearch-dashboard`](https://github.com/clarkwinkelmann/flarum-ext-meilisearch-dashboard) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-meilisearch-dashboard/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-meilisearch-dashboard/fi/) |
| [`clarkwinkelmann/flarum-ext-passwordless`](https://github.com/clarkwinkelmann/flarum-ext-passwordless) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-passwordless/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-passwordless/fi/) |
| [`clarkwinkelmann/flarum-ext-post-bookmarks`](https://github.com/clarkwinkelmann/flarum-ext-post-bookmarks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-post-bookmarks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-bookmarks/fi/) |
| [`clarkwinkelmann/flarum-ext-post-permissions`](https://github.com/clarkwinkelmann/flarum-ext-post-permissions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-post-permissions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-post-permissions/fi/) |
| [`clarkwinkelmann/flarum-ext-predefined-avatars`](https://github.com/clarkwinkelmann/flarum-ext-predefined-avatars) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-predefined-avatars/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-predefined-avatars/fi/) |
| [`clarkwinkelmann/flarum-ext-prominent-post-numbers`](https://github.com/clarkwinkelmann/flarum-ext-prominent-post-numbers) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-prominent-post-numbers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-prominent-post-numbers/fi/) |
| [`clarkwinkelmann/flarum-ext-reset-preferences`](https://github.com/clarkwinkelmann/flarum-ext-reset-preferences) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-reset-preferences/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-reset-preferences/fi/) |
| [`clarkwinkelmann/flarum-ext-roll-die`](https://github.com/clarkwinkelmann/flarum-ext-roll-die) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-roll-die/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-roll-die/fi/) |
| [`clarkwinkelmann/flarum-ext-see-past-first-post`](https://github.com/clarkwinkelmann/flarum-ext-see-past-first-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-see-past-first-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-see-past-first-post/fi/) |
| [`clarkwinkelmann/flarum-ext-selective-mediaembed`](https://github.com/clarkwinkelmann/flarum-ext-selective-mediaembed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-selective-mediaembed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-selective-mediaembed/fi/) |
| [`clarkwinkelmann/flarum-ext-shadow-ban`](https://github.com/clarkwinkelmann/flarum-ext-shadow-ban) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-shadow-ban/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-shadow-ban/fi/) |
| [`clarkwinkelmann/flarum-ext-status`](https://github.com/clarkwinkelmann/flarum-ext-status) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-status/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-status/fi/) |
| [`clarkwinkelmann/flarum-ext-sudo-mode`](https://github.com/clarkwinkelmann/flarum-ext-sudo-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-sudo-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-sudo-mode/fi/) |
| [`clarkwinkelmann/flarum-ext-translation-inspector`](https://github.com/clarkwinkelmann/flarum-ext-translation-inspector) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-translation-inspector/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-translation-inspector/fi/) |
| [`clarkwinkelmann/flarum-ext-who-read`](https://github.com/clarkwinkelmann/flarum-ext-who-read) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/clarkwinkelmann-who-read/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-who-read/fi/) |
| [`club-1/flarum-ext-content-permissions`](https://github.com/club-1/flarum-ext-content-permissions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/club-1-content-permissions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-content-permissions/fi/) |
| [`club-1/flarum-ext-cross-references`](https://github.com/club-1/flarum-ext-cross-references) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/club-1-cross-references/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-cross-references/fi/) |
| [`club-1/flarum-ext-server-side-highlight`](https://github.com/club-1/flarum-ext-server-side-highlight) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/club-1-server-side-highlight/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/club-1-server-side-highlight/fi/) |
| [`convo-extensions/flarum-ext-guest-posting`](https://github.com/convo-extensions/flarum-ext-guest-posting) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/convo-extensions-guest-posting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/convo-extensions-guest-posting/fi/) |
| [`convo-extensions/flarum-ext-quick-reply`](https://github.com/convo-extensions/flarum-ext-quick-reply) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/convo-extensions-quick-reply/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/convo-extensions-quick-reply/fi/) |
| [`datitisev/flarum-discussion-agree-message`](https://github.com/dsevillamartin/flarum-discussion-agree-message) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datitisev-discussion-agree-message/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-discussion-agree-message/fi/) |
| [`datitisev/flarum-post-galleries`](https://github.com/dsevillamartin/flarum-post-galleries) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datitisev-post-galleries/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-post-galleries/fi/) |
| [`datlechin/flarum-add-like-controls`](https://github.com/datlechin/flarum-add-like-controls) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-add-like-controls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-add-like-controls/fi/) |
| [`datlechin/flarum-bbcode-hide-content`](https://github.com/datlechin/flarum-bbcode-hide-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-bbcode-hide-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-bbcode-hide-content/fi/) |
| [`datlechin/flarum-birthdays`](https://github.com/datlechin/flarum-birthdays) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-birthdays/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-birthdays/fi/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/fi/) |
| [`datlechin/flarum-discussion-overview`](https://github.com/datlechin/flarum-discussion-overview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-discussion-overview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-discussion-overview/fi/) |
| [`datlechin/flarum-link-preview`](https://github.com/datlechin/flarum-link-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-link-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-link-preview/fi/) |
| [`datlechin/flarum-more-discussions`](https://github.com/datlechin/flarum-more-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-more-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-more-discussions/fi/) |
| [`datlechin/flarum-oauth-envato`](https://github.com/datlechin/flarum-oauth-envato) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-oauth-envato/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-oauth-envato/fi/) |
| [`datlechin/flarum-oauth-spotify`](https://github.com/datlechin/flarum-oauth-spotify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-oauth-spotify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-oauth-spotify/fi/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-posted-on/fi/) |
| [`datlechin/flarum-pronouns`](https://github.com/datlechin/flarum-pronouns) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-pronouns/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-pronouns/fi/) |
| [`datlechin/flarum-scroll-buttons`](https://github.com/datlechin/flarum-scroll-buttons) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-scroll-buttons/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-scroll-buttons/fi/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/fi/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/fi/) |
| [`datlechin/flarum-tag-passwords`](https://github.com/datlechin/flarum-tag-passwords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-tag-passwords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-tag-passwords/fi/) |
| [`datlechin/flarum-title-length`](https://github.com/datlechin/flarum-title-length) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-title-length/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-title-length/fi/) |
| [`datlechin/flarum-usercard-uid`](https://github.com/datlechin/flarum-usercard-uid) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-usercard-uid/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-usercard-uid/fi/) |
| [`datlechin/flarum-who-replied`](https://github.com/datlechin/flarum-who-replied) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datlechin-who-replied/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-who-replied/fi/) |
| [`davwheat/flarum-ext-share`](https://github.com/davwheat/flarum-ext-share) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/davwheat-share/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-share/fi/) |
| [`dem13n/discussion-cards`](https://github.com/Dem13n/discussion-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/dem13n-discussion-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-discussion-cards/fi/) |
| [`dem13n/topic-starter-label`](https://github.com/Dem13n/topic-starter-label) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/dem13n-topic-starter-label/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/dem13n-topic-starter-label/fi/) |
| [`flamarkt/backoffice`](https://github.com/flamarkt/backoffice) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flamarkt-backoffice/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-backoffice/fi/) |
| [`flamarkt/matomo`](https://github.com/flamarkt/matomo) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flamarkt-matomo/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-matomo/fi/) |
| [`flamarkt/taxonomies`](https://github.com/flamarkt/taxonomies) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flamarkt-taxonomies/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flamarkt-taxonomies/fi/) |
| [`flarumite/simple-spoilers`](https://github.com/flarumite/simple-spoilers) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flarumite-simple-spoilers/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarumite-simple-spoilers/fi/) |
| [`flectar/flarum-turnstile`](https://github.com/flectar/flarum-ext-turnstile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/flectar-turnstile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flectar-turnstile/fi/) |
| [`foskym/flarum-better-user-directory`](https://github.com/FoskyM/flarum-better-user-directory) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/foskym-better-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/foskym-better-user-directory/fi/) |
| [`ganuonglachanh/sonic`](https://github.com/ganuonglachanh/flarum-sonic) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ganuonglachanh-sonic/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ganuonglachanh-sonic/fi/) |
| [`gbcl/minecraft-oauth`](https://github.com/GBCLStudio/Flarum-MinecraftAuth) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/gbcl-minecraft-oauth/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gbcl-minecraft-oauth/fi/) |
| [`gbcl/userip`](https://github.com/GBCLStudio/UserIP) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/gbcl-userip/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gbcl-userip/fi/) |
| [`glowingblue/author-filter`](https://github.com/glowingblue/flarum-ext-author-filter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/glowingblue-author-filter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-author-filter/fi/) |
| [`glowingblue/password-strength`](https://github.com/glowingblue/flarum-ext-password-strength) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/glowingblue-password-strength/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/glowingblue-password-strength/fi/) |
| [`gtdxyz/flarum-ext-badges`](https://github.com/daocatt/flarum-ext-badges) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/gtdxyz-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-badges/fi/) |
| [`gtdxyz/flarum-ext-login`](https://github.com/daocatt/flarum-ext-login) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/gtdxyz-login/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/gtdxyz-login/fi/) |
| [`huseyinfiliz/flagify`](https://github.com/huseyinfiliz/flagify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/huseyinfiliz-flagify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-flagify/fi/) |
| [`huseyinfiliz/private-profile`](https://github.com/huseyinfiliz/private-profile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/huseyinfiliz-private-profile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-private-profile/fi/) |
| [`huseyinfiliz/sort-changer`](https://github.com/huseyinfiliz/sort-changer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/huseyinfiliz-sort-changer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/huseyinfiliz-sort-changer/fi/) |
| [`ianm/follow-users`](https://github.com/imorland/follow-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-follow-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-follow-users/fi/) |
| [`ianm/html-head`](https://github.com/imorland/html-head) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-html-head/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-html-head/fi/) |
| [`ianm/level-ranks`](https://github.com/imorland/level-ranks) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-level-ranks/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-level-ranks/fi/) |
| [`ianm/log-viewer`](https://github.com/imorland/flarum-ext-log-viewer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-log-viewer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-log-viewer/fi/) |
| [`ianm/oauth-amazon`](https://github.com/imorland/flarum-ext-oauth-amazon) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-oauth-amazon/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-amazon/fi/) |
| [`ianm/oauth-line`](https://github.com/imorland/flarum-ext-oauth-line) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-oauth-line/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-line/fi/) |
| [`ianm/oauth-reddit`](https://github.com/imorland/flarum-ext-oauth-reddit) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-oauth-reddit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-reddit/fi/) |
| [`ianm/oauth-twitch`](https://github.com/imorland/flarum-ext-oauth-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-oauth-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-oauth-twitch/fi/) |
| [`ianm/online-guests`](https://github.com/imorland/flarum-ext-online-guests-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-online-guests/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-online-guests/fi/) |
| [`ianm/syndication`](https://github.com/imorland/syndication) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ianm-syndication/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ianm-syndication/fi/) |
| [`justoverclock/be-active-user-indicator`](https://github.com/justoverclockl/active-user-indicator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-be-active-user-indicator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-be-active-user-indicator/fi/) |
| [`justoverclock/best-answer-badge`](https://github.com/justoverclockl/best-answer-badge) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-best-answer-badge/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-best-answer-badge/fi/) |
| [`justoverclock/broken-links-checker`](https://github.com/justoverclockl/broken-links-checker) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-broken-links-checker/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-broken-links-checker/fi/) |
| [`justoverclock/check-duplicate-discussions`](https://github.com/justoverclockl/check-duplicate-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-check-duplicate-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-check-duplicate-discussions/fi/) |
| [`justoverclock/composer-autocomplete`](https://github.com/justoverclockl/composer-autocomplete) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-composer-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-composer-autocomplete/fi/) |
| [`justoverclock/country-flags`](https://github.com/justoverclockl/country-flags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-country-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-country-flags/fi/) |
| [`justoverclock/custom-html-widget`](https://github.com/justoverclockl/custom-html-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-custom-html-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-custom-html-widget/fi/) |
| [`justoverclock/discussion-hero-showtags`](https://github.com/justoverclockl/discussion-hero-showtags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-discussion-hero-showtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-hero-showtags/fi/) |
| [`justoverclock/discussion-info`](https://github.com/justoverclockl/discussions-info) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-discussion-info/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-info/fi/) |
| [`justoverclock/edit-posts`](https://github.com/justoverclockl/edit-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-edit-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-edit-posts/fi/) |
| [`justoverclock/feautured-discussions-widget`](https://github.com/justoverclockl/feautured-discussions-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-feautured-discussions-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-feautured-discussions-widget/fi/) |
| [`justoverclock/first-visit-popup`](https://github.com/justoverclockl/first-visit-popup) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-first-visit-popup/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-first-visit-popup/fi/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/fi/) |
| [`justoverclock/flarum-ext-infocards`](https://github.com/justoverclockl/flarum-ext-infocards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-infocards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-infocards/fi/) |
| [`justoverclock/flarum-ext-keywords`](https://github.com/justoverclockl/flarum-ext-keywords) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-keywords/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-keywords/fi/) |
| [`justoverclock/flarum-ext-purify`](https://github.com/justoverclockl/flarum-ext-purify) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-purify/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-purify/fi/) |
| [`justoverclock/flarum-ext-pwgen`](https://github.com/justoverclockl/flarum-ext-pwgen) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-pwgen/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-pwgen/fi/) |
| [`justoverclock/flarum-ext-realtimecode`](https://github.com/justoverclockl/flarum-ext-realtimecode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-realtimecode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-realtimecode/fi/) |
| [`justoverclock/flarum-ext-socialcards`](https://github.com/justoverclockl/flarum-ext-socialcards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-socialcards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-socialcards/fi/) |
| [`justoverclock/flarum-ext-welcomebox`](https://github.com/justoverclockl/flarum-ext-welcomebox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-welcomebox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-welcomebox/fi/) |
| [`justoverclock/geo-weather`](https://github.com/justoverclockl/geo-weather) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-geo-weather/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-geo-weather/fi/) |
| [`justoverclock/hot-discussions`](https://github.com/justoverclockl/hot-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-hot-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions/fi/) |
| [`justoverclock/hot-discussions-cards`](https://github.com/justoverclockl/hot-discussions-cards) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-hot-discussions-cards/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hot-discussions-cards/fi/) |
| [`justoverclock/imdb-api`](https://github.com/justoverclockl/imdb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-imdb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-imdb-api/fi/) |
| [`justoverclock/last-post-useravatar`](https://github.com/justoverclockl/last-post-useravatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-last-post-useravatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-post-useravatar/fi/) |
| [`justoverclock/last-registered-users`](https://github.com/justoverclockl/last-registered-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-last-registered-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-registered-users/fi/) |
| [`justoverclock/last-tweet`](https://github.com/justoverclockl/last-tweet) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-last-tweet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-tweet/fi/) |
| [`justoverclock/last-users-posts`](https://github.com/justoverclockl/last-users-posts) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-last-users-posts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-last-users-posts/fi/) |
| [`justoverclock/og-meta-tag`](https://github.com/justoverclockl/og-meta-tag) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-og-meta-tag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-og-meta-tag/fi/) |
| [`justoverclock/popular-tags`](https://github.com/justoverclockl/popular-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-popular-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-popular-tags/fi/) |
| [`justoverclock/random-post`](https://github.com/justoverclockl/random-post) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-random-post/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-random-post/fi/) |
| [`justoverclock/staff-members-widget`](https://github.com/justoverclockl/staff-member-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-staff-members-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-staff-members-widget/fi/) |
| [`justoverclock/theaudiodb-api`](https://github.com/justoverclockl/theaudiodb-api) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-theaudiodb-api/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-theaudiodb-api/fi/) |
| [`justoverclock/thread-read-time`](https://github.com/justoverclockl/thread-read-time) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-thread-read-time/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-thread-read-time/fi/) |
| [`justoverclock/user-pc-specs`](https://github.com/justoverclockl/user-pc-specs) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-user-pc-specs/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-pc-specs/fi/) |
| [`justoverclock/user-statistics`](https://github.com/justoverclockl/user-statistics) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-user-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-user-statistics/fi/) |
| [`justoverclock/users-map-location`](https://github.com/justoverclockl/users-map-location) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-users-map-location/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-users-map-location/fi/) |
| [`justoverclock/youtube-video-feed`](https://github.com/justoverclockl/youtube-video-feed) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-youtube-video-feed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-youtube-video-feed/fi/) |
| [`krombox/flarum-ext-oauth-wordpress`](https://github.com/krombox/flarum-ext-oauth-wordpress) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/krombox-oauth-wordpress/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/krombox-oauth-wordpress/fi/) |
| [`litalino/flarum-blog-article-series`](https://github.com/Litalino/flarum-blog-article-series) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/litalino-blog-article-series/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-blog-article-series/fi/) |
| [`litalino/flarum-top-bar`](https://github.com/Litalino/flarum-top-bar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/litalino-top-bar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/litalino-top-bar/fi/) |
| [`littlecxm/flarum-reply-to-see`](https://github.com/littlecxm/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/littlecxm-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/littlecxm-reply-to-see/fi/) |
| [`madeyedeer/avatar-tools`](https://github.com/MadEyeDeer/avatar-tools) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/madeyedeer-avatar-tools/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-avatar-tools/fi/) |
| [`madeyedeer/flarum-pallet-theme`](https://github.com/MadEyeDeer/flarum-pallet-theme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/madeyedeer-pallet-theme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/madeyedeer-pallet-theme/fi/) |
| [`malago/flarum-ext-fancybox`](https://github.com/malago86/flarum-ext-fancybox) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/malago-fancybox/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/malago-fancybox/fi/) |
| [`marchccc/flarum-ext-mentions-group-users`](https://github.com/Marchccc/flarum-ext-mentions-group-users) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/marchccc-mentions-group-users/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/marchccc-mentions-group-users/fi/) |
| [`matteociaroni/flarum-old-content`](https://github.com/matteociaroni/flarum-old-content) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/matteociaroni-old-content/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-old-content/fi/) |
| [`matteociaroni/flarum-public-suspensions`](https://github.com/matteociaroni/flarum-public-suspensions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/matteociaroni-public-suspensions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-public-suspensions/fi/) |
| [`mattoid/flarum-ext-store-auto-check-in`](https://github.com/Mattoids/flarum-ext-store-auto-check-in) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/mattoid-store-auto-check-in/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store-auto-check-in/fi/) |
| [`mattoid/flarum-ext-store-check-in`](https://github.com/Mattoids/flarum-ext-store-check-in) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/mattoid-store-check-in/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/mattoid-store-check-in/fi/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/fi/) |
| [`michaelbelgium/flarum-profile-views`](https://github.com/MichaelBelgium/flarum-profile-views) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/michaelbelgium-profile-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-profile-views/fi/) |
| [`miniflar/admin-notepad-widget`](https://github.com/miniflar/admin-notepad-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/miniflar-admin-notepad-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-admin-notepad-widget/fi/) |
| [`miniflar/top-like-givers-widget`](https://github.com/miniflar/top-like-givers-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/miniflar-top-like-givers-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/miniflar-top-like-givers-widget/fi/) |
| [`nearata/flarum-ext-cloudflare`](https://github.com/Nearata/flarum-ext-cloudflare) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-cloudflare/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-cloudflare/fi/) |
| [`nearata/flarum-ext-embed-twitch`](https://github.com/Nearata/flarum-ext-embed-twitch) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-embed-twitch/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-embed-twitch/fi/) |
| [`nearata/flarum-ext-maintenance-mode`](https://github.com/Nearata/flarum-ext-maintenance-mode) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-maintenance-mode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-maintenance-mode/fi/) |
| [`nearata/flarum-ext-password-strength-enforcer`](https://github.com/Nearata/flarum-ext-password-strength-enforcer) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-password-strength-enforcer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-password-strength-enforcer/fi/) |
| [`nearata/flarum-ext-related-discussions`](https://github.com/Nearata/flarum-ext-related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-related-discussions/fi/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/fi/) |
| [`nearata/flarum-ext-tags-color-generator`](https://github.com/Nearata/flarum-ext-tags-color-generator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nearata-tags-color-generator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-tags-color-generator/fi/) |
| [`nosun/reply-to-see`](https://github.com/nosun/flarum-ext-reply2see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/nosun-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nosun-reply-to-see/fi/) |
| [`peruguitar/flarum-ext-user-portrait`](https://github.com/Anexsoft/peruguitar-flarum-ext-user-portrait) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/peruguitar-user-portrait/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/peruguitar-user-portrait/fi/) |
| [`ralkage/flarum-hcaptcha`](https://github.com/Ralkage/flarum-hcaptcha) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ralkage-hcaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ralkage-hcaptcha/fi/) |
| [`rehiy/flarum-reply-to-see`](https://github.com/rehiy/flarum-reply-to-see) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/rehiy-reply-to-see/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rehiy-reply-to-see/fi/) |
| [`rob006/flarum-ext-last-post-avatar`](https://github.com/rob006-software/flarum-ext-last-post-avatar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/rob006-last-post-avatar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/rob006-last-post-avatar/fi/) |
| [`serakoi/flarum-hideprofile`](https://github.com/ThatKoffe/flarum-hideprofile) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/serakoi-hideprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/serakoi-hideprofile/fi/) |
| [`shebaoting/flarum-repost`](https://github.com/shebaoting/flarum-repost) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/shebaoting-repost/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/shebaoting-repost/fi/) |
| [`startracex/flarum-dark`](https://github.com/startracex/flarum-dark) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/startracex-dark/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/startracex-dark/fi/) |
| [`swaggymacro/only-starter`](https://github.com/SwaggyMacro/OnlyStarter) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/swaggymacro-only-starter/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/swaggymacro-only-starter/fi/) |
| [`sycho/flarum-advanced-extension-categories`](https://github.com/SychO9/flarum-advanced-extension-categories) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/sycho-advanced-extension-categories/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-advanced-extension-categories/fi/) |
| [`sycho/flarum-private-facade`](https://github.com/SychO9/flarum-private-facade) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/sycho-private-facade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-private-facade/fi/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/fi/) |
| [`tokenjenny/flarum-ext-web3`](https://github.com/sijad/flarum-ext-web3) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/tokenjenny-web3/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/tokenjenny-web3/fi/) |
| [`webbinaro/flarum-affiliator`](https://github.com/eddiewebb/flarum-affiliator) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/webbinaro-affiliator/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-affiliator/fi/) |
| [`webbinaro/flarum-age-check`](https://github.com/eddiewebb/flarum-age-check) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/webbinaro-age-check/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-age-check/fi/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/fi/) |
| [`webbinaro/gpx-preview`](https://github.com/eddiewebb/flarum-gpx-preview) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/webbinaro-gpx-preview/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-gpx-preview/fi/) |
| [`widayn/flarum-avatar-cropper`](https://github.com/WiDayn/flarum-avatar-cropper) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/widayn-avatar-cropper/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/widayn-avatar-cropper/fi/) |
| [`xrh0905/oauth-microsoft`](https://github.com/xrh0905/flarum-ext-oauth-microsoft) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/xrh0905-oauth-microsoft/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xrh0905-oauth-microsoft/fi/) |
| [`xypp/store-auto-checkin`](https://github.com/zxy19/flarum-store-auto-checkin) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/xypp-store-auto-checkin/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-store-auto-checkin/fi/) |
| [`xypp/store-group`](https://github.com/zxy19/flarum-store-group) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/xypp-store-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/xypp-store-group/fi/) |
| [`ziiven/flarum-post-number`](https://github.com/Ziiven/flarum-post-number) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ziiven-post-number/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-post-number/fi/) |
| [`ziiven/view-history`](https://github.com/Ziiven/view-history) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/ziiven-view-history/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/ziiven-view-history/fi/) |

<!-- various-extensions-list-stop -->

### Premium extensions

<!-- premium-extensions-list-start -->

| Extension | Status |
| --- | --- |
| [`blomstra/readme`](https://flarum.org/extension/blomstra/readme) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-readme/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-readme/fi/) |
| [`blomstra/realtime`](https://flarum.org/extension/blomstra/realtime) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/blomstra-realtime/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-realtime/fi/) |
| [`datitisev/flarum-maintenance`](https://flarum.org/extension/datitisev/flarum-maintenance) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/datitisev-maintenance/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datitisev-maintenance/fi/) |
| [`justoverclock/discord-widget`](https://flarum.org/extension/justoverclock/discord-widget) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-discord-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discord-widget/fi/) |
| [`justoverclock/discussion-tags`](https://flarum.org/extension/justoverclock/discussion-tags) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-discussion-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-tags/fi/) |
| [`justoverclock/export-post-to-pdf`](https://flarum.org/extension/justoverclock/export-post-to-pdf) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-export-post-to-pdf/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-export-post-to-pdf/fi/) |
| [`justoverclock/related-discussions`](https://flarum.org/extension/justoverclock/related-discussions) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-related-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-related-discussions/fi/) |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/fi/) |
| [`kilowhat/flarum-ext-cimaise`](https://flarum.org/extension/kilowhat/flarum-ext-cimaise) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/kilowhat-cimaise/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-cimaise/fi/) |
| [`kilowhat/flarum-ext-formulaire`](https://flarum.org/extension/kilowhat/flarum-ext-formulaire) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/kilowhat-formulaire/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-formulaire/fi/) |
| [`kilowhat/flarum-ext-wordpress`](https://flarum.org/extension/kilowhat/flarum-ext-wordpress) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/kilowhat-wordpress/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/kilowhat-wordpress/fi/) |
| [`v17development/flarum-support`](https://flarum.org/extension/v17development/flarum-support) | [![Translation status](https://weblate.rob006.net/widgets/flarum/fi/v17development-support/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/v17development-support/fi/) |

<!-- premium-extensions-list-stop -->


## Credits

This language pack is part of the [Flarum translations collective](https://github.com/rob006-software/flarum-translations).

Translations of dates come from [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/fi.js).
