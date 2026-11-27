# មេរៀនទី ១៣៣៖ Debugging container និង Compose

## គោលដៅ

- ធ្វើរោគវិនិច្ឆ័យតាមស្រទាប់ ដោយចាប់ពី process រហូតដល់ network។
- ប្រើ logs, inspect, exec និង Compose commands។
- ជៀសវាងការកែ container ដោយដៃជំនួសការកែ source/config។

## ១. ចាប់ផ្តើមពីស្ថានភាព

~~~bash
docker compose ps
docker compose logs --tail=100 app
docker compose logs --tail=100 db
docker compose config
~~~

មើលថា service ចេញភ្លាម, unhealthy ឬកំពុង restart។ អាន error ដំបូងក្នុង log មុន error បន្តបន្ទាប់ ព្រោះវាអាចជាមូលហេតុចម្បង។

## ២. ពិនិត្យ process និង filesystem

~~~bash
docker compose exec app php -v
docker compose exec app php -m
docker compose exec app pwd
docker compose exec app ls -la /var/www/html
~~~

បញ្ជាក់ថា PHP version/extension មាន, working directory ត្រឹមត្រូវ និង source file ត្រូវបានចម្លង ឬ mount។ <code>exec</code> ប្រើសម្រាប់ពិនិត្យ; ការកែឯកសារក្នុង container នឹងបាត់ពេល container ត្រូវ recreate។

## ៣. ពិនិត្យ network និង DNS

~~~bash
docker network ls
docker network inspect PROJECT_default
docker compose exec app getent hosts db
~~~

Service ទាំងពីរត្រូវនៅ network ដែលអាចទាក់ទងគ្នា។ ប្រើ service name ដូចជា <code>db</code> ជា hostname។ មិនចាំបាច់ publish port database ទៅ host ដើម្បីឱ្យ app service ចូលបានទេ។

## ៤. ពិនិត្យ config និង mounts

~~~bash
docker inspect CONTAINER_NAME
docker compose config
docker compose ps
~~~

ផ្ទៀងផ្ទាត់ environment keys ដោយកុំបង្ហាញតម្លៃ secret។ ពិនិត្យ mount source/target និង read-only flag។ បើ path លើ host ខុស ឬ file mount ទៅ directory ដែលមិនត្រូវ អ្នកអាចឃើញឯកសារចាស់ ឬ directory ទទេ។

## ៥. បញ្ហាដែលជួបញឹកញាប់

- **Port already allocated**: ជ្រើស host port ផ្សេង ឬរក process ដែលប្រើ port។
- **502 Bad Gateway**: ពិនិត្យ PHP-FPM status, network, upstream name និង port។
- **Connection refused**: dependency មិនទាន់ ready ឬ app ប្រើ hostname/port ខុស។
- **Permission denied**: ពិនិត្យ container UID/GID និង mount permissions; កុំបើកសិទ្ធិ <code>777</code> ដោយស្វ័យប្រវត្តិ។
- **Old code appears**: ពិនិត្យថាតើកូដបាន bind mount ឬ image បាន rebuild/recreate។
- **Container exits**: container គ្រប់គ្រងតាម lifecycle របស់ main process; ពិនិត្យ CMD/ENTRYPOINT និង logs។

## លំហាត់

បិទ database service ក្នុង lab ដោយ Compose, ពិនិត្យឥរិយាបថ PHP, បើកវាវិញ ហើយកត់ត្រា command និង log ដែលជួយរកមូលហេតុ។ កុំប្រើទិន្នន័យ production។

## ឯកសារយោង

- [Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [docker inspect](https://docs.docker.com/reference/cli/docker/inspect/)
- [Compose CLI](https://docs.docker.com/reference/cli/docker/compose/)
