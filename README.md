# Filament: Deferred Tab Badges Re-render on Every Table Interaction

## Bug

Tab badges configured with `->deferBadge()` re-trigger their loading state (spinner) on every table interaction — sorting, searching, filtering, and pagination. This creates a visible loading loop where badges flash back to spinners after each action, even though the underlying counts haven't changed.

## Reproduce

```bash
git clone https://github.com/leek/filament-deferred-badge-bug.git
cd filament-deferred-badge-bug
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve
```

1. Login at http://localhost:8000/admin/login with `test@example.com` / `password`
2. Navigate to Posts
3. Observe: tab badges (All, Published, Draft) load correctly via deferred request
4. Click any sortable column header (e.g. "Title")
5. **Observe:** All tab badges show loading spinners again and re-fetch
6. This also happens when searching, applying filters, or paginating

## Expected Behavior

Deferred badges should only fetch once on initial page load (or tab change) and remain stable during table interactions like sorting, searching, and pagination.

## Environment

- Filament: v5.4.2
- Laravel: v12.56.0
- Livewire: v4.2.2
- PHP: 8.4.19
