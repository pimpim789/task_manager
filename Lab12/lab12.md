```php
<?php
declare(strict_types=1);

$host     = '127.0.0.1';
$port     = '3306';
$dbname   = 'task_manager';$username = 'root';
$password = '';$charset  = 'utf8mb4';

$dsn = "mysql:host={$host};port={$port};dbname={$dbname};charset={$charset}";

$tables = [];
$tasks = [];$connectionStatus = false;
$errorMessage = null;
$serverInfo = '';

$options = [
    PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
    PDO::ATTR_EMULATE_PREPARES   => false,
];

try {
    $pdo = new PDO($dsn, $username,$password, $options);$connectionStatus = true;
    $serverInfo = (string)$pdo->getAttribute(PDO::ATTR_SERVER_VERSION);

    $tablesStmt =$pdo->query('SHOW TABLES');
    $tables =$tablesStmt->fetchAll(PDO::FETCH_COLUMN);

    if (in_array('tasks', $tables, true)) {
        $tasksStmt =$pdo->query('SELECT * FROM tasks ORDER BY id ASC');
        $tasks =$tasksStmt->fetchAll();
    }
} catch (PDOException $e) {$connectionStatus = false;
    $errorMessage =$e->getMessage();
}
```

Що таке СКБД (DBMS)? У чому полягає різниця між безпосередньо сервером бази даних (MySQL) та веб-інтерфейсом phpMyAdmin?

СКБД керує базами даних, Mysql це сервер, що зберігає дані та виконує sql запити, а phpmyadmin веб інтерфейс на пхп для його візуального адміністрування.

Для чого використовується атрибут Auto Increment (A_I), який призначається первинному полю id?

Автоматично збільшує значення id на 1 при кожному новому записі, генеруючи унікальні ідентифікатори без ручного вводу.

Що таке PRIMARY KEY (Первинний ключ) і для чого він критично потрібен у кожній реляційній таблиці?

Унікально ідентифікує кожен рядок табиці не може бути 0 або дублюватися, забезпечуючи цілісність данихі зв'язки між таблицями.

Назвіть щонайменше 2 текстові типи даних у MySQL (VARCHAR, TEXT) та поясніть різницю між ними.

VARCHAR зберігає рядки змінної довжини до символів, TEXT віликі текстові блоки без короткого фіксованого ліміту.

Чому для збереження паролів виділено стовпець VARCHAR(255), а не поле меншої фіксованої довжини?

Хеші  від password_hash мають значну довжину й можуть зростати в нових алгоритмах тому 255 символів захищають хеш від обрізання.

Що таке інтерфейс PDO (PHP Data Objects) у PHP та які суттєві переваги він надає порівняно із застарілим набором функцій mysql_*?

PDO — сучасний ООП-інтерфейс доступу до БД із підтримкою підготовлених виразів (захист від SQL-ін'єкцій), винятків PDOException і різних СКБД, на відміну від застарілого й видаленого mysql_*.

Що таке рядок DSN (Data Source Name) та які обов’язкові компоненти входять до його складу під час з’єднання з MySQL?

Рядок параметрів підключення до БД; для MySQL містить драйвер (mysql:), host, port, dbname та charset.

Чому операцію встановлення з’єднання з базою даних через PDO необхідно огортати в блок try...catch (PDOException)?

Перехоплює помилки з'єднання з БД, запобігаючи аварійному падінню скрипта та витоку технічних даних.