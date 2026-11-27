# មេរៀនទី ១៣០៖ Composer និង Multi-stage build

## គោលដៅ

- ដំឡើង Composer dependencies ក្នុង image build។
- យល់ពី builder stage និង runtime stage។
- កាត់បន្ថយឯកសារ និង tool មិនចាំបាច់ក្នុង runtime image។

## ១. ហេតុអ្វី multi-stage?

Build អាចត្រូវការ Composer និង dependency build tools ខណៈ runtime ត្រូវការតែ PHP, extension, source និង vendor packages។ Multi-stage build ធ្វើឱ្យយើងចម្លង artifact ចាំបាច់ពី stage មួយទៅ stage មួយទៀត ដោយមិនយក tool ទាំងអស់ទៅ runtime។

គំរូនេះសន្មតថា project មាន <code>composer.json</code>, <code>composer.lock</code> និង <code>src/</code>។ កែឈ្មោះ folder តាមកម្មវិធីរបស់អ្នក។

## ២. Dockerfile មានពីរ stage

~~~dockerfile
FROM php:8.4-cli AS vendor
WORKDIR /app
RUN docker-php-ext-install pdo_mysql
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
COPY composer.json composer.lock ./
RUN composer install --no-dev --prefer-dist --no-interaction --no-progress --no-scripts

FROM php:8.4-apache AS runtime
RUN docker-php-ext-install pdo_mysql
WORKDIR /var/www/html
COPY src/ /var/www/html/
COPY --from=vendor /app/vendor/ /var/www/html/vendor/
~~~

<code>vendor</code> stage ទាញ dependency; <code>runtime</code> stage មាន PHP Apache និង extension ដែល app ត្រូវការ។ <code>--no-dev</code> មិនដាក់ development dependency ទៅ release; <code>--no-scripts</code> ជៀសវាងដំណើរការ Composer scripts មុន source code ត្រូវបានចម្លង។ សម្រាប់ framework អាចត្រូវកែ workflow ដើម្បីរត់ scripts ដែលចាំបាច់បន្ទាប់ពី source មានរួច។

## ៣. Platform requirements

Builder និង runtime គួរមាន PHP version និង extensions ដែល app ត្រូវការ។ បើ Composer ប្រាប់ថា extension មិនមាន សូមដំឡើង extension ត្រឹមត្រូវក្នុង builder និង runtime។ កុំប្រើ <code>--ignore-platform-reqs</code> ដើម្បីលាក់បញ្ហា ហើយសង្ឃឹមថាកម្មវិធីនឹងដំណើរការ។

សម្រាប់ production គួរពិនិត្យ PHP/Composer image tags និង pin digest តាម release policy។ Tag <code>composer:2</code> ងាយរៀន ប៉ុន្តែអាចចង្អុលទៅ version ថ្មីនៅថ្ងៃក្រោយ។

## ៤. Build និងពិនិត្យទំហំ

~~~bash
docker build -t php-composer-app:1.0 .
docker image ls php-composer-app
docker run --rm php-composer-app:1.0 php -v
~~~

បើ image មិន build, ពិនិត្យថា Composer manifest មាននៅ build context, lock file ត្រូវបាន commit និង <code>.dockerignore</code> មិនបានដកឯកសារដែលត្រូវការ។

## ៥. ការកែលម្អបន្ត

- ប្រើ lock file ដើម្បីឱ្យ dependency version ស្ថិរភាព។
- ចម្លង manifest មុន source ដើម្បីរក្សា dependency cache។
- ចម្លងតែ production dependency ទៅ runtime stage។
- ប្រើ <code>.dockerignore</code> ដើម្បីកុំឱ្យ <code>.env</code>, <code>.git</code>, log និង <code>vendor</code> ចូល context បើ build កំពុងបង្កើតវាថ្មី។
- ពិនិត្យថា Composer scripts, migrations និង cache warmup ត្រូវធ្វើនៅពេល build ឬពេល deploy។

## លំហាត់

យក PHP project ដែលមាន Composer ហើយបង្កើត Dockerfile multi-stage ផ្ទាល់ខ្លួន។ ប្រៀបធៀប package ដែលមានក្នុង vendor stage និង runtime stage ហើយពន្យល់ពី extension ដែលត្រូវមាននៅ runtime។

## ឯកសារយោង

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [Composer documentation](https://getcomposer.org/doc/)
