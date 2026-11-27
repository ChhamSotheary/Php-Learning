# មេរៀនទី ១២៦៖ Docker networking និង DNS

## គោលដៅ

- យល់ពីការទំនាក់ទំនងរវាង host និង containers។
- បង្កើត user-defined bridge network។
- ប្រើឈ្មោះ container/service ជំនួស IP ដែលអាចផ្លាស់ប្តូរ។

## ១. Host port និង container port

Port mapping ដូចជា <code>-p 127.0.0.1:8080:80</code> បញ្ជូនចរាចរណ៍ពី host port 8080 ទៅ container port 80។ Container ពីរអាចស្តាប់ port 80 ដូចគ្នា ប្រសិនបើមិន map ទៅ host port ដដែល។ Database ដែលទាក់ទងតែពី application container មិនចាំបាច់ publish ទៅ host ទេ។

## ២. បង្កើត network និងសាកល្បង DNS

~~~bash
docker network create php-lab
docker run -d --name web-lab --network php-lab nginx:1.27-alpine
docker run --rm --network php-lab busybox:1.36 wget -qO- http://web-lab
docker rm -f web-lab
docker network rm php-lab
~~~

នៅលើ user-defined bridge network Docker ផ្តល់ DNS សម្រាប់ឈ្មោះ container ដែលភ្ជាប់ network នោះ។ ដូច្នេះ client អាចប្រើ <code>web-lab</code> ជា hostname ជំនួសការចងចាំ IP address។

## ៣. ចែក network តាមតួនាទី

ក្នុង PHP app ធម្មតា:

- Browser → host port ដែលបាន publish លើ web service។
- Nginx → PHP-FPM តាមឈ្មោះ service និង internal port <code>9000</code>។
- PHP → database តាម hostname របស់ database service និង port <code>3306</code>។
- Database port មិន publish ទៅ host លុះត្រាតែចាំបាច់សម្រាប់ local tool។

Compose នឹងបង្កើត network សម្រាប់ project និង DNS ឈ្មោះ service ដោយស្វ័យប្រវត្តិ; មេរៀន Compose បង្ហាញការប្រើប្រាស់។

## ៤. មូលហេតុដែលមិនគួរចាក់ IP ក្នុង config

IP container អាចប្តូរពេល container recreate។ កំណត់ hostname ជា service name ដូចជា <code>db</code> ក្នុង connection string។ ក្នុង PHP, host <code>localhost</code> មានន័យថា container PHP ខ្លួនឯង មិនមែន container database ទេ។

## ៥. Network isolation

Network អាចកំណត់ថា service ណាអាចទាក់ទងគ្នា។ បំបែក public-facing web layer និង internal data layer តាមស្ថានភាព។ Network isolation ជួយកាត់បន្ថយផ្លូវចូល ប៉ុន្តែមិនជំនួស authentication, firewall, TLS ឬការកំណត់សិទ្ធិរបស់ database ទេ។

## កំហុសទូទៅ

- Map <code>3306:3306</code> ទៅ host ដោយមិនចាំបាច់។
- ប្រើ <code>localhost</code> ក្នុង PHP container ដើម្បីរក database container។
- ដាក់ IP ដាច់ខាតក្នុង <code>.env</code> ហើយវាខូចក្រោយ recreate។
- ភ្លេចភ្ជាប់ containers ទៅ network ដូចគ្នា។

## លំហាត់

គូសប្លង់ network សម្រាប់ Nginx, PHP-FPM, MySQL និង browser។ សរសេរថា port ណាដែលត្រូវ publish ទៅ host និង port ណាដែលគួរនៅតែ internal។

## ឯកសារយោង

- [Docker networking](https://docs.docker.com/engine/network/)
- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
