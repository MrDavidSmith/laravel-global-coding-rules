# Laravel 13 — Global Coding, Performance & Security Rules

> **Purpose:** Single source of truth for writing NEW code and refactoring OLD code in this project.
> **For AI assistants (Claude):** Follow every rule below. If a rule conflicts with a request, say so before writing code. When editing old code, apply the "Refactor Protocol" (Section 12).

**Stack baseline:** Laravel 13 · PHP 8.3+ · MySQL 8 / PostgreSQL 15+ · Redis · Pest · Larastan · Pint
**Time:** Store and process all dates in **UTC**. Convert to user timezone only at the presentation layer.

---

## 0. Golden Rules (never break these)

1. **Thin controllers** — validate (Form Request) → authorize (Policy) → call Action/Service → return Resource/View. Max ~15 lines per method.
2. **Never trust input** — every request goes through a `FormRequest`. Never use `$request->all()` for writes; use `$request->validated()` / `safe()`.
3. **Every write action is authorized** via Policy / Gate. No authorization = bug.
4. **No N+1 queries** — eager load relations. Lazy loading throws in non-production.
5. **No raw SQL with string concatenation.** Ever.
6. **No secrets in code or Git.** Only `.env` → `config/*.php` → `config('x.y')`. Never call `env()` outside `config/`.
7. **`declare(strict_types=1);`** at the top of every PHP file.
8. **Every multi-step write is atomic and safe to retry** — `DB::transaction()` + idempotency + side effects after commit (Section 17).
9. **Code must pass:** `pint --test`, `phpstan` (Larastan level 8+), `pest` before merge.

---

## 1. Project Structure

```
app/
├── Actions/            # Single-purpose business operations (CreateOrderAction)
├── Data/               # DTOs (readonly classes)
├── Enums/              # Backed enums (OrderStatus, UserRole)
├── Events/ Listeners/
├── Exceptions/         # Domain exceptions
├── Http/
│   ├── Controllers/    # Thin; Api/ and Web/ subfolders
│   ├── Middleware/
│   ├── Requests/       # FormRequests — validation + authorize()
│   └── Resources/      # API Resources — output shaping
├── Jobs/               # Queued work (emails, reports, external calls)
├── Models/             # Eloquent: relations, casts, scopes ONLY
├── Policies/
├── Providers/
├── Services/           # External integrations (PaymentGateway, SmsService)
└── Support/            # Small helpers / value objects
```

**Placement rules**

| Logic type | Goes in |
|---|---|
| Validation | `FormRequest` |
| Authorization | `Policy` / `Gate` |
| Business operation (1 use case) | `Action` (one public `handle()` / `execute()`) |
| Third-party API wrapper | `Service` behind an interface |
| Query reuse | Model **local scope** or query builder class |
| Output formatting | `JsonResource` |
| Slow / non-blocking work | `Job` (queued) |
| Constants / statuses | `enum` |

> **Repository pattern:** Do NOT wrap Eloquent in repositories by default (KISS). Use a repository only when you genuinely swap data sources or need a complex query object.

---

## 2. PHP & Code Style

- PSR-12 via **Laravel Pint** (`./vendor/bin/pint`).
- Typed everything: parameters, return types, properties. No `mixed` unless unavoidable.
- Prefer `readonly` classes/properties for DTOs and Actions.
- Use constructor property promotion and dependency injection — no `new` for services, no facades inside domain classes when injection is easy.
- Use backed `enum`s instead of magic strings/ints.
- Early returns over nested `if`. Max nesting depth: 2.
- Methods ≤ 20 lines, classes single responsibility.
- Names: `PascalCase` classes, `camelCase` methods/vars, `snake_case` DB columns, plural table names.
- Comments only for *why*, never for *what*.
- No `dd()`, `dump()`, `var_dump()`, `ray()` in committed code.

---

## 3. Reference Implementation (copy this pattern)

### Route
```php
Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
    Route::apiResource('orders', OrderController::class)->only(['index', 'store', 'show']);
});
```

### FormRequest
```php
<?php
declare(strict_types=1);

namespace App\Http\Requests;

use App\Models\Order;
use Illuminate\Foundation\Http\FormRequest;

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Order::class);
    }

    public function rules(): array
    {
        return [
            'product_id' => ['required', 'integer', 'exists:products,id'],
            'quantity'   => ['required', 'integer', 'min:1', 'max:100'],
            'note'       => ['nullable', 'string', 'max:500'],
        ];
    }
}
```

### DTO
```php
<?php
declare(strict_types=1);

namespace App\Data;

final readonly class OrderData
{
    public function __construct(
        public int $productId,
        public int $quantity,
        public ?string $note,
    ) {}

    public static function fromRequest(\App\Http\Requests\StoreOrderRequest $request): self
    {
        $v = $request->validated();
        return new self((int) $v['product_id'], (int) $v['quantity'], $v['note'] ?? null);
    }
}
```

### Action
```php
<?php
declare(strict_types=1);

namespace App\Actions;

use App\Data\OrderData;
use App\Models\{Order, Product, User};
use App\Jobs\SendOrderConfirmation;
use Illuminate\Support\Facades\DB;

final readonly class CreateOrderAction
{
    public function handle(User $user, OrderData $data): Order
    {
        $order = DB::transaction(function () use ($user, $data): Order {
            $product = Product::whereKey($data->productId)->lockForUpdate()->firstOrFail();

            abort_if($product->stock < $data->quantity, 422, 'Insufficient stock.');

            $product->decrement('stock', $data->quantity);

            return $user->orders()->create([
                'product_id' => $product->id,
                'quantity'   => $data->quantity,
                'total'      => $product->price * $data->quantity,
                'note'       => $data->note,
            ]);
        });

        SendOrderConfirmation::dispatch($order)->afterCommit();

        return $order;
    }
}
```

### Controller
```php
<?php
declare(strict_types=1);

namespace App\Http\Controllers\Api;

use App\Actions\CreateOrderAction;
use App\Data\OrderData;
use App\Http\Controllers\Controller;
use App\Http\Requests\StoreOrderRequest;
use App\Http\Resources\OrderResource;
use App\Models\Order;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

final class OrderController extends Controller
{
    public function index(): AnonymousResourceCollection
    {
        $orders = request()->user()->orders()
            ->select(['id', 'product_id', 'quantity', 'total', 'created_at'])
            ->with('product:id,name')
            ->latest()
            ->cursorPaginate(20);

        return OrderResource::collection($orders);
    }

    public function store(StoreOrderRequest $request, CreateOrderAction $action): OrderResource
    {
        return new OrderResource($action->handle($request->user(), OrderData::fromRequest($request)));
    }

    public function show(Order $order): OrderResource
    {
        $this->authorize('view', $order);

        return new OrderResource($order->load('product:id,name'));
    }
}
```

### Model
```php
final class Order extends Model
{
    protected $fillable = ['product_id', 'quantity', 'total', 'note', 'status'];

    protected $hidden = [];

    protected function casts(): array
    {
        return [
            'status' => OrderStatus::class,
            'total'  => 'decimal:2',
        ];
    }

    public function product(): BelongsTo { return $this->belongsTo(Product::class); }

    public function scopePaid(Builder $q): void { $q->where('status', OrderStatus::Paid); }
}
```

---

## 4. AppServiceProvider — Mandatory Safety Defaults

```php
public function boot(): void
{
    $isProd = $this->app->isProduction();

    // Throws on lazy loading, missing attributes, silently discarded fillable (dev/test)
    Model::shouldBeStrict(! $isProd);

    // Block migrate:fresh / db:wipe etc. in production
    DB::prohibitDestructiveCommands($isProd);

    // Force HTTPS URLs in production
    if ($isProd) {
        URL::forceHttps();
    }

    // Immutable dates prevent accidental mutation bugs
    Date::use(CarbonImmutable::class);

    // Rate limiters
    RateLimiter::for('api', fn (Request $r) =>
        Limit::perMinute(60)->by($r->user()?->id ?: $r->ip()));

    RateLimiter::for('login', fn (Request $r) =>
        Limit::perMinute(5)->by(strtolower((string) $r->input('email')).'|'.$r->ip()));
}
```

Log slow queries in non-production:
```php
if (! $isProd) {
    DB::whenQueryingForLongerThan(500, fn ($conn) => Log::warning('Slow queries', ['conn' => $conn->getName()]));
}
```

---

## 5. Database & Eloquent Performance Rules

| Rule | ✅ Do | ❌ Don't |
|---|---|---|
| Eager loading | `->with('author:id,name')` | Access relation inside loop |
| Column selection | `->select(['id','name'])` | `SELECT *` on wide tables |
| Counting | `->withCount('comments')` | `$post->comments->count()` |
| Existence | `->exists()` | `->count() > 0` / `->first()` |
| Large sets | `->chunkById(1000)` / `->lazyById()` | `->get()` on 100k rows |
| Pagination | `cursorPaginate()` for big/infinite lists | `offset` on large tables |
| Bulk insert | `Model::insert([...])` / `upsert()` | `create()` in a loop |
| Bulk update | `->whereIn(...)->update([...])` | `save()` in a loop |
| Aggregates | `->sum()`, `->avg()` in DB | Load then sum in PHP |
| Transactions | `DB::transaction()` for multi-write | Partial writes on failure |
| Race conditions | `lockForUpdate()` / atomic `increment()` | Read → modify → save |

**Indexes:** Every foreign key, every column in `WHERE`, `ORDER BY`, `JOIN`. Composite index order = equality columns first, then range/sort.

**Migrations:** Always reversible `down()`. Use `foreignId()->constrained()->cascadeOnDelete()` (or `restrictOnDelete()` deliberately). Never edit a migration already run in production — create a new one.

---

## 6. Caching & Application Performance

- Cache expensive reads: `Cache::flexible('key', [300, 600], fn () => ...)` (stale-while-revalidate) or `Cache::remember()`.
- Cache keys are namespaced: `"user:{$id}:dashboard"`. Invalidate in model events / observers.
- Use **Redis** for cache, sessions, queues in production (not `file`/`database` at scale).
- Anything > ~200 ms that the user doesn't need to wait for → **queued Job** (mail, PDF, webhooks, imports).
- Jobs: set `$tries`, `$backoff`, `$timeout`; implement `ShouldBeUnique` where duplicates are harmful; use `->afterCommit()`.
- HTTP client: always set `->timeout(10)->retry(3, 200)`; never call external APIs in a loop synchronously — use `Http::pool()`.
- Use `Concurrency::run([...])` for independent parallel tasks.
- API responses: return `JsonResource` with only required fields.

**Deployment commands (every deploy):**
```bash
composer install --no-dev --optimize-autoloader --classmap-authoritative
php artisan optimize          # config, routes, views, events cache
php artisan migrate --force
php artisan queue:restart
```
- Enable **OPcache** (`opcache.validate_timestamps=0` in production) and preloading.
- Consider **Laravel Octane** (FrankenPHP/Swoole) for high-traffic APIs — then never store request state in static/singleton properties.

---

## 7. Security Rules (OWASP-aligned)

> **Reality check:** No system is "100% unhackable". The goal is defense in depth: every layer assumes the previous one may fail.

### 7.1 Server & Code Exposure (prevents direct access to code/data)
- Web server document root MUST point to **`/public` only**. Project root, `.env`, `storage/`, `vendor/`, `.git/` must never be web-reachable.
- Block dotfiles in Nginx: `location ~ /\.(?!well-known) { deny all; }`
- `APP_DEBUG=false` and `APP_ENV=production` in production — debug mode leaks env vars and stack traces.
- Never deploy `.git` to the web server; never commit `.env`.
- File permissions: code `644/755` owned by deploy user; only `storage/` and `bootstrap/cache/` writable by web user.
- Disable/remove Telescope, Debugbar, Horizon/Pulse dashboards in production or protect them with a `viewX` Gate.
- Run `composer audit` and `npm audit` in CI; update dependencies regularly.
- Keep PHP, Laravel, OS packages patched.
- Database user has **least privilege** (no `GRANT`, `DROP` for app user); DB not exposed to public internet.
- SSH: key-only login, no root login, firewall (only 80/443/22-from-allowlist).

### 7.2 Input & Injection
- Validate everything with explicit rules (type, size, format, `exists`, `in:` / `Rule::enum`).
- Mass assignment: `$fillable` whitelist on every model. Never `$guarded = []`. Never `Model::create($request->all())`.
- SQL: Eloquent / query builder bindings only. If raw is unavoidable: `DB::select('... where id = ?', [$id])`, `whereRaw('x = ?', [$v])`.
- Never put user input into `orderBy()`, column names or `DB::raw()` — whitelist instead:
  ```php
  $sort = in_array($request->sort, ['name', 'created_at'], true) ? $request->sort : 'created_at';
  ```
- Never pass user input to `exec`, `shell_exec`, `eval`, `unserialize`, `include`, or `Storage::path()` without strict whitelisting.

### 7.3 Output / XSS
- Blade: always `{{ $var }}`. `{!! !!}` only for content sanitized server-side (e.g. HTML Purifier) — document why.
- Never inject user data into inline `<script>`; use `@js($data)` or `Js::from()`.
- Set a Content-Security-Policy (see 7.7).

### 7.4 Authentication
- Use **Laravel Sanctum** (SPA/mobile/API tokens) or Passport only if OAuth2 server is required. Use starter kits / Fortify — do not hand-roll auth.
- Passwords: `Hash::make()` (bcrypt/argon2id), validation `Password::min(12)->letters()->mixedCase()->numbers()->symbols()->uncompromised()`.
- Rate-limit login, register, password reset, OTP endpoints (`throttle:login`).
- Regenerate session on login (`$request->session()->regenerate()`), invalidate on logout.
- Offer 2FA for admin/privileged accounts.
- API tokens: scoped abilities, expiration set (`sanctum.expiration`), revoke on logout/password change.

### 7.5 Authorization
- Every model has a **Policy**; every controller action calls `authorize()` / FormRequest `authorize()` / `->can()` middleware.
- Prevent **IDOR**: always scope queries to the owner — `$request->user()->orders()->findOrFail($id)` rather than `Order::findOrFail($id)`.
- Use UUID/ULID (`HasUlids`) for publicly exposed IDs where enumeration matters.
- Admin routes: separate route group + middleware + Gate check.

### 7.6 Sessions, Cookies, CSRF
- `SESSION_SECURE_COOKIE=true`, `SESSION_HTTP_ONLY=true`, `SESSION_SAME_SITE=lax` (or `strict`), `SESSION_ENCRYPT=true`.
- CSRF protection stays enabled for all web routes; only exclude verified webhook routes (and verify their signatures).

### 7.7 Security Headers Middleware
```php
final class SecurityHeaders
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        $response->headers->add([
            'X-Content-Type-Options'    => 'nosniff',
            'X-Frame-Options'           => 'DENY',
            'Referrer-Policy'           => 'strict-origin-when-cross-origin',
            'Permissions-Policy'        => 'camera=(), microphone=(), geolocation=()',
            'Strict-Transport-Security' => 'max-age=31536000; includeSubDomains; preload',
            'Content-Security-Policy'   => "default-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'self'",
        ]);
        $response->headers->remove('X-Powered-By');

        return $response;
    }
}
```
Register globally in `bootstrap/app.php`. Also set `expose_php = Off` in `php.ini` and `server_tokens off;` in Nginx.

### 7.8 File Uploads
- Validate: `['file', 'mimes:jpg,png,pdf', 'max:5120']` (also check `mimetypes:`).
- Store on a **private** disk (`storage/app/private` or S3 private); serve via controller with authorization or `temporarySignedRoute()` / `Storage::temporaryUrl()`.
- Never use the client filename — use `$file->store()` / `hashName()`.
- Never store uploads inside `/public` with execute permission.

### 7.9 Data Protection
- Sensitive columns (national ID, tokens, API keys) → `'encrypted'` cast.
- `$hidden` on models for `password`, `remember_token`, secrets.
- API Resources expose only explicit fields — never return a raw model.
- Never log passwords, tokens, card data, full request bodies. Use `#[\SensitiveParameter]` on sensitive function params.
- Signed URLs (`URL::temporarySignedRoute`) for email links, downloads, unsubscribe.
- Backups encrypted and tested for restore.
- Rotate `APP_KEY` only with `APP_PREVIOUS_KEYS` set.

### 7.10 API Specific
> Full API rules are in **Section 15**.

- CORS: explicit `allowed_origins` in `config/cors.php` — never `*` with credentials.
- Rate-limit every API route group.
- Version APIs (`/api/v1`).
- Consistent error format; never return stack traces or SQL errors to clients.
- Verify webhook signatures (HMAC) before processing.

---

## 8. Error Handling & Logging

- Configure in `bootstrap/app.php` `->withExceptions()`: map domain exceptions to HTTP responses.
- Throw specific domain exceptions (`InsufficientStockException`), not generic `Exception`.
- Use `report()` for errors you handle but want logged.
- Structured logs with context: `Log::error('Payment failed', ['order_id' => $id])`.
- Daily log rotation; ship logs to a central system in production.
- Never swallow exceptions with empty `catch`.

---

## 9. Testing

- **Pest** for all tests. Feature tests for every endpoint: success, validation failure, unauthorized (401), forbidden (403), not-found (404).
- Use `RefreshDatabase` / `LazilyRefreshDatabase`, factories, and `Http::fake()`, `Queue::fake()`, `Mail::fake()`.
- Use `Http::preventStrayRequests()` in tests.
- Test authorization explicitly: user A cannot read/update user B's resource.
- Minimum coverage target for Actions & Policies: 80%+.
- Architecture tests:
  ```php
  arch()->preset()->laravel();
  arch()->preset()->security();
  arch('no debug')->expect(['dd', 'dump', 'ray', 'var_dump'])->not->toBeUsed();
  arch('strict')->expect('App')->toUseStrictTypes();
  ```

---

## 10. Tooling (CI must pass all)

```bash
./vendor/bin/pint --test                 # code style
./vendor/bin/phpstan analyse --level=8   # Larastan static analysis
./vendor/bin/rector --dry-run            # automated refactor/upgrade checks
./vendor/bin/pest --parallel             # tests
composer audit                           # dependency vulnerabilities
```

---

## 11. Production `.env` Checklist

```
APP_ENV=production
APP_DEBUG=false
APP_URL=https://your-domain.com
LOG_LEVEL=warning
SESSION_DRIVER=redis
SESSION_SECURE_COOKIE=true
SESSION_ENCRYPT=true
CACHE_STORE=redis
QUEUE_CONNECTION=redis
BCRYPT_ROUNDS=12
```

---

## 12. Refactor Protocol (for editing OLD code)

When asked to modify existing code, the AI/developer MUST:

1. **Read first** — understand current behavior; do not change behavior unless asked.
2. **Flag issues** found (security > bugs > performance > style), even if not asked.
3. **Write/confirm a test** that covers current behavior before refactoring when possible.
4. Refactor in this order:
   1. Move validation → `FormRequest`
   2. Add authorization → `Policy`
   3. Fix N+1 / unbounded queries
   4. Extract business logic → `Action`
   5. Replace magic values → `enum` / config
   6. Add types + `strict_types`
   7. Replace model output → `JsonResource`
5. Keep changes small and reviewable; one concern per commit.
6. Output: the changed code + a short table of what changed and why.

---

## 13. Code Review Checklist (every PR)

- [ ] Input validated by FormRequest; `validated()` used
- [ ] Authorization via Policy/Gate; queries scoped to owner (no IDOR)
- [ ] No raw SQL with user input; no user input in `orderBy`/columns
- [ ] No `{!! !!}` with unsanitized data
- [ ] No N+1 (eager loading), no unbounded `get()`
- [ ] Indexes exist for new query patterns
- [ ] Multi-step writes wrapped in `DB::transaction(..., attempts: 3)`; no swallowed exceptions inside
- [ ] No external API/mail/file calls inside transactions; side effects run after commit (Section 17)
- [ ] Rollback test + idempotent retry test exist for multi-step writes
- [ ] Race conditions handled (`lockForUpdate` / atomic update)
- [ ] Slow work queued
- [ ] No secrets, `env()` outside config, or debug calls
- [ ] Sensitive data hidden/encrypted, not logged
- [ ] Tests added (happy path + 403/422)
- [ ] Payment code follows the Section 16.11 checklist
- [ ] Pint, Larastan, Pest, composer audit pass

---

## 14. Instructions for Claude (paste with each request)

> "Follow `LARAVEL_RULES.md`. Use Laravel 13 / PHP 8.3+ idioms. Lead with working code. Put logic in the correct layer per Section 1. Apply security rules in Section 7, performance rules in Sections 5–6, for any API work the API rules in Section 15, for any payment code the Payment Gateway rules in Section 16, and for every write operation the Transaction & Broken-Request rules in Section 17. For existing code, follow the Refactor Protocol (Section 12) and list every security/performance issue you find in a table."

---

## 15. API Rules (REST / JSON)

> Applies to everything under `routes/api.php`. These rules extend Section 7.10.

### 15.1 Routing & Versioning
- All endpoints are versioned: `/api/v1/...`. Breaking changes → new version (`v2`), old version kept until clients migrate.
- Controllers live in `App\Http\Controllers\Api\V1\`; Resources in `App\Http\Resources\V1\`.
- Use `Route::apiResource()`; plural, kebab-case, noun-based URLs: `/api/v1/order-items/{orderItem}`. No verbs in URLs (`/getOrders` ❌).
- Nested routes max 1 level: `/orders/{order}/items` ✅, `/users/{u}/orders/{o}/items` ❌.
- Use `->scopeBindings()` on nested routes so a child must belong to its parent.

```php
// routes/api.php
Route::prefix('v1')->name('api.v1.')->group(function () {
    Route::post('auth/token', [AuthController::class, 'token'])->middleware('throttle:login');

    Route::middleware(['auth:sanctum', 'throttle:api'])->group(function () {
        Route::apiResource('orders', OrderController::class);
        Route::apiResource('orders.items', OrderItemController::class)->scopeBindings();
        Route::delete('auth/token', [AuthController::class, 'revoke']);
    });
});
```

### 15.2 Always Return JSON (never HTML errors)
```php
// bootstrap/app.php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->shouldRenderJsonWhen(
        fn (Request $request) => $request->is('api/*') || $request->expectsJson()
    );

    $exceptions->render(function (InsufficientStockException $e, Request $request) {
        return response()->json(['message' => $e->getMessage()], 422);
    });
})
```
- With `APP_DEBUG=false`, 500 errors return only `{"message": "Server Error"}`. Never return the exception message, SQL or a trace.

### 15.3 Response Format (consistent for every endpoint)

**Success** comes from `JsonResource` and always uses the `data` wrapper:
```json
{ "data": { "id": "01J...", "status": "paid", "total": "120.00", "created_at": "2026-11-23T10:15:00Z" } }
```
**Collection** is `{ "data": [...], "links": {...}, "meta": {...} }`, which paginated resources produce automatically.

**Error** uses the Laravel default shape and must never vary:
```json
{ "message": "The quantity field is required.", "errors": { "quantity": ["The quantity field is required."] } }
```

**Resource rules**
```php
final class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id'          => $this->id,
            'status'      => $this->status->value,
            'total'       => $this->total,
            'items_count' => $this->whenCounted('items'),
            'product'     => ProductResource::make($this->whenLoaded('product')),
            'can_cancel'  => $request->user()?->can('cancel', $this->resource),
            'created_at'  => $this->created_at?->toIso8601ZuluString(),
        ];
    }
}
```
- Never `return $model;` or `return Model::all();`. Always use a Resource, and list fields explicitly.
- Use `whenLoaded()` and `whenCounted()` so a resource never triggers a query.
- Dates are ISO 8601 UTC (`Z`). Money is a decimal string or integer minor units, never a float.
- Expose ULID/UUID instead of auto-increment IDs (`HasUlids`) when enumeration matters.

### 15.4 HTTP Status Codes

| Situation | Code |
|---|---|
| Read OK | `200` |
| Created | `201` (`->response()->setStatusCode(201)`) |
| Deleted / no body | `204` (`response()->noContent()`) |
| Queued / async accepted | `202` |
| Not authenticated | `401` |
| Authenticated but not allowed | `403` |
| Not found **or** not owned (hide existence) | `404` |
| Validation / business rule failed | `422` |
| Conflict / duplicate in progress | `409` |
| Rate limited | `429` (+ `Retry-After` header) |
| Server error | `500` (generic message only) |

### 15.5 Authentication (Sanctum Tokens)
- Mobile and third-party clients use Sanctum **personal access tokens** with **abilities** and **expiry**.
- First-party SPA on the same domain uses Sanctum **cookie/session** auth, not tokens stored in localStorage.

```php
// Issue token
$token = $user->createToken(
    name: $request->validated('device_name'),
    abilities: ['orders:read', 'orders:write'],
    expiresAt: now()->addDays(30),
)->plainTextToken;

return response()->json(['token' => $token, 'token_type' => 'Bearer'], 201);

// Revoke current token
$request->user()->currentAccessToken()->delete();
```

```php
// bootstrap/app.php: register ability middleware
->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'abilities' => \Laravel\Sanctum\Http\Middleware\CheckAbilities::class,
        'ability'   => \Laravel\Sanctum\Http\Middleware\CheckForAnyAbility::class,
    ]);
})

// Usage
Route::post('orders', [OrderController::class, 'store'])->middleware('abilities:orders:write');
```
- Set `'expiration'` in `config/sanctum.php`. Schedule `sanctum:prune-expired --hours=24` daily.
- Revoke all tokens on password change: `$user->tokens()->delete()`.
- Tokens are sent only in the `Authorization: Bearer` header, never in the query string.
- Abilities check the **token**. Policies check the **user**. Both are required.

### 15.6 Rate Limiting (per tier)
```php
RateLimiter::for('api', fn (Request $r) => $r->user()
    ? Limit::perMinute(120)->by($r->user()->id)
    : Limit::perMinute(30)->by($r->ip()));

RateLimiter::for('login', fn (Request $r) => [
    Limit::perMinute(5)->by(strtolower((string) $r->input('email')).'|'.$r->ip()),
    Limit::perHour(50)->by($r->ip()),
]);

RateLimiter::for('heavy', fn (Request $r) => Limit::perMinute(10)->by($r->user()?->id ?: $r->ip())); // exports, reports
```

### 15.7 Pagination, Filtering & Sorting
- Every list endpoint is paginated. Never return an unbounded collection.
- Cap `per_page`: `min((int) $request->integer('per_page', 20), 100)`.
- Use `cursorPaginate()` for large or infinite lists and `paginate()` only when total pages are needed.
- Filters and sorts are **whitelisted** and validated in the FormRequest:

```php
// IndexOrderRequest
public function rules(): array
{
    return [
        'status'   => ['nullable', Rule::enum(OrderStatus::class)],
        'sort'     => ['nullable', Rule::in(['created_at', '-created_at', 'total', '-total'])],
        'per_page' => ['nullable', 'integer', 'min:1', 'max:100'],
    ];
}

// Controller
$sort = $request->validated('sort', '-created_at');

$orders = $request->user()->orders()
    ->when($request->validated('status'), fn ($q, $s) => $q->where('status', $s))
    ->orderBy(ltrim($sort, '-'), str_starts_with($sort, '-') ? 'desc' : 'asc')
    ->with('product:id,name')
    ->cursorPaginate($request->integer('per_page', 20));
```
- For complex filtering, use `spatie/laravel-query-builder` with `allowedFilters` and `allowedSorts`. Never pass raw query params to the builder.

### 15.8 Idempotency (payments, orders, any non-repeatable POST)
Clients send an `Idempotency-Key: <uuid>` header. A retry of the same key replays the first response instead of creating a duplicate.

```php
final class EnsureIdempotency
{
    public function handle(Request $request, Closure $next): Response
    {
        $key = $request->header('Idempotency-Key');

        if (! $request->isMethod('POST') || ! $key) {
            return $next($request);
        }

        abort_unless(Str::isUuid($key), 400, 'Invalid Idempotency-Key.');

        $cacheKey = 'idem:'.($request->user()?->id ?? $request->ip()).':'.$key;

        if ($cached = Cache::get($cacheKey)) {
            return response()->json($cached['body'], $cached['status'])->header('Idempotent-Replayed', 'true');
        }

        $lock = Cache::lock($cacheKey.':lock', 30);
        abort_unless($lock->get(), 409, 'A request with this key is already in progress.');

        try {
            $response = $next($request);

            if ($response->isSuccessful()) {
                Cache::put($cacheKey, [
                    'body'   => json_decode((string) $response->getContent(), true),
                    'status' => $response->getStatusCode(),
                ], now()->addDay());
            }

            return $response;
        } finally {
            $lock->release();
        }
    }
}
```

### 15.9 API Security Checklist
- [ ] `auth:sanctum` on every non-public route; public routes are listed explicitly
- [ ] Policy check on every action; queries scoped to owner (`$user->orders()`), so IDOR returns 404
- [ ] Token abilities checked for write and sensitive operations
- [ ] Rate limiter on every route group; stricter limits on auth and heavy endpoints
- [ ] Request size limited (Nginx `client_max_body_size`); array inputs validated with `max:` (e.g. `'items' => ['array', 'max:50']`)
- [ ] CORS: explicit origins, `supports_credentials` only when needed, never `*` with credentials
- [ ] HTTPS only; HSTS header enabled
- [ ] No sensitive data in URLs (tokens, emails, IDs that leak meaning) because URLs are logged
- [ ] Webhooks: verify HMAC signature with `hash_equals()`, check timestamp (reject if older than 5 minutes), process via queue, return `200` quickly
- [ ] Error responses never reveal whether an email or account exists (login and reset return the same message)
- [ ] Debug, docs and monitoring routes (Telescope, Scramble docs) disabled or Gate-protected in production

### 15.10 API Performance
- Response contains only the fields the client needs. Use `select()` with the needed columns and eager-load only what the Resource uses.
- Cache read-heavy public endpoints (`Cache::flexible`) and invalidate on write.
- Add `ETag` / `Cache-Control` headers for cacheable GET responses (the `cache.headers` middleware: `->middleware('cache.headers:public;max_age=60;etag')`).
- Long operations (exports, imports, bulk updates) return `202 Accepted` with a job/status URL, and the work runs in a queue.
- Enable gzip/brotli compression at Nginx level.

### 15.11 Documentation
- Every endpoint is documented with OpenAPI. Use `dedoc/scramble` (auto-generated from FormRequests and Resources) or `knuckleswtf/scribe`.
- Docs route is restricted in production (Gate or IP allowlist).

### 15.12 API Tests (required per endpoint)
```php
it('creates an order', function () {
    $user = User::factory()->create();
    $product = Product::factory()->create(['stock' => 10]);

    Sanctum::actingAs($user, ['orders:write']);

    $this->postJson('/api/v1/orders', ['product_id' => $product->id, 'quantity' => 2])
        ->assertCreated()
        ->assertJsonPath('data.status', 'pending')
        ->assertJsonMissingPath('data.user_id');
});

it('rejects unauthenticated requests', fn () =>
    $this->getJson('/api/v1/orders')->assertUnauthorized());

it('hides other users orders', function () {
    $order = Order::factory()->create();
    Sanctum::actingAs(User::factory()->create(), ['orders:read']);

    $this->getJson("/api/v1/orders/{$order->id}")->assertNotFound();
});

it('rejects token without ability', function () {
    Sanctum::actingAs(User::factory()->create(), ['orders:read']);
    $this->postJson('/api/v1/orders', [])->assertForbidden();
});

it('validates input', function () {
    Sanctum::actingAs(User::factory()->create(), ['orders:write']);
    $this->postJson('/api/v1/orders', [])->assertUnprocessable()->assertJsonValidationErrors(['product_id', 'quantity']);
});
```
Minimum per endpoint: success, 401, 403 (ability/policy), 404 (other user's resource), 422 (validation), and 429 for auth endpoints.

---

## 16. Payment Gateway Rules

> Gateway-agnostic: Stripe, Razorpay, PayPal, Paytm, Square, etc. Each gateway is one driver behind a common interface (Strategy + Manager pattern).

### 16.0 Payment Golden Rules
1. **Never touch raw card data.** Use the gateway's hosted checkout, Elements/Drop-in, or tokenization. Card numbers and CVV never reach your server. This keeps you in the lightest PCI DSS scope (SAQ A).
2. **The amount is always calculated on the server** from the database (order, prices, coupons, tax). Never accept `amount`, `price`, `currency` or `discount` from the client.
3. **The webhook (or a server-side API check) is the only source of truth.** The browser redirect or "success" URL NEVER marks an order as paid.
4. **Every webhook is signature-verified, de-duplicated, and processed in a queue.**
5. **Every money-moving call uses an idempotency key** so a retry cannot double-charge or double-refund.
6. **Money is stored as integer minor units** (paise/cents) plus an ISO 4217 currency code. Never use float.
7. **Status changes follow a state machine**, and only allowed transitions are applied, so out-of-order webhooks cannot downgrade a paid payment.
8. **Every payment state change is written to an immutable audit trail.**

### 16.1 Structure
```
app/
├── Actions/Payments/
│   ├── StartCheckoutAction.php
│   ├── ApplyPaymentStatusAction.php    # shared by webhook + reconciliation (DRY)
│   └── RefundPaymentAction.php
├── Contracts/PaymentGateway.php
├── Data/Payments/{GatewayCheckout, GatewayWebhookEvent, GatewayRefund}.php
├── Enums/PaymentStatus.php
├── Http/Controllers/Api/V1/CheckoutController.php
├── Http/Controllers/Webhooks/PaymentWebhookController.php
├── Jobs/Payments/ProcessPaymentWebhook.php
├── Console/Commands/ReconcilePayments.php
├── Models/{Payment, PaymentEvent, Refund, GatewayEvent}.php
└── Services/Payments/
    ├── PaymentManager.php
    └── Drivers/{StripeGateway, RazorpayGateway, FakeGateway}.php
```

### 16.2 Database Schema
```php
Schema::create('payments', function (Blueprint $table) {
    $table->ulid('id')->primary();
    $table->foreignId('order_id')->constrained()->restrictOnDelete();
    $table->foreignId('user_id')->constrained()->restrictOnDelete();
    $table->string('gateway', 30);
    $table->string('gateway_payment_id')->nullable();
    $table->unsignedBigInteger('amount');             // minor units
    $table->unsignedBigInteger('refunded_amount')->default(0);
    $table->char('currency', 3);
    $table->string('status', 30)->index();
    $table->uuid('idempotency_key')->unique();
    $table->string('failure_code')->nullable();
    $table->string('card_brand', 20)->nullable();     // from gateway only
    $table->string('card_last4', 4)->nullable();      // never full PAN, never CVV
    $table->timestamp('paid_at')->nullable();
    $table->timestamps();

    $table->unique(['gateway', 'gateway_payment_id']);
    $table->index(['status', 'created_at']);          // reconciliation query
});

Schema::create('gateway_events', function (Blueprint $table) {
    $table->id();
    $table->string('gateway', 30);
    $table->string('event_id');
    $table->string('type', 100);
    $table->text('payload');                          // cast 'encrypted:array'
    $table->timestamp('processed_at')->nullable();
    $table->timestamps();

    $table->unique(['gateway', 'event_id']);          // dedupe guarantee
});

Schema::create('payment_events', function (Blueprint $table) {   // audit trail, insert-only
    $table->id();
    $table->foreignUlid('payment_id')->constrained()->restrictOnDelete();
    $table->string('from_status', 30)->nullable();
    $table->string('to_status', 30);
    $table->string('source', 30);                     // webhook | reconcile | refund | manual
    $table->json('context')->nullable();
    $table->timestamp('created_at');
});
```

### 16.3 Status State Machine
```php
enum PaymentStatus: string
{
    case Pending = 'pending';
    case Processing = 'processing';
    case Succeeded = 'succeeded';
    case Failed = 'failed';
    case Cancelled = 'cancelled';
    case PartiallyRefunded = 'partially_refunded';
    case Refunded = 'refunded';

    public function canTransitionTo(self $to): bool
    {
        return in_array($to, match ($this) {
            self::Pending           => [self::Processing, self::Succeeded, self::Failed, self::Cancelled],
            self::Processing        => [self::Succeeded, self::Failed],
            self::Failed            => [self::Processing, self::Succeeded],   // customer retried
            self::Succeeded,
            self::PartiallyRefunded => [self::PartiallyRefunded, self::Refunded],
            default                 => [],
        }, true);
    }

    public function isFinal(): bool
    {
        return in_array($this, [self::Refunded, self::Cancelled], true);
    }
}
```

### 16.4 Gateway Contract & Manager
```php
interface PaymentGateway
{
    public function createCheckout(Payment $payment): GatewayCheckout;          // client_secret / redirect_url
    public function parseWebhook(Request $request): GatewayWebhookEvent;        // MUST verify signature or throw
    public function fetchPayment(string $gatewayPaymentId): GatewayWebhookEvent; // server-side truth for reconciliation
    public function refund(Payment $payment, int $amount, string $idempotencyKey): GatewayRefund;
}

final readonly class GatewayWebhookEvent
{
    public function __construct(
        public string $eventId,
        public string $type,
        public ?string $gatewayPaymentId,
        public ?PaymentStatus $status,
        public ?int $amount,
        public ?string $currency,
        public array $payload,
    ) {}
}
```
```php
final class PaymentManager extends \Illuminate\Support\Manager
{
    public function getDefaultDriver(): string
    {
        return $this->config->get('payments.default');
    }

    protected function createStripeDriver(): PaymentGateway
    {
        return new StripeGateway(config('services.stripe'));
    }

    protected function createRazorpayDriver(): PaymentGateway
    {
        return new RazorpayGateway(config('services.razorpay'));
    }

    protected function createFakeDriver(): PaymentGateway
    {
        return new FakeGateway();
    }
}
// Usage: app(PaymentManager::class)->driver('stripe')->createCheckout($payment);
```
**Signature verification:** use the gateway's official SDK helper (e.g. Stripe `Webhook::constructEvent()`, Razorpay `Utility::verifyWebhookSignature()`). For plain HMAC gateways:
```php
$expected = hash_hmac('sha256', $request->getContent(), $this->webhookSecret);   // raw body, never $request->all()

if (! hash_equals($expected, (string) $request->header('X-Signature'))) {
    throw new InvalidWebhookSignatureException();
}
// If the gateway sends a timestamp, reject events older than 5 minutes (replay protection).
```

### 16.5 Checkout Flow
```php
final readonly class StartCheckoutAction
{
    public function __construct(private PaymentManager $payments) {}

    public function handle(User $user, Order $order, string $gateway): GatewayCheckout
    {
        $payment = DB::transaction(function () use ($user, $order, $gateway): Payment {
            $order = Order::whereKey($order->id)->lockForUpdate()->firstOrFail();

            abort_unless($order->status === OrderStatus::AwaitingPayment, 409, 'Order is not payable.');

            return $order->payments()->create([
                'user_id'         => $user->id,
                'gateway'         => $gateway,
                'amount'          => $order->total_minor,   // from DB, never the request
                'currency'        => $order->currency,
                'status'          => PaymentStatus::Pending,
                'idempotency_key' => (string) Str::uuid(),
            ]);
        });

        $checkout = $this->payments->driver($gateway)->createCheckout($payment); // passes idempotency_key to gateway

        $payment->update(['gateway_payment_id' => $checkout->gatewayPaymentId]);

        return $checkout;
    }
}
```
- Checkout request validates `gateway` with `Rule::in(config('payments.enabled'))`, and the order is authorized via Policy (it must belong to the user).
- The client receives only the `client_secret` / `redirect_url`, never secret keys.
- The return/success page shows "Processing…" and polls `GET /api/v1/payments/{payment}` for the status. It does NOT update anything.
- Rate limit checkout: `throttle:checkout` (e.g. 10/min per user).

### 16.6 Webhook Endpoint
```php
// routes/api.php  (outside auth group; api routes have no CSRF)
Route::post('webhooks/payments/{gateway}', PaymentWebhookController::class)
    ->whereIn('gateway', ['stripe', 'razorpay'])
    ->middleware('throttle:webhooks')
    ->name('webhooks.payments');
```
```php
final class PaymentWebhookController
{
    public function __invoke(Request $request, string $gateway, PaymentManager $payments): Response
    {
        try {
            $event = $payments->driver($gateway)->parseWebhook($request);
        } catch (InvalidWebhookSignatureException) {
            Log::warning('Invalid payment webhook signature', ['gateway' => $gateway, 'ip' => $request->ip()]);
            return response()->noContent(400);
        }

        $stored = GatewayEvent::query()->insertOrIgnore([
            'gateway'    => $gateway,
            'event_id'   => $event->eventId,
            'type'       => $event->type,
            'payload'    => Crypt::encryptString(json_encode($event->payload)),
            'created_at' => now(),
            'updated_at' => now(),
        ]);

        if ($stored === 1) {
            ProcessPaymentWebhook::dispatch($gateway, $event->eventId);
        }

        return response()->noContent(); // fast 2xx; duplicates are acknowledged but not reprocessed
    }
}
```
- Optional extra layer: IP allowlist middleware with the gateway's published webhook IPs.
- Respond within a few seconds. All real work happens in the job.

### 16.7 Applying Status (one place, used everywhere)
```php
final readonly class ApplyPaymentStatusAction
{
    public function handle(string $gateway, GatewayWebhookEvent $event, string $source): void
    {
        DB::transaction(function () use ($gateway, $event, $source): void {
            $payment = Payment::where('gateway', $gateway)
                ->where('gateway_payment_id', $event->gatewayPaymentId)
                ->lockForUpdate()
                ->first();

            if (! $payment || ! $event->status) {
                Log::notice('Payment event ignored', ['gateway' => $gateway, 'event' => $event->eventId]);
                return;
            }

            // Tamper / mismatch protection
            if ($event->status === PaymentStatus::Succeeded
                && ($event->amount !== $payment->amount || strtoupper((string) $event->currency) !== $payment->currency)) {
                Log::critical('Payment amount mismatch', ['payment' => $payment->id, 'event' => $event->eventId]);
                return; // never fulfil; alert team
            }

            if (! $payment->status->canTransitionTo($event->status)) {
                return; // out-of-order or duplicate event
            }

            $from = $payment->status;

            $payment->update([
                'status'  => $event->status,
                'paid_at' => $event->status === PaymentStatus::Succeeded ? now() : $payment->paid_at,
            ]);

            $payment->events()->create([
                'from_status' => $from,
                'to_status'   => $event->status,
                'source'      => $source,
                'context'     => ['event_id' => $event->eventId],
                'created_at'  => now(),
            ]);

            if ($event->status === PaymentStatus::Succeeded) {
                PaymentSucceeded::dispatch($payment); // listener fulfils order; listener implements ShouldQueue + afterCommit
            }
        });
    }
}
```
```php
final class ProcessPaymentWebhook implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 5;
    public array $backoff = [10, 30, 60, 300];

    public function __construct(public string $gateway, public string $eventId) {}

    public function uniqueId(): string { return "{$this->gateway}:{$this->eventId}"; }

    public function handle(PaymentManager $payments, ApplyPaymentStatusAction $apply): void
    {
        $stored = GatewayEvent::where('gateway', $this->gateway)->where('event_id', $this->eventId)->firstOrFail();

        if ($stored->processed_at) {
            return;
        }

        $event = $payments->driver($this->gateway)->fetchPayment(/* gateway_payment_id from stored payload */);
        $apply->handle($this->gateway, $event, 'webhook');

        $stored->update(['processed_at' => now()]);
    }
}
```
> Re-fetching the payment from the gateway API inside the job (instead of trusting only the webhook body) is the strongest protection against forged or replayed events.

### 16.8 Reconciliation (missed webhooks)
```php
// routes/console.php
Schedule::command('payments:reconcile')->everyFifteenMinutes()->withoutOverlapping()->onOneServer();
```
- Query: `Payment::whereIn('status', [Pending, Processing])->where('created_at', '<', now()->subMinutes(15))->lazyById()`.
- For each payment, `fetchPayment()` from the gateway, then `ApplyPaymentStatusAction` with source `reconcile`.
- Payments still pending after 24 h become `Cancelled`, and the order is released (stock restored).
- Daily job: compare your succeeded totals with the gateway settlement report and alert on any difference.

### 16.9 Refunds
- Only via `RefundPaymentAction`, authorized by `PaymentPolicy::refund` (admin role + 2FA).
- `lockForUpdate()` the payment and check `amount <= payment.amount - payment.refunded_amount`.
- Create a `refunds` row (pending) with its own `idempotency_key`, call `gateway->refund()`, and confirm the final status via webhook.
- Update `refunded_amount`, transition to `PartiallyRefunded` / `Refunded`, and write the audit row.
- Never delete payments, refunds or audit rows. Corrections are new rows.

### 16.10 Secrets & Configuration
```php
// config/services.php
'stripe' => [
    'key'            => env('STRIPE_KEY'),
    'secret'         => env('STRIPE_SECRET'),
    'webhook_secret' => env('STRIPE_WEBHOOK_SECRET'),
],
```
- Separate **test** and **live** keys. Live keys exist only in the production `.env` or a secret manager.
- Boot guard: if not in production and the key starts with a live prefix (e.g. `sk_live_`), throw on boot.
- Use the gateway's **restricted keys** with minimum permissions where supported.
- Rotate keys and webhook secrets on staff exit or any suspected leak.
- Enable 2FA on the gateway dashboard for every team member.

### 16.11 Payment Security Checklist
- [ ] No card number, CVV or expiry ever sent to, logged by, or stored on our server
- [ ] Amount and currency come from the DB, never from the request
- [ ] Coupon/discount validated and applied server-side, inside the same transaction
- [ ] Redirect/success URL never marks a payment as paid
- [ ] Webhook signature verified on the raw body with `hash_equals` / SDK helper
- [ ] Webhook events de-duplicated by a unique `(gateway, event_id)`
- [ ] Amount and currency in the event match the stored payment before fulfilment
- [ ] State machine blocks invalid or out-of-order transitions
- [ ] Idempotency keys on create-payment and refund calls
- [ ] Row lock (`lockForUpdate`) on payment and order during status changes
- [ ] Fulfilment (stock, emails, access) runs after commit, from a queued listener
- [ ] 3-D Secure / SCA enabled where required by region
- [ ] Logs mask PII; gateway payloads stored encrypted
- [ ] CSP (Section 7.7) extended only with the gateway's script/frame domains (e.g. `script-src 'self' https://js.stripe.com; frame-src https://js.stripe.com`)
- [ ] Checkout and refund endpoints rate-limited; refund requires admin Policy

### 16.12 Payment Tests (required)
- Use `FakeGateway` (bound via `config(['payments.default' => 'fake'])`). Never call real gateways in tests. Add `Http::preventStrayRequests()`.
- Required cases:
  - checkout ignores a client-sent `amount`
  - checkout of another user's order → 404
  - webhook with an invalid signature → 400, no state change
  - same webhook sent twice → processed once
  - amount mismatch → payment NOT succeeded, critical log written
  - `succeeded` then late `processing` event → status stays `succeeded`
  - reconciliation marks a missed payment as succeeded
  - refund greater than the remaining amount → rejected
  - concurrent refunds → only one succeeds (lock)

---

## 17. Transactions & Broken-Request Safety

> **Goal:** If a request breaks at ANY point (exception, timeout, crash, client disconnect, server restart, deadlock), the database is never left half-written, and every side effect is either completed safely or recoverable.

### 17.0 What Breaks and What Protects You

| Failure during request | What happens | Protection |
|---|---|---|
| Exception / validation / `abort()` inside transaction | Laravel rolls back automatically | `DB::transaction()` |
| Deadlock / lock conflict | Transaction fails | `DB::transaction($fn, attempts: 3)` retries automatically |
| PHP fatal error, OOM, `max_execution_time`, PHP-FPM kill, server restart | DB connection drops, so MySQL/PostgreSQL roll back the uncommitted transaction | Atomic transaction (DB guarantees it) |
| Client closes browser/app or network drops | PHP usually keeps running until it tries to send output. The result is unknown to the client, who may retry | Idempotency keys (15.8) + `ignore_user_abort(true)` for critical sections |
| External API call succeeded, then DB write failed | Money/SMS/email done, DB has no record | Never call APIs inside a transaction; 3-step pattern (17.4) + reconciliation |
| DB committed, then process died before dispatching job/mail | Commit done, side effect lost | Outbox pattern (17.6) or database queue on same connection |
| File stored, then DB write failed | Orphan file | Cleanup in `catch` (17.5) |
| Job fails midway | Job retried | Job also uses transactions + idempotent logic + `failed()` compensation |

**Key principle:** The database can roll back. The outside world (payment gateway, SMS, email, files, Redis, other APIs) cannot. Design every Action around that difference.

### 17.1 Transaction Rules (mandatory)
1. Every operation that writes to **more than one row or table** runs inside `DB::transaction()`.
2. Transactions live in **Actions**, not controllers, not models, and never a global "wrap every request" middleware (it holds locks too long and wraps external calls).
3. Always pass `attempts: 3` for write operations that can hit concurrency (stock, balances, counters, payments).
4. **Keep transactions short:** no HTTP calls, no mail, no file uploads, no `sleep()`, no heavy loops, no user waiting inside.
5. **Never swallow exceptions inside the closure.** A `try/catch` that doesn't rethrow makes Laravel COMMIT the partial work.
6. All side effects (jobs, events, mail, notifications, broadcasts, cache invalidation) happen **after commit**.
7. Lock rows you read-then-write (`lockForUpdate()`), or use a single atomic conditional `UPDATE`.
8. Always lock tables/rows in the **same order** across the codebase (e.g. `orders` → `products` → `payments`) to avoid deadlocks.
9. A transaction covers **one connection only**. Writes across two DB connections need the outbox/compensation approach.
10. Return data from the closure. Do not mutate outer variables by reference.

### 17.2 Standard Pattern
```php
final readonly class TransferCreditAction
{
    public function handle(User $from, User $to, int $amount, string $idempotencyKey): Transfer
    {
        return DB::transaction(function () use ($from, $to, $amount, $idempotencyKey): Transfer {
            if ($existing = Transfer::where('idempotency_key', $idempotencyKey)->first()) {
                return $existing; // retried request after a broken connection
            }

            // Consistent lock order (lower id first) prevents deadlocks
            $wallets = Wallet::whereIn('user_id', [$from->id, $to->id])
                ->orderBy('user_id')
                ->lockForUpdate()
                ->get()
                ->keyBy('user_id');

            $source = $wallets[$from->id];

            throw_if($source->balance < $amount, InsufficientBalanceException::class);

            $source->decrement('balance', $amount);
            $wallets[$to->id]->increment('balance', $amount);

            $transfer = Transfer::create([
                'from_user_id'    => $from->id,
                'to_user_id'      => $to->id,
                'amount'          => $amount,
                'idempotency_key' => $idempotencyKey,   // unique index in DB
            ]);

            TransferCompleted::dispatch($transfer);     // event implements ShouldDispatchAfterCommit

            return $transfer;
        }, attempts: 3);
    }
}
```
The controller stays thin and never opens transactions:
```php
public function store(StoreTransferRequest $request, TransferCreditAction $action): TransferResource
{
    $transfer = $action->handle(
        $request->user(),
        User::findOrFail($request->validated('to_user_id')),
        (int) $request->validated('amount'),
        $request->header('Idempotency-Key') ?? throw new BadRequestHttpException('Idempotency-Key required.'),
    );

    return new TransferResource($transfer);
}
```

### 17.3 Atomic Updates (lock-free alternative)
For simple counters and stock, one conditional `UPDATE` is atomic and faster than a lock:
```php
$affected = Product::whereKey($productId)
    ->where('stock', '>=', $qty)
    ->decrement('stock', $qty);

throw_if($affected === 0, InsufficientStockException::class);
```

### 17.4 External API Calls: the 3-Step Pattern
```php
// ❌ WRONG: API call inside transaction. If the DB fails after the call, the money is charged but there is no record.
//            Also holds row locks while waiting on the network.
DB::transaction(function () use ($order) {
    $order->update(['status' => 'processing']);
    $this->gateway->charge($order);              // network call inside transaction
    $order->update(['status' => 'paid']);
});
```
```php
// ✅ RIGHT
// Step 1: record intent (short transaction)
$payout = DB::transaction(fn () => Payout::create([
    'user_id'         => $user->id,
    'amount'          => $amount,
    'status'          => PayoutStatus::Pending,
    'idempotency_key' => (string) Str::uuid(),
]));

// Step 2: call the external service OUTSIDE the transaction, with idempotency key
try {
    $result = $this->bank->sendPayout($payout->amount, $payout->idempotency_key);
} catch (ConnectionException) {
    // Unknown outcome. Leave it Pending; reconciliation job asks the provider later.
    return $payout;
}

// Step 3: record the result (short transaction, locked, state-machine checked)
DB::transaction(function () use ($payout, $result) {
    $payout = Payout::whereKey($payout->id)->lockForUpdate()->firstOrFail();

    if ($payout->status->canTransitionTo($result->status)) {
        $payout->update(['status' => $result->status, 'provider_ref' => $result->reference]);
    }
});
```
Rules:
- Every "Pending" record must have a scheduled **reconciliation** job (same as 16.8) that resolves it.
- If the external step must be undone, write a **compensating action** (refund, cancel, release stock). Never edit history.
- Better still: move Step 2 + Step 3 into a queued job so the user request returns fast and retries are automatic.

### 17.5 Files + Database
```php
$path = $request->file('document')->store('documents', 'private');

try {
    $document = DB::transaction(fn () => $user->documents()->create([
        'path' => $path,
        'name' => $request->validated('name'),
    ]));
} catch (Throwable $e) {
    Storage::disk('private')->delete($path);   // remove orphan file
    throw $e;
}
```
- Deleting files: delete the DB row in the transaction, then delete the file **after commit**: `DB::afterCommit(fn () => Storage::disk('private')->delete($path));`
- Schedule a weekly orphan-file cleanup for files left by hard crashes.

### 17.6 Side Effects After Commit
| Side effect | How |
|---|---|
| Jobs | `config/queue.php`: `'after_commit' => true` on every connection, or `->afterCommit()` |
| Events | Event implements `ShouldDispatchAfterCommit` |
| Queued listeners / mail / notifications | Implement `ShouldQueueAfterCommit` |
| Model observers | Observer implements `ShouldHandleEventsAfterCommit` |
| Cache invalidation / file delete / anything else | `DB::afterCommit(fn () => Cache::forget($key));` |

If the transaction rolls back, none of these run. That is correct behaviour.

**Critical side effects (must never be lost even if the server dies right after commit):** use the **transactional outbox**.
- Option A (simplest): use the `database` queue driver on the **same connection** and dispatch inside the transaction (without `afterCommit`). The job row is committed atomically with your data.
- Option B: write an `outbox_messages` row inside the same transaction. A scheduled worker publishes unsent rows and marks them sent. The consumer must be idempotent.

### 17.7 Client Disconnect & Timeouts
- For short critical write sections (payment confirmation, wallet transfer), call `ignore_user_abort(true);` at the start of the Action so a closed connection does not stop execution midway.
- This does NOT protect against FPM/server kills. The transaction + idempotency + reconciliation does.
- Timeouts must line up: **PHP `max_execution_time` < PHP-FPM `request_terminate_timeout` < Nginx `fastcgi_read_timeout`**, so PHP fails cleanly first (the exception rolls back the transaction) instead of being killed silently.
- Database lock wait limit: MySQL `innodb_lock_wait_timeout = 10` (or PostgreSQL `lock_timeout = '10s'`, `statement_timeout = '30s'`) so a stuck lock fails fast instead of hanging the request.
- Anything that can take more than ~5 s goes to a queue job, never a web request.
- Mobile/frontend clients must resend the **same `Idempotency-Key`** when retrying after a timeout or network error.

### 17.8 Queue Jobs (same safety rules)
```php
final class FulfilOrder implements ShouldQueue, ShouldBeUnique
{
    use Queueable;

    public int $tries = 5;
    public array $backoff = [10, 60, 300];
    public int $timeout = 60;

    public function __construct(public Order $order) {}

    public function uniqueId(): string { return (string) $this->order->id; }

    public function handle(): void
    {
        DB::transaction(function () {
            $order = Order::whereKey($this->order->id)->lockForUpdate()->firstOrFail();

            if ($order->status !== OrderStatus::Paid) {
                return; // already fulfilled by a previous attempt. Idempotent.
            }

            // ... allocate stock, create shipment record
            $order->update(['status' => OrderStatus::Fulfilled]);
        }, attempts: 3);
    }

    public function failed(Throwable $e): void
    {
        // Compensation / alert after all retries fail
        Log::critical('Order fulfilment failed', ['order' => $this->order->id, 'error' => $e->getMessage()]);
    }
}
```
- Set `retry_after` in `config/queue.php` greater than the longest job `$timeout`, or the job can run twice at the same time.
- Jobs must be **idempotent**: running twice gives the same result as running once.

### 17.9 Anti-Patterns (reject in review)
```php
// ❌ Swallowed exception = partial commit
DB::transaction(function () {
    $order->save();
    try { $item->save(); } catch (Throwable $e) { Log::error($e); } // transaction COMMITS without the item
});

// ❌ Manual transactions without guaranteed rollback
DB::beginTransaction();
$order->save();
$item->save();               // if this throws, the transaction stays open
DB::commit();

// ✅ If manual control is unavoidable
DB::beginTransaction();
try {
    $order->save();
    $item->save();
    DB::commit();
} catch (Throwable $e) {
    DB::rollBack();
    throw $e;
}

// ❌ Read-modify-write without lock (race condition)
$product = Product::find($id);
$product->stock -= $qty;
$product->save();

// ❌ Mail/HTTP/dispatch without afterCommit inside transaction
DB::transaction(function () {
    $order->save();
    Mail::to($user)->send(new OrderPlaced($order)); // sent even if a later line rolls back
});
```

### 17.10 Tests for Failure Safety
```php
it('rolls back everything when a step fails midway', function () {
    $product = Product::factory()->create(['stock' => 5]);
    $user = User::factory()->create();

    // Force a failure after the stock decrement
    Order::creating(fn () => throw new RuntimeException('Simulated crash'));

    expect(fn () => app(CreateOrderAction::class)->handle($user, new OrderData($product->id, 2, null)))
        ->toThrow(RuntimeException::class);

    expect($product->fresh()->stock)->toBe(5);
    $this->assertDatabaseCount('orders', 0);
    Queue::assertNothingPushed();
});

it('returns the same result when a broken request is retried', function () {
    Sanctum::actingAs($user = User::factory()->create(), ['orders:write']);
    $key = (string) Str::uuid();
    $payload = ['product_id' => Product::factory()->create(['stock' => 10])->id, 'quantity' => 1];

    $this->postJson('/api/v1/orders', $payload, ['Idempotency-Key' => $key])->assertCreated();
    $this->postJson('/api/v1/orders', $payload, ['Idempotency-Key' => $key])->assertCreated();

    $this->assertDatabaseCount('orders', 1);
});
```
Required for every multi-step Action: a rollback test (forced exception midway) and, for POST endpoints, a retry/idempotency test.
