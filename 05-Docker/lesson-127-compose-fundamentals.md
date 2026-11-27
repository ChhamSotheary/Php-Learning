# មេរៀនទី ១២៧៖ Docker Compose មូលដ្ឋាន

## គោលដៅ

- ពិពណ៌នា multi-container app ជា YAML file។
- ប្រើ Compose ដើម្បី build, start, inspect និង stop services។
- យល់ពី service, network, volume និង interpolation។

## ១. Compose ជាអ្វី?

Compose ជាវិធីកំណត់ services របស់កម្មវិធីក្នុងឯកសារ <code>compose.yaml</code> រួចបញ្ជាឱ្យ Docker បង្កើតបរិស្ថានទាំងមូល។ វាសមស្របសម្រាប់ development និង single-host deployment តាមសមត្ថភាពរបស់ project។ Compose មិនមែនជា scheduler សម្រាប់ cluster ច្រើន node ទេ។

ឧទាហរណ៍ service តែមួយ៖

~~~yaml
services:
  web:
    image: nginx:1.27-alpine
    ports:
      - "127.0.0.1:8080:80"
~~~

មិនចាំបាច់ដាក់ key <code>version</code> ចាស់ៗក្នុង Compose file ថ្មីទេ។ Compose អាន schema បច្ចុប្បន្នពីឯកសារដោយស្វ័យប្រវត្តិ។

## ២. ជំហានរត់ service

រក្សា YAML ខាងលើជា <code>compose.yaml</code> រួចរត់៖

~~~bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs -f web
docker compose exec web nginx -v
docker compose down
~~~

- <code>config</code> បង្ហាញ/ពិនិត្យ configuration ដែល Compose បានបកស្រាយ។
- <code>up -d</code> បង្កើត និងដំណើរការ service នៅ background។
- <code>ps</code> បង្ហាញស្ថានភាព។
- <code>logs -f</code> តាមដាន log។
- <code>exec</code> រត់ command ក្នុង service ដែលកំពុងដំណើរការ។
- <code>down</code> បញ្ឈប់ និងលុប container/network របស់ project; ឯកសារក្នុង host និង named volume ជាទូទៅនៅដដែល។

## ៣. Compose project និង DNS

ឈ្មោះ service គឺ hostname ដែល service ផ្សេងក្នុង network របស់ Compose ប្រើបាន។ Compose បង្កើត project network តាមលំនាំដើម ហើយបង្កើត/ធ្វើបច្ចុប្បន្នភាព container តាម file។ កុំសន្មតថា container IP មានលំនឹង។

## ៤. Config និង secret

Compose អាចទាញតម្លៃពី environment របស់ host ឬ file <code>.env</code> សម្រាប់ interpolation។ <code>.env</code> គឺជាជំនួយសម្រាប់ local configuration មិនមែនជា secret vault ទេ។ បន្ថែម <code>.env</code> ទៅ <code>.gitignore</code> ហើយកុំ commit credential។ សម្រាប់ production សូមប្រើ secret manager ឬ Compose secrets តាមរបៀប deployment។

## កំហុសទូទៅ

- រត់ command នៅ folder ខុស ហើយ Compose រក <code>compose.yaml</code> មិនឃើញ។
- <code>docker compose exec</code> លើ service ដែលមិនទាន់ start។
- ប្តូរ image tag តែមិន recreate service: ប្រើ <code>docker compose up -d --build</code> ពេលត្រូវ build ថ្មី។
- ប្រើ <code>down -v</code> ដោយមិនដឹងថាវាលុប volume និងទិន្នន័យ។

## លំហាត់

បន្ថែម service Nginx ទីពីរដែល publish host port ផ្សេង។ ពិនិត្យ <code>docker compose config</code>, បើកទាំងពីរក្នុង browser ហើយពន្យល់ថាហេតុអ្វី host port មិនអាចជាលេខដូចគ្នាបាន។

## ឯកសារយោង

- [Compose getting started](https://docs.docker.com/compose/gettingstarted/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
