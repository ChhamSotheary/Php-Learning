# មេរៀនទី ១២១៖ គ្រប់គ្រង Container ដោយ docker run

## គោលដៅ

- កំណត់ឈ្មោះ, detached mode, port mapping និង environment។
- យល់ host port ទល់នឹង container port។
- ប្រើ <code>docker exec</code> និង <code>--rm</code> តាមស្ថានភាព។

## ១. Run web container

~~~bash
docker run -d --name web-demo -p 8080:80 nginx:1.27-alpine
~~~

- <code>-d</code>: រត់នៅ background។
- <code>--name</code>: កំណត់ឈ្មោះងាយចាំ។
- <code>-p 8080:80</code>: map host port 8080 ទៅ port 80 ក្នុង container។
- <code>nginx:1.27-alpine</code>: image ដែលបង្កើត container។

បើក <code>http://localhost:8080</code>។ <code>EXPOSE</code> ក្នុង Dockerfile គ្រាន់តែ metadata; <code>-p</code> ជាអ្វីដែលបើក host port ពិតប្រាកដ។

## ២. ពិនិត្យ និងភ្ជាប់ចូល

~~~bash
docker ps
docker logs -f web-demo
docker exec -it web-demo sh
~~~

<code>exec</code> ចាប់ process ថ្មីក្នុង container ដែលកំពុងដំណើរការ។ ប្រើ shell សម្រាប់ inspect/debug តែប៉ុណ្ណោះ; ការកែឯកសារនៅក្នុង container ដោយដៃនឹងបាត់ពេលបង្កើតឡើងវិញ។

## ៣. Environment variable

~~~bash
docker run --rm -e APP_ENV=development php:8.4-cli php -r 'echo getenv("APP_ENV"), PHP_EOL;'
~~~

<code>-e NAME=value</code> បញ្ចូល configuration ទៅ process ក្នុង container។ កុំប្រើ command line ដើម្បីបញ្ចូល password ពិត ព្រោះវាអាចចូល shell history ឬ process metadata; ប្រើ Compose secrets ឬ secret store សម្រាប់ secret។

## ៤. Bind address និងការបើក port

<code>-p 127.0.0.1:8080:80</code> បើក port តែ loopback របស់ host សម្រាប់ local development។ <code>-p 8080:80</code> ជាទូទៅ bind លើ host interfaces ទាំងអស់ ហើយអាចអោយម៉ាស៊ីនផ្សេងក្នុង network ចូលបាន។ ជ្រើសតាមតម្រូវការ និង firewall។

## ៥. Resource និង restart options

អាចកំណត់ CPU/memory តាម runtime options និង policy។ សម្រាប់ one-shot command ប្រើ <code>--rm</code>; សម្រាប់ service ដែលត្រូវគ្រប់គ្រងរយៈពេលវែង ប្រើ Compose និង restart policy ដែលសមស្រប។ កុំច្រឡំ restart policy ជាមួយការកែ application crash។

## ជំហានសាកល្បង

1. Run Nginx លើ <code>127.0.0.1:8080:80</code>។
2. បើក browser ដើម្បីបញ្ជាក់ថា port mapping ដំណើរការ។
3. បើក <code>docker logs</code> និង <code>docker exec</code> ដើម្បី inspect។
4. បញ្ឈប់ និងលុប container។

## លំហាត់

Run PHP CLI container មួយដើម្បីបង្ហាញ PHP version រួចធ្វើម្តងទៀតដោយបន្ថែម environment variable។ កុំដាក់ secret ពិតក្នុង command ប្រវត្តិ។
