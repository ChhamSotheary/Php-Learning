# មេរៀនទី ១៣៨៖ Docker Swarm និង orchestration

## គោលដៅ

- យល់ពី service, replica, manager និង worker node។
- សាកល្បង replicated service ក្នុង Docker Swarm លើ lab host។
- ស្គាល់ភាពខុសគ្នារវាង container command និង service command។

## ១. Orchestration ជាអ្វី?

Orchestrator គ្រប់គ្រង workload នៅលើ node ច្រើន ដូចជា replicas, placement, restart និង network។ Docker Swarm ជា orchestration mode ដែលមានជាមួយ Docker Engine។ វាមាន service scheduler និង overlay networking សម្រាប់ Swarm cluster។

## ២. ព្រមានមុនចាប់ផ្តើម lab

ពាក្យបញ្ជា <code>docker swarm init</code> បើក Swarm mode លើ Docker host។ សាកល្បងតែលើម៉ាស៊ីន/VM ដែលអ្នកគ្រប់គ្រង និងមិនកំពុងបម្រើ production workload។ Cluster manager និង network ports ត្រូវការការរៀបចំ firewall/host ជាក់លាក់ មុនប្រើពិត។

## ៣. បង្កើត single-node lab

~~~bash
docker swarm init
docker service create --name web-lab --replicas 2 -p 8080:80 nginx:1.29-alpine
docker service ls
docker service ps web-lab
~~~

Service បញ្ជាក់ desired state គឺមាន replicas 2។ Scheduler ព្យាយាមរក្សាចំនួន replicas តាមដែលអាចធ្វើបាន។ នៅ single-node lab ទាំងពីរអាចស្ថិតលើ node តែមួយ។

## ៤. Scale និងពិនិត្យ

~~~bash
docker service scale web-lab=3
docker service ps web-lab
docker service logs web-lab
~~~

សាកបើក <code>http://localhost:8080</code> ហើយមើល service state។ Service ក្នុង Swarm មិនមែនជា container មួយដែលអ្នកបង្កើតដោយផ្ទាល់ទេ; Swarm អាចបង្កើត task/container ជំនួសនៅពេល state ប្រែប្រួល។

## ៥. សម្អាត lab

លុប service ដែលបង្កើត៖

~~~bash
docker service rm web-lab
docker swarm leave --force
~~~

ប្រើ <code>--force</code> តែលើ single-node lab នេះ ព្រោះវាធ្វើឱ្យ node ចាកចេញពី Swarm ដោយបង្ខំ។ កុំរត់លើ production manager។

## ៦. ជ្រើសរើសឧបករណ៍

Swarm ជួយរៀន desired state និង replicas។ សម្រាប់ការងារពិត សូមប្រៀបធៀប requirement ប្រតិបត្តិការ, networking, secrets, monitoring, backup, upgrade និងជំនាញក្រុម មុនសម្រេចប្រើ Swarm ឬ platform ផ្សេង។

## លំហាត់

ក្នុង local VM បង្កើត service Nginx មាន 2 replicas, scale ទៅ 3 ហើយកត់ត្រា node និង task state។ បន្ទាប់មកលុប service និងចាកចេញពី Swarm តាមជំហានសម្អាត។

## ឯកសារយោង

- [Docker Swarm services](https://docs.docker.com/engine/swarm/services/)
- [Docker Swarm mode](https://docs.docker.com/engine/swarm/)
