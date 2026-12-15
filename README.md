<div align="center">

<a href="https://agepac.org"><img src="public/apple-touch-icon.png" alt="AGEPAC" width="96" height="96"></a>

# agepac.org (legacy)

The former public-facing website of AGEPAC, started in 2021 and since integrated into the new platform.

**[Visit the website](https://agepac.org)** · **[Go to the active repository](https://github.com/clarkewing/agepac.org)**

</div>

> [!IMPORTANT]
> **This repository is archived and no longer maintained.**
>
> The site now lives in [`clarkewing/agepac.org`](https://github.com/clarkewing/agepac.org), and everything on [agepac.org](https://agepac.org) is deployed from there. Please open issues and pull requests in that repository.

> [!WARNING]
> **Don't deploy this code.** Its dependencies are frozen, no longer receive security updates and have known vulnerabilities. It is kept for historical reference only.

## What was here

The public pages of the AGEPAC website: the association and its team, the EPL selection process and training, press, and contact.

It was built with:

- [Laravel 9](https://laravel.com) and [Livewire 2](https://livewire.laravel.com)
- [Tailwind CSS 4](https://tailwindcss.com) and [Alpine.js 3](https://alpinejs.dev)
- [Vite 6](https://vite.dev)

<details>
<summary><strong>Running it locally, for reference</strong></summary>

<br>

You'll need PHP 8.1 or later, [Composer](https://getcomposer.org) and [Node.js](https://nodejs.org).

```bash
git clone https://github.com/clarkewing/agepac.org-legacy.git
cd agepac.org-legacy
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run build
php artisan serve
```

Then open <http://localhost:8000>.

</details>

## License

Released under the [MIT License](LICENSE).
