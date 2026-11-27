# មេរៀនទី ១២៣៖ សរសេរ Dockerfile ដំបូងសម្រាប់ PHP

## គោលដៅ

- បង្កើតកម្មវិធី PHP សាមញ្ញ និងបង្កើត image ពីវា។
- យល់ពី <code>FROM</code>, <code>WORKDIR</code>, <code>COPY</code>, <code>EXPOSE</code> និង <code>CMD</code>។
- ដំណើរការ PHP development server ក្នុង container។

## ១. រៀបចំ project សាកល្បង

បង្កើត folder ថ្មីឈ្មោះ <code>php-docker-demo</code> ហើយបន្ថែមឯកសារពីរខាងក្រោម។

ឯកសារ <code>index.php</code>៖

~~~php
<?php
declare(strict_types=1);

echo '<h1>សួស្តីពី PHP ក្នុង Docker!</h1>';
echo '<p>PHP version: ' . PHP_VERSION . '</p>';
~~~

ឯកសារ <code>Dockerfile</code>៖

~~~dockerfile
FROM php:8.4-cli
WORKDIR /app
COPY index.php .
EXPOSE 8000
CMD ["php", "-S", "0.0.0.0:8000", "-t", "/app"]
~~~

<code>FROM</code> ជ្រើស runtime មូលដ្ឋាន។ <code>WORKDIR</code> កំណត់ទីតាំងសម្រាប់ instruction បន្ទាប់។ <code>COPY</code> បញ្ចូលឯកសារទៅ image។ <code>EXPOSE</code> ជាការបញ្ជាក់ port ដែលកម្មវិធីប្រើ ប៉ុន្តែមិនបើក port លើ host ដោយខ្លួនឯងទេ។ <code>CMD</code> ជា process លំនាំដើមរបស់ container។

## ២. Build និង run

នៅក្នុង folder project រត់៖

~~~bash
docker build -t php-docker-demo:1.0 .
docker image ls
docker run --rm -p 127.0.0.1:8000:8000 php-docker-demo:1.0
~~~

ចំណុច <code>.</code> ចុងក្រោយមានន័យថា build context ជា folder បច្ចុប្បន្ន។ បើក <code>http://localhost:8000</code>។ PHP built-in server ត្រូវ bind ទៅ <code>0.0.0.0</code> នៅក្នុង container ដើម្បីឱ្យ port mapping អាចទៅដល់ process។

បញ្ឈប់ដោយចុច <code>Ctrl+C</code>។ ព្រោះមាន <code>--rm</code>, container ដែលឈប់នឹងត្រូវលុបដោយស្វ័យប្រវត្តិ។

## ៣. Image មិនមែន source folder

បន្ទាប់ពី build ការកែ <code>index.php</code> នៅលើ host មិនធ្វើឱ្យ image ផ្លាស់ប្តូរទេ។ ត្រូវ build image ម្តងទៀត ដើម្បីដាក់កូដថ្មី។ នៅមេរៀនក្រោយនឹងប្រើ bind mount សម្រាប់ development ហើយប្រើ image ដែលបាន build សម្រាប់ release។

## ៤. ហេតុអ្វីចាប់ផ្តើមពី PHP CLI?

នេះគ្រាន់តែជាឧទាហរណ៍រៀន Dockerfile។ Built-in server សមស្របសម្រាប់ development/test សាមញ្ញ មិនគួរប្រើជំនួស production web server។ សម្រាប់ web app ពិតអាចប្រើ Apache image ឬ PHP-FPM ជាមួយ Nginx តាម architecture របស់ project។

## កំហុសទូទៅ

- ភ្លេច <code>-p</code>: container ដំណើរការ ប៉ុន្តែ browser ពី host ចូលមិនបាន។
- ប្រើ <code>127.0.0.1</code> ជា bind address នៅក្នុង container: port មិនអាចទៅដល់ពី host បាន។
- បង្កើត Dockerfile ឈ្មោះ <code>dockerfile.txt</code>: Docker ត្រូវការឈ្មោះ <code>Dockerfile</code> ត្រឹមត្រូវ ឬកំណត់ <code>-f</code>។
- ប្រើ <code>latest</code>: មិនបានចាក់សោ PHP version ដើម្បីធ្វើ build ដដែល។

## លំហាត់

បន្ថែមទំព័របង្ហាញម៉ោងបច្ចុប្បន្ន ដោយប្រើ PHP <code>date()</code>។ Build image ជា tag <code>1.1</code> រួច run នៅ port host <code>8001</code>។ ពន្យល់ថា <code>8001:8000</code> មានន័យអ្វី។

## ឯកសារយោង

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [PHP Docker Official Image](https://hub.docker.com/_/php)
- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
