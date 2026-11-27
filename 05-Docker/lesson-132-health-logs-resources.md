# មេរៀនទី ១៣២៖ Health checks, logs និង resource limits

## គោលដៅ

- បែងចែក container running ពី application ready។
- កំណត់ healthcheck និងពិនិត្យស្ថានភាព service។
- តាមដាន logs និងប្រើ memory/CPU limit។

## ១. Running មិនស្មើ healthy

Container អាចមាន process កំពុងដំណើរការ ប៉ុន្តែ app មិនទាន់ត្រៀមទទួល request ឬ dependency មិនទាន់រួច។ Healthcheck សួរពីស្ថានភាពសេវាតាមលក្ខខណ្ឌដែលអ្នកកំណត់។ ជ្រើស probe ដែលតំណាងឱ្យអ្វីដែល app ត្រូវការ ហើយកុំធ្វើឱ្យ probe បង្កើត side effect។

ឧទាហរណ៍ Compose healthcheck សម្រាប់ MySQL៖

~~~yaml
services:
  db:
    image: mysql:8.4
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s
~~~

ការពិនិត្យនេះបញ្ជាក់ server process ឆ្លើយតប; វាមិនធានាថា schema/migration ឬ app query ទាំងអស់ដំណើរការត្រឹមត្រូវទេ។

## ២. មើល health និង logs

~~~bash
docker compose ps
docker inspect --format '{{json .State.Health}}' CONTAINER_NAME
docker compose logs --since=10m app
docker compose logs -f db
~~~

ប្រើ <code>docker compose ps</code> ដើម្បីមើល status និង health។ Logs គួរផ្ញើទៅ stdout/stderr ដើម្បីឱ្យ Docker log driver ប្រមូលបាន។ កំណត់ retention/rotation តាមបរិស្ថាន មិនដាក់ credential ឬ personal data ក្នុង log។

## ៣. Resource limit

ឧទាហរណ៍ run container សាកល្បងដែលមិនមែន workload ពិត៖

~~~bash
docker run --rm --memory=256m --cpus=1 nginx:1.29-alpine
~~~

Resource limit ជួយការពារ host ពី container មួយប្រើធនធានលើស ប៉ុន្តែ limit ទាបពេកអាចធ្វើឱ្យ process ត្រូវ kill ឬយឺត។ វាស់ការប្រើប្រាស់ធម្មតា រួចកំណត់ headroom និង alarm។

ក្នុង Compose អាចកំណត់ <code>deploy.resources.limits</code> តាម Compose implementation និង runtime ដែលប្រើ។ ផ្ទៀងផ្ទាត់ថា deployment tool អនុវត្តវាពិត មុនជឿលើ configuration។

## ៤. Restart និង recovery

Restart policy អាចចាប់ container ឡើងវិញពេល process ចេញ ប៉ុន្តែមិនជួសជុល bug, data corruption ឬ dependency ដែលមិនមានទេ។ ត្រូវមាន alert និង log សម្រាប់ស្វែងរកមូលហេតុ មិនគ្រាន់តែ restart ម្តងហើយម្តងទៀត។

## លំហាត់

បន្ថែម healthcheck ទៅ service database របស់អ្នក, បើក Compose ហើយពិនិត្យ state។ បង្កើត endpoint readiness សម្រាប់ PHP app ហើយកំណត់អ្វីដែលវាគួរពិនិត្យ និងអ្វីដែលមិនគួរពិនិត្យ។

## ឯកសារយោង

- [Compose startup order and healthcheck](https://docs.docker.com/compose/how-tos/startup-order/)
- [docker stats](https://docs.docker.com/reference/cli/docker/container/stats/)
- [Docker logging](https://docs.docker.com/engine/logging/)
