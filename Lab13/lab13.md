```php
public function findAllByUser(int $userId, int $page = 1, int$perPage = 5): array
{
    $offset = ($page - 1) *$perPage;

    $sql = '
        SELECT id, user_id, title, is_completed, deadline, created_at, updated_at
        FROM tasks
        WHERE user_id = :user_id
        ORDER BY id DESC
        LIMIT :limit OFFSET :offset
    ';

    $stmt =$this->pdo->prepare($sql);$stmt->bindValue(':user_id', $userId, PDO::PARAM_INT);$stmt->bindValue(':limit',   $perPage, PDO::PARAM_INT);$stmt->bindValue(':offset',  $offset,  PDO::PARAM_INT);$stmt->execute();

    $rows =$stmt->fetchAll();
    return array_map(fn(array $row) => Task::fromArray($row),$rows);
}
```

```php
add()

public function add(int $userId, string $title, ?string $deadline = null): Task
{
    $errors = [];
    $trimmedTitle = trim($title);

    if (empty($trimmedTitle)) {$errors['title'] = 'Назва завдання є обов\'язковою для заповнення.';
    } elseif (mb_strlen($trimmedTitle) < 3) {$errors['title'] = 'Назва завдання має містити щонайменше 3 символи.';
    }

    if (!empty($deadline) && strtotime($deadline) === false) {$errors['deadline'] = 'Вказано некоректний формат дати дедлайну.';
    }

    if (!empty($errors)) {
        throw new ValidationException($errors);
    }

    $sql = '
        INSERT INTO tasks (user_id, title, is_completed, deadline, created_at)
        VALUES (:user_id, :title, 0, :deadline, NOW())
    ';

    $stmt =$this->pdo->prepare($sql);$stmt->execute([
        ':user_id'  => $userId,
        ':title'    => $trimmedTitle,
        ':deadline' => !empty($deadline) ?$deadline : null,
    ]);

    $newId = (int)$this->pdo->lastInsertId();

    $createdTask =$this->findByIdAndUser($newId,$userId);
    if ($createdTask === null) {
        throw new RuntimeException('Не вдалося отримати створене завдання з бази даних.');
    }

    return $createdTask;
}
```

```php
complete() та delete()

public function complete(int $id, int$userId): bool
{
    $stmt =$this->pdo->prepare('
        UPDATE tasks 
        SET is_completed = 1, updated_at = NOW() 
        WHERE id = :id AND user_id = :user_id
    ');

    $stmt->execute([
        ':id'      => $id,
        ':user_id' => $userId,
    ]);

    if ($stmt->rowCount() === 0) {
        if ($this->findByIdAndUser($id,$userId) === null) {
            throw new TaskNotFoundException($id);
        }
    }

    return true;
}

public function delete(int $id, int$userId): bool
{
    $stmt = $this->pdo->prepare('DELETE FROM tasks WHERE id = :id AND user_id = :user_id');$stmt->execute([
        ':id'      => $id,
        ':user_id' => $userId,
    ]);

    if ($stmt->rowCount() === 0) {
        throw new TaskNotFoundException($id);
    }

    return true;
}
```
Що таке розширення PDO у PHP та які суттєві переваги воно надає у порівнянні з застарілим mysql_* та процедурним стилем mysqli?

ООП-інтерфіес для різних СУБД з єдиними АРІ, іменованими плейсхолдерами, PDOException і зручними режимами вибірки навідміну від застарілого mysql_* і процедурного mysqli.

Яким чином підготовлені вирази (Prepared Statements) гарантують захист від SQL-ін’єкцій, і чому конкатенація змінних безпосередньо в SQL-рядок вважається критичною вразливістю?

Контатенція змішує дані з SQL-кодом і відкриває шлях до SQL-ін'єкцій; підготовленя вирази спочатку фіксують структуру запиту, а парметри спрймають лише як дані.

Чому для параметрів LIMIT та OFFSET у методі TaskRepository::findAllByUser() використовується метод bindValue() з типом PDO::PARAM_INT, а не передача масиву значень у execute()?

При ATTR_EMULATE_PREPARES => false масив у execute() трактує значення як рядки (PARAM_STR), що викликає помилку в LIMIT/OFFSET, а PARAM_INT передає їх як цілі числа. 

Для чого призначений метод PDO::lastInsertId(), у який момент його необхідно викликати і що він повертає?

Повертає останній згенерований AUTO_INCREMENT id після execute() для INSERT.

Як саме реалізується постранична пагінація в реляційних базах даних? Поясніть формулу розрахунку зміщення: offset = (page - 1) * perPage.

LIMIT задає розмір сторінки, а OFFSET пропускає попередні записи (на 1-й сторінці — 0, на 2-й при 5 записах — 5, на 3-й — 10).