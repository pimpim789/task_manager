TaskStorageInterface.php
```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/Task.php';

interface TaskStorageInterface
{
    /**
     * @return Task[]
     */
    public function findAll(): array;

    public function findById(int $id): ?Task;

    /**
     * @throws ValidationException
     */
    public function add(string $title, ?string $deadline = null): Task;

    /**
     * @throws TaskNotFoundException
     */
    public function complete(int $id): bool;

    /**
     * @throws TaskNotFoundException
     */
    public function delete(int $id): bool;

    public function countCompleted(): int;

    public function countOverdue(): int;
} 
```

TimestampableTrait.php
```php
<?php
declare(strict_types=1);

trait TimestampableTrait
{
    private string $createdAt;
    private ?string $updatedAt = null;

    public function initTimestamps(?string $createdAt = null, ?string $updatedAt = null): void
    {
        $this->createdAt =$createdAt ?? date('Y-m-d H:i:s');
        $this->updatedAt =$updatedAt;
    }

    public function touch(): void
    {
        $this->updatedAt = date('Y-m-d H:i:s');
    }

    public function getCreatedAt(): string
    {
        return $this->createdAt;
    }

    public function getUpdatedAt(): ?string
    {
        return $this->updatedAt;
    }
}
```

Exceptions.php
```php
<?php
declare(strict_types=1);

class TaskManagerException extends RuntimeException {}

class TaskNotFoundException extends TaskManagerException
{
    public function __construct(int $taskId)
    {
        parent::__construct("Завдання з ідентифікатором #{$taskId} не знайдено.", 404);
    }
}

class ValidationException extends TaskManagerException
{
    /** @var string[] */
    private array $errors;

    public function __construct(array $errors)
    {
        $this->errors =$errors;
        parent::__construct('Помилка валідації даних форми: ' . implode(', ', $errors), 422);
    }

    /**
     * @return string[]
     */
    public function getErrors(): array
    {
        return $this->errors;
    }
}
```

Task.php
```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/TimestampableTrait.php';

class Task
{
    use TimestampableTrait;

    public function __construct(
        public readonly int $id,
        private string $title,
        private bool $isCompleted = false,
        private ?string $deadline = null,
        ?string $createdAt = null,
        ?string $updatedAt = null,
    ) {
        $this->initTimestamps($createdAt,$updatedAt);
    }

    public function complete(): void
    {
        $this->isCompleted = true;
        $this->touch();
    }

    public function toArray(): array
    {
        return [
            'id'          => $this->id,
            'title'       => $this->title,
            'isCompleted' => $this->isCompleted,
            'deadline'    => $this->deadline,
            'createdAt'   => $this->getCreatedAt(),
            'updatedAt'   => $this->getUpdatedAt(),
        ];
    }

    public static function fromArray(array $data): self
    {
        return new self(
            id:          (int) $data['id'],
            title:       (string) $data['title'],
            isCompleted: (bool) ($data['isCompleted'] ?? false),
            deadline:    $data['deadline'] ?? null,
            createdAt:   $data['createdAt'] ?? null,
            updatedAt:   $data['updatedAt'] ?? null,
        );
    }
}
```

TaskRepository.php
```php
<?php
declare(strict_types=1);

require_once __DIR__ . '/Task.php';
require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/Exceptions.php';

class TaskRepository implements TaskStorageInterface
{
    public function add(string $title, ?string $deadline = null): Task
    {
        $errors = [];
        $cleanTitle = trim($title);

        if ($cleanTitle === '') {$errors[] = 'Назва завдання є обов\'язковою для заповнення.';
        } elseif (mb_strlen($cleanTitle) < 3) {$errors[] = 'Назва завдання повинна містити щонайменше 3 символи.';
        }

        if ($deadline !== null &&$deadline !== '') {
            $timestamp = strtotime($deadline);
            if ($timestamp === false) {$errors[] = 'Вказано некоректну дату дедлайну.';
            }
        } else {
            $deadline = null;
        }

        if (!empty($errors)) {
            throw new ValidationException($errors);
        }

        $task = new Task(
            id:          $this->generateNextId(),
            title:       $cleanTitle,
            isCompleted: false,
            deadline:    $deadline,
        );

        $this->tasks[] =$task;
        $this->save();

        return $task;
    }

    public function complete(int $id): bool
    {
        $task = $this->findById($id);
        if ($task === null) {
            throw new TaskNotFoundException($id);
        }

        $task->complete();$this->save();
        return true;
    }

    public function delete(int $id): bool
    {
        foreach ($this->tasks as $key =>$task) {
            if ($task->getId() ===$id) {
                unset($this->tasks[$key]);$this->tasks = array_values($this->tasks);$this->save();
                return true;
            }
        }

        throw new TaskNotFoundException($id);
    }
}
```

index.php
```php
<?php
declare(strict_types=1);

session_start();
require_once __DIR__ . '/Task.php';
require_once __DIR__ . '/TaskStorageInterface.php';
require_once __DIR__ . '/TaskRepository.php';
require_once __DIR__ . '/Exceptions.php';

$repo = new TaskRepository(__DIR__ . '/tasks.json');$formErrors = [];

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action =$_POST['action'] ?? '';

    try {
        if ($action === 'add') {
            $title    =$_POST['title'] ?? '';
            $deadline = trim($_POST['deadline'] ?? '') ?: null;

            $repo->add($title, $deadline);$_SESSION['feedback'] = 'Завдання успішно додано!';
            header('Location: index.php');
            exit;
        }

        if ($action === 'complete') {$id = (int) ($_POST['id'] ?? 0);$repo->complete($id);$_SESSION['feedback'] = 'Статус завдання оновлено!';
            header('Location: index.php');
            exit;
        }

        if ($action === 'delete') {$id = (int) ($_POST['id'] ?? 0);$repo->delete($id);$_SESSION['feedback'] = 'Завдання видалено!';
            header('Location: index.php');
            exit;
        }
    } catch (ValidationException $e) {
        $formErrors =$e->getErrors();
    } catch (TaskNotFoundException $e) {
        $formErrors = [$e->getMessage()];
    } catch (TaskManagerException $e) {
        $formErrors = ['Помилка програми: ' . $e->getMessage()];
    } catch (Throwable $e) {$formErrors = ['Критичний збій обробки запиту. Зверніться до техпідтримки.'];
    } finally {
        // Завершальні дії після обробки запиту
    }
}
```

 {
        "id": 4,
        "title": "Виконати лабораторку 11",
        "isCompleted": true,
        "deadline": "2026-12-10",
        "createdAt": "2026-12-08 16:58:10",
        "updatedAt": "2026-12-08 16:59:00"
    }

різниця між інтерфейсом та абстрактним класом - у чому полягає відмінність між interface та abstract class, і чому для сховища TaskStorageInterface обрано саме інтерфейс;

Інтерфейс задає лиш контракт і може реалізовуватися кількома класами. Абстрактний клас може мати властивості, конструктор та часткову реалізацію, але наслідується лише один раз. TaskStorageInterface обрано для єдиного контракту сховища незалежно від реалізації

переваги слабого зв’язку (Loose Coupling) - як саме підключення репозиторію через контракт TaskStorageInterface полегшить майбутній перехід від JSON-файлів до бази даних MySQL за допомогою PDO;

TaskStorageInterface дозволяє замінити JSON-репозиторій на інший без зміни логіки в index.php.

горизонтальне перевикористання через трейти - яку проблему розв’язує TimestampableTrait в умовах відсутності множинного наслідування класів у PHP;

За відсутності множинного спадкування в пхп TimestampableTrait дозволяє підключити однакову логіку createdAt, updatedAt та touch() до різних класів без дублювання коду. 

черговість перехоплення у блоках catch - чому блок catch (ValidationException $e) обов’язково повинен розміщуватися перед catch (TaskManagerException $e) та catch (Throwable $e);

Блоки перевіряються зверху вниз за першим збігом типу, оскільки ValidationException - підклас TaskManagerException і Throwable, він має стояти перед загальнішими типами, щоб його не перехопив батьківський catch.

призначення секції finally - за яких обставин виконується код всередині блоку finally, і які завдання з вивільнення системних ресурсів доцільно в ньому розташовувати.    

Виконується завжди - після try або catch. Підходить для звільнення ресурсів, закриття з'єднань та логування завершення оперції.