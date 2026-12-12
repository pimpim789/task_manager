`Router.php` (метод `dispatch()`)
```php
public function dispatch(string $method, string$uri): void
{
    $path = parse_url($uri, PHP_URL_PATH) ?? '/';

    if ($path !== '/' && str_ends_with($path, '/')) {
        $path = rtrim($path, '/');
    }

    $method = strtoupper($method);

    if (!isset($this->routes[$method][$path])) {$this->handleNotFound($method,$path);
        return;
    }

    [$controllerClass, $actionMethod] =$this->routes[$method][$path];

    if (!class_exists($controllerClass)) {
        throw new RuntimeException("Клас контролера '{$controllerClass}' не знайдено.");
    }

    $controller = new$controllerClass();

    if (!method_exists($controller,$actionMethod)) {
        throw new RuntimeException("Метод '{$actionMethod}' не знайдено в класі '{$controllerClass}'.");
    }

    $controller->$actionMethod();
}
```

BaseController.php (метод render()
```php
protected function render(string $view, array$data = []): void
{
    extract($data);

    $viewFile = __DIR__ . '/../../views/' .$view . '.php';

    if (!file_exists($viewFile)) {
        throw new RuntimeException("Файл представлення не знайдено: {$viewFile}");
    }

    ob_start();
    require $viewFile;
    $content = ob_get_clean();

    $layoutFile = __DIR__ . '/../../views/layouts/main.php';

    if (!file_exists($layoutFile)) {
        throw new RuntimeException("Файл макета не знайдено: {$layoutFile}");
    }

    require $layoutFile;
}
```
Опишіть призначення трьох складових архітектурного патерну MVC (Model-View-Controller) та їхню взаємодію у процесі обробки HTTP-запиту.

Model - дані та робота з БД (Task, TaskRepository, Database), View -HTML-шаблони (views/), Controller- логіка запиту. Контролер отримує запит, звертається до моделі та передає дані у представлення.

Що таке концепція Front Controller? Які ключові переваги вона надає порівняно зі структурою, де кожній веб-сторінці відповідає окремий PHP-файл?

Єдина точка входу (public/index.php) для всіх запитів. Дозволяє централізовано підключати автозавантаження, сесії, роутинг і не дублювати службовий код.

Чому конфігурація веб-сервера (DocumentRoot) повинна вказувати виключно на каталог public/, а директорії src/ та views/ мають знаходитися за його межами?

Назовні доступні лише публічні файли (index.php, стилі, статика), а код класів, БД і шаблони закриті від прямого доступу за URL.

Як працює компонент Router? Поясніть, навіщо перед пошуком маршруту в таблиці виконувати виклик функції parse_url($uri, PHP_URL_PATH).

Зіставляє HTTP-метод і шлях із [Controller, method]. parse_url($uri, PHP_URL_PATH) прибирає параметри після ? (наприклад, ?page=2), щоб коректно знайти маршрут.

Поясніть механізм рендерингу представлення за допомогою функцій extract($data) та буферизації виводу ob_start() / ob_get_clean(). Чому цей підхід дозволяє зберегти шаблони «чистими» від бізнес-логіки?

extract($data) розпаковує змінні для шаблону, ob_start() і ob_get_clean() захоплюють HTML у буфер та передають його в $content макета main.php.