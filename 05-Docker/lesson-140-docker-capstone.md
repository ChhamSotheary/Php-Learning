# មេរៀនទី ១៤០៖ Capstone — PHP Task API ជាមួយ Docker

## គោលដៅគម្រោង

បង្កើត REST API តូចមួយសម្រាប់ task ដោយប្រើ PHP, Apache, MySQL និង Docker Compose។ អ្នកនឹងបញ្ចូលគំនិត image, Dockerfile, port, network DNS, secrets/configuration និង named volume ពីមេរៀនមុន។

> គម្រោងនេះសម្រាប់ local learning ប៉ុណ្ណោះ។ API មិនទាន់មាន authentication, authorization, rate limiting ឬ CSRF controls ដូច្នេះកុំដាក់ public internet ដោយផ្ទាល់។

## ១. Project structure

~~~text
php-task-api/
├── .dockerignore
├── .env.example
├── .gitignore
├── compose.yaml
├── Dockerfile
└── src/
    └── index.php
~~~

## ២. Build context និង Dockerfile

ឯកសារ <code>.dockerignore</code>៖

~~~text
.git
.env
.env.*
vendor
*.log
~~~

ឯកសារ <code>Dockerfile</code>៖

~~~dockerfile
FROM php:8.4-apache
RUN apt-get update \
    && apt-get install -y --no-install-recommends libonig-dev \
    && docker-php-ext-install pdo_mysql mbstring \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /var/www/html
COPY --chown=www-data:www-data src/ /var/www/html/
~~~

Image រួមមាន Apache, PHP PDO MySQL extension និង source code។ <code>.dockerignore</code> កាត់បន្ថយឯកសារចូល build context និងជួយមិនឱ្យ <code>.env</code> ត្រូវចម្លងចូល image។

## ៣. Compose និង database volume

បង្កើត <code>.env.example</code>៖

~~~dotenv
DB_NAME=tasks
DB_USER=task_app
DB_PASSWORD=replace-with-local-password
DB_ROOT_PASSWORD=replace-with-local-root-password
~~~

ចម្លង file ទៅ <code>.env</code> ហើយកែ password សាកល្បង។ ឯកសារ <code>.gitignore</code>៖

~~~text
.env
~~~

ឯកសារ <code>compose.yaml</code>៖

~~~yaml
services:
  app:
    build: .
    ports:
      - "127.0.0.1:8080:80"
    environment:
      DB_HOST: db
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    depends_on:
      db:
        condition: service_healthy

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: ${DB_NAME}
      MYSQL_USER: ${DB_USER}
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - task_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 20s

volumes:
  task_data:
~~~

Service <code>app</code> ទាក់ទង database តាម hostname <code>db</code>។ MySQL មិន publish port ទៅ host; មានតែ Apache ដែល host browser ចូលបាន។ Named volume រក្សា database data ទោះ app/db container ត្រូវ recreate។

## ៤. បង្កើត API endpoint

បង្កើត <code>src/index.php</code>៖

~~~php
<?php
declare(strict_types=1);

header('Content-Type: application/json; charset=utf-8');

$host = getenv('DB_HOST') ?: 'db';
$name = getenv('DB_NAME') ?: 'tasks';
$user = getenv('DB_USER') ?: 'task_app';
$password = getenv('DB_PASSWORD') ?: '';

try {
    $pdo = new PDO(
        "mysql:host={$host};dbname={$name};charset=utf8mb4",
        $user,
        $password,
        [
            PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        ]
    );

    $pdo->exec(
        'CREATE TABLE IF NOT EXISTS tasks (
            id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
            title VARCHAR(200) NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4'
    );

    $method = $_SERVER['REQUEST_METHOD'] ?? 'GET';

    if ($method === 'GET') {
        $tasks = $pdo->query(
            'SELECT id, title, created_at FROM tasks ORDER BY id DESC'
        )->fetchAll();
        echo json_encode(['data' => $tasks], JSON_THROW_ON_ERROR);
        exit;
    }

    if ($method === 'POST') {
        $input = json_decode(
            (string) file_get_contents('php://input'),
            true,
            512,
            JSON_THROW_ON_ERROR
        );
        if (!is_array($input)) {
            http_response_code(400);
            echo json_encode(['error' => 'JSON body must be an object']);
            exit;
        }
        $title = trim((string) ($input['title'] ?? ''));

        if ($title === '' || mb_strlen($title) > 200) {
            http_response_code(422);
            echo json_encode(['error' => 'Title must contain 1 to 200 characters']);
            exit;
        }

        $statement = $pdo->prepare('INSERT INTO tasks (title) VALUES (:title)');
        $statement->execute(['title' => $title]);
        http_response_code(201);
        echo json_encode(['id' => (int) $pdo->lastInsertId(), 'title' => $title]);
        exit;
    }

    header('Allow: GET, POST');
    http_response_code(405);
    echo json_encode(['error' => 'Method not allowed']);
} catch (JsonException $exception) {
    http_response_code(400);
    echo json_encode(['error' => 'Invalid JSON request']);
} catch (PDOException $exception) {
    error_log('Task API database error: ' . $exception->getMessage());
    http_response_code(503);
    echo json_encode(['error' => 'Service temporarily unavailable']);
}
~~~

Code ប្រើ prepared statement សម្រាប់ input និង JSON exceptions ដើម្បីឆ្លើយតបកំហុសមិនត្រឹមត្រូវ។ ក្នុង production ត្រូវដាក់ migration ឱ្យដាច់ពី request path, កុំបង្ហាញ SQL error ដល់ client និងបន្ថែម authentication/authorization។

## ៥. Build និងចាប់ផ្តើម

~~~bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f app db
~~~

បើក <code>http://localhost:8080</code> ឬប្រើ API៖

~~~bash
curl http://localhost:8080/
curl -X POST http://localhost:8080/ \
  -H "Content-Type: application/json" \
  -d '{"title":"រៀន Docker Compose"}'
curl http://localhost:8080/
~~~

<code>GET</code> ត្រឡប់ task list; <code>POST</code> បង្កើត task។ បើប្រើ PowerShell និង <code>curl</code> ជា alias សូមប្រើ <code>curl.exe</code> ឬ API client ផ្សេង។

PowerShell មាន <code>Invoke-RestMethod</code> ដែលអាចប្រើសម្រាប់ POST ដោយផ្ទាល់៖

~~~powershell
$body = @{ title = 'រៀន Docker Compose' } | ConvertTo-Json
Invoke-RestMethod -Uri http://localhost:8080/ -Method Post -ContentType 'application/json' -Body $body
~~~

## ៦. រោគវិនិច្ឆ័យ

- បើ <code>could not find driver</code>: ពិនិត្យថា Dockerfile ដំឡើង <code>pdo_mysql</code> ហើយបាន rebuild។
- បើ <code>Connection refused</code>: ពិនិត្យ database health និង app logs; app ត្រូវ retry ប្រសិនបើ DB ចាប់ផ្តើមយឺត។
- បើ <code>Access denied</code>: ផ្ទៀងផ្ទាត់ <code>.env</code> keys និង initial state របស់ named volume។
- បើ PHP file មិន update: build image ឡើងវិញ ព្រោះគម្រោងនេះ copy source ចូល image។

## ៧. Persistence, reset និងការប្រុងប្រយ័ត្ន

បញ្ឈប់ service ដោយ <code>docker compose down</code>; volume <code>task_data</code> នៅសល់។ ការលុប volume នឹងលុប tasks។ ប្រើ <code>docker compose down -v</code> តែនៅពេលចង់ reset database ក្នុង lab និងបានពិនិត្យថាគ្មានទិន្នន័យត្រូវរក្សា។

## ៨. ផែនការពង្រីកទៅ production

1. បន្ថែម authentication និង owner/authorization checks។
2. បន្ថែម database migrations និង validation tests។
3. ប្រើ Compose secrets ឬ secret manager ជំនួស password ក្នុង <code>.env</code>។
4. បន្ថែម readiness/health endpoint និង graceful retry។
5. បង្កើត multi-stage image និង run process ដោយសិទ្ធិតិចតួច។
6. Build, scan និង publish image តាម CI ដោយ tag commit SHA/digest។
7. រៀប backup/restore, monitoring, HTTPS reverse proxy និង rollback។

## លំហាត់បញ្ចប់

- បន្ថែម endpoint សម្រាប់ update និង delete task ដោយ prepared statements។
- បន្ថែម ownership field បន្ទាប់ពីបានបង្កើត authentication។
- បង្ហាញថា task នៅសល់ក្រោយ recreate app container។
- សរសេររបាយការណ៍មួយអំពី request flow: Browser → Apache/PHP → service DNS <code>db</code> → MySQL volume។

## ឯកសារយោង

- [Docker Compose getting started](https://docs.docker.com/compose/gettingstarted/)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [PHP PDO](https://www.php.net/manual/en/book.pdo.php)
- [PHP JSON](https://www.php.net/manual/en/book.json.php)
