# មេរៀនទី ១២០៖ Image និង Container lifecycle

## គោលដៅ

- ទាញ និងរាយ images។
- បង្កើត, មើល, បញ្ឈប់ និងលុប container។
- បែងចែក image, container និង logs។

## ១. ទាញ និងរាយ image

~~~bash
docker pull nginx:1.27-alpine
docker image ls
docker image inspect nginx:1.27-alpine
~~~

Image name មាន repository និង tag។ Tag ប្រាប់ variant/version ដែលជ្រើស; <code>alpine</code> ជា base តូចមួយ ប៉ុន្តែ package/tooling និង compatibility អាចខុសពី Debian-based image។ សូមជ្រើស image ផ្លូវការឬអ្នកថែទាំដែលទុកចិត្ត។

## ២. បង្កើត container

~~~bash
docker create --name web-demo nginx:1.27-alpine
docker start web-demo
docker ps
docker ps -a
~~~

<code>create</code> បង្កើត container ដោយមិនចាប់ផ្តើម; <code>start</code> ចាប់ផ្តើមវា។ <code>docker ps</code> បង្ហាញតែ running containers ខណៈ <code>-a</code> រួម stopped containers។

## ៣. Logs និង inspect

~~~bash
docker logs web-demo
docker inspect web-demo
~~~

Logs ជួយមើល stdout/stderr របស់ process។ Inspect បង្ហាញ config, state, mount និង network details; កុំចែករំលែក output ដោយមិនពិនិត្យថាមាន secret ឬ path ឯកជនឬទេ។

## ៤. បញ្ឈប់ និងលុប

~~~bash
docker stop web-demo
docker rm web-demo
docker image rm nginx:1.27-alpine
~~~

Container ដែលនៅ stopped ត្រូវលុបមុន <code>docker rm</code>។ ការលុប container មិនលុប named volume ដែលភ្ជាប់ដោយឡែកទេ។ ការលុប image អាចបរាជ័យបើ container នៅប្រើវា។

## ៥. Container ជា process

Container ស្ថិតស្ថេរតែពេល main process នៅដំណើរការ។ បើ process ចប់ container នឹងឈប់។ <code>docker stop</code> ផ្ញើ signal បញ្ឈប់ទៅ process ហើយរង់ចាំតាម grace period មុនបង្ខំ kill។

## លំហាត់

ទាញ Nginx image, បង្កើតឈ្មោះ <code>web-demo</code>, មើល status/logs, បញ្ឈប់ និងលុប container។ សរសេរខុសគ្នារវាង <code>docker ps</code> និង <code>docker ps -a</code>។

## ឯកសារយោង

[Docker container learning path](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)
