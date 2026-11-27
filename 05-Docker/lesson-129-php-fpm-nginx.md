# មេរៀនទី ១២៩៖ PHP-FPM និង Nginx ជា services ដាច់ដោយឡែក

## គោលដៅ

- បែងចែកការងារ HTTP របស់ Nginx និង PHP execution របស់ PHP-FPM។
- កំណត់ FastCGI upstream ទៅ service name ក្នុង Compose។
- យល់ថា ports ខាងក្នុងមិនចាំបាច់ publish ទាំងអស់។

## ១. រចនាសម្ព័ន្ធ project

រៀបចំឯកសារដូចនេះ៖

~~~text
project/
├── compose.yaml
├── src/
│   └── index.php
└── docker/
    ├── php/
    │   └── Dockerfile
    └── nginx/
        └── default.conf
~~~

ឯកសារ <code>src/index.php</code>៖

~~~php
<?php
declare(strict_types=1);
echo '<h1>PHP-FPM ជាមួយ Nginx</h1>';
echo '<p>PHP ' . htmlspecialchars(PHP_VERSION) . '</p>';
~~~

## ២. សង់ PHP-FPM image

ឯកសារ <code>docker/php/Dockerfile</code>៖

~~~dockerfile
FROM php:8.4-fpm
WORKDIR /var/www/html
COPY src/ /var/www/html/
~~~

FPM ទទួល FastCGI request នៅ port 9000។ Port នេះមិនមែន HTTP ដូច្នេះ browser មិនគួរភ្ជាប់ទៅវាដោយផ្ទាល់។

## ៣. កំណត់ Nginx

ឯកសារ <code>docker/nginx/default.conf</code>៖

~~~nginx
server {
    listen 80;
    server_name _;
    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        try_files $uri =404;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass php:9000;
    }
}
~~~

ចំណុចសំខាន់គឺ <code>fastcgi_pass php:9000</code>។ <code>php</code> ជា service name ដែល Compose resolve តាម DNS។ Nginx ក៏ត្រូវមើលឃើញ source file នៅ path ដូចគ្នា ដើម្បីបញ្ជូន <code>SCRIPT_FILENAME</code> ត្រឹមត្រូវ។

## ៤. Compose services

~~~yaml
services:
  php:
    build:
      context: .
      dockerfile: docker/php/Dockerfile
    volumes:
      - ./src:/var/www/html:ro

  nginx:
    image: nginx:1.29-alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./src:/var/www/html:ro
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php
~~~

នេះជាគំរូ development ដោយ bind mount source ជា read-only។ មានតែ Nginx ប៉ុណ្ណោះដែល publish port ទៅ host។ PHP-FPM នៅ internal network របស់ Compose។

## ៥. Run និង debug

~~~bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs -f nginx php
~~~

បើក <code>http://localhost:8080</code>។ បើ Nginx បង្ហាញ <code>502 Bad Gateway</code>, ពិនិត្យថា PHP service ដំណើរការឬទេ, Nginx និង PHP នៅ network ដូចគ្នា និង upstream hostname/port ត្រឹមត្រូវ។

## Production note

ក្នុង production គួរបង្កើត immutable image ដែលមាន source code ជាប់ក្នុង image ជំនួស bind mount ទៅ working tree។ ពិនិត្យ Nginx document root, routing និង file permissions ឱ្យសម framework; Laravel ជាទូទៅត្រូវ serve តែ folder <code>public</code>។

## លំហាត់

បន្ថែមឯកសារ static CSS ទៅ <code>src</code>, បើកតាម browser ហើយពន្យល់ថា Nginx អាច serve static asset ដោយមិនបញ្ជូនទៅ PHP បានយ៉ាងដូចម្តេច។

## ឯកសារយោង

- [PHP Official Image](https://hub.docker.com/_/php)
- [Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [Nginx documentation](https://nginx.org/en/docs/)
