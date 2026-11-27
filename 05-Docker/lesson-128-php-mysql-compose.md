# មេរៀនទី ១២៨៖ ដំណើរការ PHP និង MySQL ជាមួយ Compose

## គោលដៅ

- បង្កើត PHP និង MySQL services ដែលទាក់ទងគ្នាតាម DNS។
- រក្សា database ក្នុង named volume។
- ប្រើ app database user ជំនួស root សម្រាប់ request របស់កម្មវិធី។

## ១. បង្កើតឯកសារគម្រោង

Folder នេះមាន <code>Dockerfile</code>, <code>compose.yaml</code>, <code>.env.example</code>, <code>.gitignore</code> និង <code>src/index.php</code>។ បង្កើត <code>.env</code> ចម្លងពី <code>.env.example</code> ហើយកំណត់ password សាកល្បង។ កុំ commit <code>.env</code>។

ឯកសារ <code>.env.example</code>៖

~~~dotenv
DB_NAME=learning
DB_USER=app
DB_PASSWORD=change-this-local-password
DB_ROOT_PASSWORD=change-this-root-password
~~~

ឯកសារ <code>.gitignore</code>៖

~~~text
.env
~~~

## ២. Dockerfile

~~~dockerfile
FROM php:8.4-apache
RUN docker-php-ext-install pdo_mysql
COPY src/ /var/www/html/
~~~

## ៣. PHP code

បង្កើត <code>src/index.php</code>៖

~~~php
<?php
declare(strict_types=1);

$host = getenv('DB_HOST') ?: 'db';
$db = getenv('DB_NAME') ?: 'learning';
$user = getenv('DB_USER') ?: 'app';
$password = getenv('DB_PASSWORD') ?: '';

try {
    $pdo = new PDO(
        "mysql:host={$host};dbname={$db};charset=utf8mb4",
        $user,
        $password,
        [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]
    );
    echo 'PHP connected to MySQL. PHP ' . htmlspecialchars(PHP_VERSION);
} catch (PDOException $exception) {
    http_response_code(503);
    echo 'Database is not ready. Retry the request shortly.';
}
~~~

សម្រាប់ production កុំបង្ហាញ exception ពេញ ឬ SQL details ជូនអ្នកប្រើ។ Log ព័ត៌មានបច្ចេកទេសទៅកន្លែងដែលមានការគ្រប់គ្រងសិទ្ធិ។

## ៤. Compose file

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
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 5s
      timeout: 3s
      retries: 20
      start_period: 20s

volumes:
  mysql_data:
~~~

Compose អានតម្លៃ <code>${...}</code> ពី shell environment ឬ <code>.env</code> នៅជាប់ Compose file។ <code>db</code> គឺ hostname ដែល PHP ប្រើ។ <code>depends_on</code> ជាមួយ <code>service_healthy</code> រង់ចាំ healthcheck ដំបូង ប៉ុន្តែកម្មវិធីនៅតែគួរមាន retry/backoff ព្រោះ database អាចឈប់ឬ restart ពេលក្រោយ។

## ៥. រត់ និងសង្កេត

~~~bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f app db
~~~

បើក <code>http://localhost:8080</code>។ បញ្ឈប់ service ដោយ <code>docker compose down</code>។ Named volume <code>mysql_data</code> រក្សាទិន្នន័យសម្រាប់ការបើកម្តងក្រោយ។

**កុំប្រើ <code>docker compose down -v</code> លុះត្រាតែចង់លុប database ទាំងស្រុង។** សាកល្បងលុប volume តែក្នុង lab ដែលមិនមានទិន្នន័យត្រូវការ។

## ៦. កំណត់សុវត្ថិភាព និងដាក់ប្រើប្រាស់

ឧទាហរណ៍នេះ local lab ប៉ុណ្ណោះ: password ក្នុង <code>.env</code> ជា secret សម្រាប់ការរៀន ហើយ MySQL tag ត្រូវធ្វើបច្ចុប្បន្នភាពតាម policy របស់ project។ កុំ commit password ឬ expose database port ទៅ host ដោយមិនចាំបាច់។ សម្រាប់ production ប្រើ secret manager, backup និងកំណត់ version/digest ដែលបានសាកល្បង។

## កំហុសទូទៅ

- <code>could not find driver</code>: build PHP image ឱ្យមាន <code>pdo_mysql</code> រួច build ឡើងវិញ។
- <code>Access denied</code>: ផ្ទៀងផ្ទាត់ DB user/password និង initialize volume។
- <code>Connection refused</code>: ពិនិត្យ logs/health របស់ <code>db</code> ហើយបន្ថែម retry ក្នុង app។
- ប្រើ <code>localhost</code> ជា DB_HOST: ក្នុង app container វាសំដៅលើខ្លួន app មិនមែន MySQL។

## លំហាត់

បន្ថែម table <code>notes</code> និង endpoint សាកល្បងដែលអាន row មួយតាម PDO prepared statement។ មិនទទួល SQL ពី query string ហើយមិនបង្ហាញ credential ទៅ HTML។

## ឯកសារយោង

- [Compose getting started](https://docs.docker.com/compose/gettingstarted/)
- [MySQL Official Image](https://hub.docker.com/_/mysql)
- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
