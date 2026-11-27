# មេរៀនទី ១២៤៖ Build context, .dockerignore និង build cache

## គោលដៅ

- យល់ថា Docker ផ្ញើឯកសារណាខ្លះទៅ build engine។
- ការពារឯកសារមិនពាក់ព័ន្ធ និង secret ពី build context។
- រៀបលំដាប់ instruction ដើម្បីប្រើ cache បានល្អ។

## ១. Build context ជាអ្វី?

ពេលរត់ <code>docker build -t app .</code>, <code>.</code> គឺជា build context។ Docker អាចអានឯកសារក្នុង context នោះ ដើម្បីប្រើជាមួយ <code>COPY</code> ឬ <code>ADD</code>។ Context ធំធ្វើឱ្យការផ្ទេរ និង build យឺត ហើយអាចនាំឯកសាររសើបចូល build ដោយចៃដន្យ។

## ២. បង្កើត .dockerignore

បន្ថែម <code>.dockerignore</code> នៅ root នៃ project៖

~~~text
.git
.env
.env.*
vendor
node_modules
storage/logs/*
tests
*.log
~~~

កែបញ្ជីឱ្យសមនឹង project។ ឧទាហរណ៍ កុំដក <code>vendor</code> ប្រសិនបើ image ត្រូវការ dependency ដែលបាន install មុន build។ <code>.dockerignore</code> ដកឯកសារចេញពី build context; វាមិនមែនជាច្បាប់ runtime volume ឬការការពារ secret នៅពេល container ដំណើរការទេ។

## ៣. Cache និងលំដាប់ Dockerfile

Docker អាចប្រើលទ្ធផលពី build មុន ប្រសិនបើ instruction និង input មិនផ្លាស់ប្តូរ។ ដាក់ឯកសារដែលផ្លាស់ប្តូរញឹកញាប់នៅខាងក្រោយ៖

~~~dockerfile
FROM php:8.4-cli
WORKDIR /app
COPY composer.json composer.lock ./
RUN php -v
COPY . .
CMD ["php", "-S", "0.0.0.0:8000", "-t", "public"]
~~~

គំរូនេះបង្ហាញគំនិតរៀបលំដាប់តែប៉ុណ្ណោះ។ បើ project ប្រើ Composer ត្រូវដំឡើង Composer និងដំណើរការ <code>composer install</code> តាមមេរៀន Multi-stage build។ កុំទុក <code>RUN php -v</code> ជា build step មិនចាំបាច់ក្នុង production។

បើ <code>composer.json</code> និង <code>composer.lock</code> មិនបានផ្លាស់ប្តូរ layer dependency អាចប្រើ cache ទោះបី source code កែប្រែក៏ដោយ។ បន្ទាប់មក <code>COPY . .</code> នឹងបង្កើត layer ថ្មីតែផ្នែក source។

## ៤. ពិនិត្យអ្វីដែលចូល build

~~~bash
docker build --no-cache -t php-demo:inspect .
~~~

កុំប្រើ <code>--no-cache</code> ជាប្រចាំ ព្រោះវាបង្ខំឱ្យធ្វើការងារឡើងវិញ និងបង្កើនពេល build។ វាមានប្រយោជន៍ពេលស៊ើបមូលហេតុ cache ឬត្រូវបានទាមទារដោយ workflow ជាក់លាក់។

## កំហុសទូទៅ

- <code>.env</code> ត្រូវបាន <code>COPY</code> ចូល image៖ ពិនិត្យ <code>.dockerignore</code> និង Dockerfile។
- Context មាន <code>vendor</code> ធំមិនចាំបាច់៖ ដកចេញហើយដំឡើង dependency ក្នុង build ឬបង្កើត dependency តាម workflow។
- ដាក់ <code>COPY . .</code> មុនការដំឡើង dependency៖ ការកែ file ណាមួយអាចបំបែក cache របស់ dependency។
- គិតថា <code>.dockerignore</code> ការពារ bind mount៖ វាមានឥទ្ធិពលតែក្នុង build context។

## ជំហានអនុវត្ត

1. បង្កើត <code>.env</code> សាកល្បងមួយដែលគ្មាន password ពិត។
2. Build image ហើយពិនិត្យ Dockerfile ថាមិនបានចម្លង file នោះចូលទេ។
3. បង្កើត file log ធំមួយ និងបន្ថែម pattern ដើម្បីលុបវាពី context។
4. Build ពីរដង ហើយមើលថា layer ណាខ្លះ cache hit។

## លំហាត់

បង្កើត <code>.dockerignore</code> សម្រាប់ Laravel project ដោយបញ្ចូល log, cache ដែលអាចបង្កើតឡើងវិញ និង Git metadata ប៉ុន្តែរក្សា source code និង lock file។

## ឯកសារយោង

- [Build context](https://docs.docker.com/build/concepts/context/)
- [Dockerfile .dockerignore](https://docs.docker.com/build/building/context/#dockerignore-files)
- [Build cache optimization](https://docs.docker.com/build/cache/optimize/)
