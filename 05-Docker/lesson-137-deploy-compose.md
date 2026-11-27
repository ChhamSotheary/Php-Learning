# មេរៀនទី ១៣៧៖ Deploy Compose app ទៅ server

## គោលដៅ

- រៀបចំការដាក់ PHP app ទៅ server តែមួយដោយមានវិន័យ។
- ទាញ image ដែល build រួចជំនួសការកែ source លើ server។
- មាន backup, health check និង rollback មុន release។

## ១. តួនាទីរបស់ server

Server ត្រូវមាន OS និង Docker Engine ដែល update, firewall, storage និងការចូល SSH មានសុវត្ថិភាព។ កុំបើក database port ទៅ internet។ Public traffic គួរចូលតាម reverse proxy ដែលគ្រប់គ្រង TLS និងបញ្ជូនទៅ application port។

## ២. រៀបចំ deployment files

រក្សា Compose file សម្រាប់ production ដែលប្រើ image tag ជាក់លាក់ និងមិន bind-mount source code។ Secret ត្រូវបានផ្គត់ផ្គង់ដោយ secret manager ឬ file ដែលមានសិទ្ធិចង្អៀត។ កុំចម្លង <code>.env</code> production ទៅ Git repository។

គំរូ service មួយ៖

~~~yaml
services:
  app:
    image: ghcr.io/your-lowercase-owner/php-app:RELEASE_TAG
    restart: unless-stopped
    expose:
      - "80"
~~~

<code>expose</code> គ្រាន់តែបញ្ជាក់ port សម្រាប់ network ក្នុង Compose; វាមិន publish port ទៅ host ដោយខ្លួនឯងទេ។ ជាធម្មតា reverse proxy ភ្ជាប់ទៅ app ក្នុង network ផ្ទៃក្នុង។

## ៣. Release flow

1. Build image ក្នុង CI ពី commit ដែលបាន review និងបោះពុម្ពតាម immutable tag/digest។
2. Backup database ហើយផ្ទៀងផ្ទាត់ថាអាច restore បាន។
3. ដាក់ Compose file/version និង secret ទៅ server តាម channel ដែលមានសុវត្ថិភាព។
4. ពិនិត្យ config មុន deploy ដោយ <code>docker compose config</code> ហើយពិនិត្យថា target project/server ត្រឹមត្រូវ។
5. Pull image និងអនុវត្ត update:

~~~bash
docker compose pull
docker compose up -d --remove-orphans
docker compose ps
docker compose logs --tail=100 app
~~~

6. ពិនិត្យ health endpoint និងធ្វើ smoke check ដោយមិនបញ្ចេញទិន្នន័យរសើប។
7. កត់ត្រា release tag/digest និងលទ្ធផល deployment។

## ៤. Rollback និង database migration

រក្សា Compose version មុនសម្រាប់ rollback ទៅ image tag ចាស់។ Database schema migration អាចមិនអាច rollback ដោយសុវត្ថិភាពបានទេ; រៀបចំ migration ដែលអាចដំណើរការជាមួយ release ចាស់/ថ្មីបណ្តោះអាសន្ន និងមាន backup មុនផ្លាស់ប្តូរ។ កុំចាត់ទុកការប្តូរ image ថាជា backup database។

## ៥. Compose និងកម្រិតរបស់វា

Compose សាកសមសម្រាប់ការគ្រប់គ្រង app លើ host មួយ។ បើត្រូវការការកំណត់ schedule លើ node ច្រើន, failover និង rolling deployment ត្រូវវាយតម្លៃ orchestration platform ដែលសមនឹងប្រតិបត្តិការ។ មិនចាំបាច់បន្ថែម platform ស្មុគស្មាញ បើ project មិនមានតម្រូវការ។

## លំហាត់

សរសេរ release checklist និង rollback procedure សម្រាប់ app សាកល្បង។ បញ្ចូលអ្នកទទួលខុសត្រូវ, image digest, backup location និង health check។

## ឯកសារយោង

- [Compose in production](https://docs.docker.com/compose/how-tos/production/)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
