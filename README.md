<!-- markdownlint-disable MD041 -->
<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://www.yiiframework.com/image/design/logo/yii3_full_for_dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="https://www.yiiframework.com/image/design/logo/yii3_full_for_light.svg">
        <img src="https://www.yiiframework.com/image/design/logo/yii3_full_for_dark.svg" alt="Yii Framework" width="80%">
    </picture>
    <h1 align="center">Locale URLs</h1>
    <br>
</p>
<!-- markdownlint-enable MD041 -->

<p align="center">
    <a href="https://github.com/yii2-extensions/localeurls/actions/workflows/build.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/yii2-extensions/localeurls/build.yml?style=for-the-badge&label=PHPUnit&logo=github" alt="PHPUnit">
    </a>
    <a href="https://codecov.io/github/yii2-extensions/localeurls" target="_blank">
        <img src="https://img.shields.io/codecov/c/github/yii2-extensions/localeurls.svg?style=for-the-badge&logo=codecov&logoColor=white&label=Coverage" alt="Coverage">
    </a>
    <a href="https://dashboard.stryker-mutator.io/reports/github.com/yii2-extensions/localeurls/main" target="_blank">
        <img src="https://img.shields.io/endpoint?style=for-the-badge&url=https%3A%2F%2Fbadge-api.stryker-mutator.io%2Fgithub.com%2Fyii2-extensions%2Flocaleurls%2Fmain" alt="Mutation Testing">
    </a>
    <a href="https://github.com/yii2-extensions/localeurls/actions/workflows/static.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/yii2-extensions/localeurls/static.yml?style=for-the-badge&label=PHPStan&logo=github" alt="PHPStan">
    </a>
</p>

<p align="center">
    <strong>Language detection, persistence, and locale-aware URLs for Yii2 applications</strong>
</p>

## Features

<picture>
    <source media="(min-width: 768px)" srcset="https://raw.githubusercontent.com/yii2-extensions/localeurls/main/docs/svgs/features.svg">
    <img src="https://raw.githubusercontent.com/yii2-extensions/localeurls/main/docs/svgs/features-mobile.svg" alt="Feature Overview" style="width: 100%;">
</picture>

## Quick start

### Installation

Install the package with Composer:

```bash
composer require yii2-extensions/localeurls:^0.2
```

The package has no assets and no bootstrap class. The
[Installation Guide](https://github.com/yii2-extensions/localeurls/blob/main/docs/installation.md) lists the
requirements.

### Usage

A storefront in four languages: English is the default language and has no code in the URL, Spanish accepts regional
variants, and German is published under the `deutsch` alias. The JSON API under `/api` has no language at all. Customers
sign in with an ActiveRecord identity that has a `language` column.

```php
<?php

declare(strict_types=1);

// config/web.php
use yii2\extensions\localeurls\{LanguageChangedEvent, UrlLanguageManager};

return [
    'language' => 'en',
    'components' => [
        // Replaces the URL manager of the application; nothing else has to be registered.
        'urlManager' => [
            'class' => UrlLanguageManager::class,
            // Every request starts from English, also in a long-running worker that keeps the application alive.
            'defaultLanguage' => 'en',
            // `es-*` accepts /es and regional URLs such as /es-mx; German is reachable as /deutsch only.
            'languages' => [
                'en',
                'es-*',
                'fr',
                'deutsch' => 'de',
            ],
            // Without a stored choice or a matching browser language, the `X-Geo-Country` header decides.
            'geoIpLanguageCountries' => [
                'de' => ['DEU', 'AUT'],
                'fr' => ['FRA'],
            ],
            // Route pattern => URL pattern: API URLs get no code, and API requests resolve no language.
            'ignoreLanguageUrlPatterns' => ['#^api/#' => '#^api/#'],
            'showScriptName' => false,
            'rules' => [
                '' => 'site/index',
                'product/<id:\d+>' => 'product/view',
                'api/orders' => 'api/order/index',
            ],
            // Optional. Raised when a language from the URL replaces the stored one: keep it on the customer record
            // too. `updateAttributes()` comes from ActiveRecord, so drop the handler for any other identity class.
            'on languageChanged' => static function (LanguageChangedEvent $event): void {
                Yii::$app->user->identity?->updateAttributes(['language' => $event->language]);
            },
        ],
    ],
];
```

The manager resolves the language before the request is routed, so the URL rules stay free of language codes:

| Request                                     | Result                                                               |
| ------------------------------------------- | -------------------------------------------------------------------- |
| `/es/product/42`                            | Runs in `es` and stores the choice in the session and a cookie.      |
| `/product/42` with `es` stored              | Redirects to `/es/product/42`.                                       |
| `/ES-mx/product/42`                         | Redirects to `/es-mx/product/42`, which runs in `es-MX`.             |
| `/deutsch/product/42`                       | Runs in `de`.                                                        |
| `/en/product/42`                            | Redirects to `/product/42` and stores English again.                 |
| `/product/42` with `Accept-Language: fr-CA` | Redirects to `/fr/product/42` on a first visit.                      |
| `/product/42` with `X-Geo-Country: AUT`     | Redirects to `/deutsch/product/42` when no browser language matches. |
| `/api/orders`                               | Runs in English: no redirect, no stored language.                    |

Created URLs follow the language of the request:

```php
use yii\helpers\Url;

// On /es/product/42?size=m the application language is `es`, and so is every URL.
Url::to(['/product/view', 'id' => 7]); // /es/product/7
Url::to(['/site/index']); // /es

// Another language: the alias replaces `de`, and a regional code is written in lowercase.
Url::to(['/product/view', 'id' => 7, 'language' => 'de']); // /deutsch/product/7
Url::to(['/product/view', 'id' => 7, 'language' => 'es-MX']); // /es-mx/product/7

// An ignored route gets no code.
Url::to(['/api/order/index']); // /api/orders

// Language switcher: the same page and query string in another language.
Url::current(['language' => 'fr']); // /fr/product/42?size=m

// The default language given explicitly links the URL that redirects to /product/42?size=m
// and resets the stored choice.
Url::current(['language' => 'en']); // /en/product/42?size=m
```

The [Usage Examples](https://github.com/yii2-extensions/localeurls/blob/main/docs/examples.md) build a complete language
switcher and the `hreflang` links for search engines. The
[Configuration Guide](https://github.com/yii2-extensions/localeurls/blob/main/docs/configuration.md) details
persistence, detection, redirects and the
[worker-mode requirements](https://github.com/yii2-extensions/localeurls/blob/main/docs/configuration.md#worker-mode)
for sessions, cookies and event handlers.

## Documentation

Practical guides and examples for language-aware URLs and worker isolation.

- 📚 [Installation Guide](https://github.com/yii2-extensions/localeurls/blob/main/docs/installation.md)
- ⚙️ [Configuration Guide](https://github.com/yii2-extensions/localeurls/blob/main/docs/configuration.md), including
  [worker mode](https://github.com/yii2-extensions/localeurls/blob/main/docs/configuration.md#worker-mode)
- 💡 [Usage Examples](https://github.com/yii2-extensions/localeurls/blob/main/docs/examples.md)
- 🔄 [Upgrade Guide](UPGRADE.md)
- 🧪 [Testing Guide](https://github.com/yii2-extensions/localeurls/blob/main/docs/testing.md)

The guides and the [API reference](https://yii2-framework.github.io/docs/extensions/localeurls/reference/) generated
from the PHPDoc in `src/` are published at <https://yii2-framework.github.io/docs/extensions/localeurls/>.

## AI assistance

AI agents: read the [documentation index](https://yii2-framework.github.io/docs/llms.txt) and fetch the Markdown version
of a page by appending `index.md` to its URL. The
[AI agents guide](https://yii2-framework.github.io/docs/project/ai-agents/) covers skill installation, client setup and
verification.

- 🤖 [`yii2-localeurls-configuration` skill](https://github.com/yii2-extensions/localeurls/blob/main/docs/agents.md):
  language URL aliases, default language, detection and persistence, canonical redirects, the `languageChanged` event,
  and request isolation in long-running workers.
- 🧭 [`yii2-framework` skill](https://yii2-framework.github.io/docs/guide/skills/yii2-framework/): Yii 22.0 application
  conventions.

The hosted documentation covers Yii 22.0. If it does not match the installed revision or is unavailable, use the
[repository guides](#documentation), the [skill source](skills/yii2-localeurls-configuration/SKILL.md), the source
PHPDoc and the [changelog](CHANGELOG.md).

## Package information

[![PHP](https://img.shields.io/badge/%3E%3D8.3-777BB4.svg?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/releases/8.3/en.php)
[![Yii 2.0.55+](https://img.shields.io/badge/%3E%3D2.0.55-0073AA.svg?style=for-the-badge&logo=yii&logoColor=white)](https://github.com/yiisoft/yii2/releases/tag/2.0.55)
[![Yii 22.0.x](https://img.shields.io/badge/22.0.x-0073AA.svg?style=for-the-badge&logo=yii&logoColor=white)](https://github.com/yiisoft/yii2/tree/22.0)
[![Latest Stable Version](https://img.shields.io/packagist/v/yii2-extensions/localeurls.svg?style=for-the-badge&logo=packagist&logoColor=white&label=Stable)](https://packagist.org/packages/yii2-extensions/localeurls)
[![Total Downloads](https://img.shields.io/packagist/dt/yii2-extensions/localeurls.svg?style=for-the-badge&logo=composer&logoColor=white&label=Downloads)](https://packagist.org/packages/yii2-extensions/localeurls)

## Project status

[![PHPStan Level Max](https://img.shields.io/badge/PHPStan-Level%20Max-4F5D95.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/yii2-extensions/localeurls/actions/workflows/static.yml)
[![Quality](https://img.shields.io/github/actions/workflow/status/yii2-extensions/localeurls/quality.yml?style=for-the-badge&label=Quality&logo=github)](https://github.com/yii2-extensions/localeurls/actions/workflows/quality.yml)
[![StyleCI](https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fgithub.styleci.io%2Frepos%2F711867018%2Fshield%3Fbranch%3Dmain&query=%2F%2F*%5Blocal-name%28%29%3D%27text%27%5D%5B2%5D&label=StyleCI&style=for-the-badge&logo=github&logoColor=white&color=4F5D95)](https://github.styleci.io/repos/711867018?branch=main)

## Security

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/yii2-extensions/localeurls/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/yii2-extensions/localeurls)
[![Zizmor](https://img.shields.io/github/actions/workflow/status/yii2-extensions/localeurls/security.yml?style=for-the-badge&label=Zizmor&logo=github)](https://github.com/yii2-extensions/localeurls/actions/workflows/security.yml)

## Built with AI

[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757.svg?style=for-the-badge&logo=claude&logoColor=white)](https://claude.com/claude-code)
[![Built with Codex](https://img.shields.io/badge/Built%20with-Codex-10A37F.svg?style=for-the-badge&logo=openaigym&logoColor=white)](https://openai.com/codex)
[![Reviewed by CodeRabbit](https://img.shields.io/badge/Reviewed%20by-CodeRabbit-FF570A.svg?style=for-the-badge&logo=coderabbit&logoColor=white)](https://www.coderabbit.ai)

## Our social networks

[![Follow on X](https://img.shields.io/badge/-Follow%20on%20X-1DA1F2.svg?style=for-the-badge&logo=x&logoColor=white&labelColor=000000)](https://x.com/Terabytesoftw)
[![Follow on Facebook](https://img.shields.io/badge/-Follow%20on%20Facebook-1877F2.svg?style=for-the-badge&logo=facebook&logoColor=white&labelColor=000000)](https://www.facebook.com/wilmer.arambula.9)
[![Join our Subreddit](https://img.shields.io/badge/-Join%20our%20Subreddit-FF4500.svg?style=for-the-badge&logo=reddit&logoColor=white&labelColor=000000)](https://www.reddit.com/r/Yii2/)
[![Join on Telegram](https://img.shields.io/badge/-Join%20on%20Telegram-26A5E4.svg?style=for-the-badge&logo=telegram&logoColor=white&labelColor=000000)](https://t.me/yii_framework_in_english)

## Credits

Original project: [`codemix/yii2-localeurls`](https://github.com/codemix/yii2-localeurls).

## License

[![License](https://img.shields.io/badge/License-BSD--3--Clause-brightgreen.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=555555)](LICENSE)
