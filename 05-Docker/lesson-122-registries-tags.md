# មេរៀនទី ១២២៖ Registry, tag និងការចែករំលែក image

## គោលដៅ

- យល់ពី registry, repository និង image tag។
- Pull, inspect និង push image តាមជំហាន។
- ជ្រើស tag ដែលអាចធ្វើឱ្យការដាក់កម្មវិធីឡើងវិញមានភាពទុកចិត្តបាន។

## ១. រចនាសម្ព័ន្ធឈ្មោះ image

ឈ្មោះ image អាចមាន registry, namespace, repository និង tag។ ឧទាហរណ៍ <code>docker.io/library/php:8.4-cli</code> មាន registry Docker Hub, repository <code>php</code> និង tag <code>8.4-cli</code>។ បើមិនបញ្ជាក់ registry Docker ជាទូទៅស្វែងរកក្នុង Docker Hub; បើមិនបញ្ជាក់ tag វាប្រើ <code>latest</code> ដែលមិនធានាថាជា version ថ្មីបំផុតឬ version ដដែលនៅថ្ងៃក្រោយទេ។

Tag គឺជាឈ្មោះដែលអាចផ្លាស់ទីទៅ image ផ្សេងបាន។ សម្រាប់ release ដែលត្រូវធ្វើឡើងវិញដដែលៗ អាចកំណត់ version tag ជាក់លាក់ ហើយបរិស្ថានដែលត្រូវការភាពតឹងរឹងខ្ពស់អាច pin តាម digest។

## ២. Pull និងពិនិត្យ image

~~~bash
docker pull php:8.4-cli
docker image ls
docker image inspect php:8.4-cli
docker image history php:8.4-cli
~~~

<code>pull</code> ទាញ image ទៅម៉ាស៊ីន។ <code>inspect</code> បង្ហាញ metadata ដូចជា architecture, environment និង entrypoint។ <code>history</code> ជួយមើលស្រទាប់ build ប៉ុន្តែមិនមែនជារបាយការណ៍ security ពេញលេញទេ។

## ៣. ប្តូរឈ្មោះ/tag មុន push

សន្មតថាអ្នកមាន account ក្នុង registry និងសង់ image local មួយឈ្មោះ <code>php-task-app:dev</code>៖

~~~bash
docker login
docker tag php-task-app:dev YOUR_NAMESPACE/php-task-app:1.0.0
docker push YOUR_NAMESPACE/php-task-app:1.0.0
~~~

ជំនួស <code>YOUR_NAMESPACE</code> ដោយ namespace របស់អ្នក។ បន្ទាប់មកអាចសាក pull តាមឈ្មោះពេញពីម៉ាស៊ីនផ្សេង។ ប្រើ <code>docker logout</code> នៅម៉ាស៊ីនរួមប្រើក្រោយពេលបញ្ចប់។

## ៤. Credentials និង public/private image

កុំសរសេរ registry password ឬ access token ក្នុង Dockerfile, command ដែល commit ក្នុង script, ឬ repository។ ប្រើ credential helper ឬ secret store របស់ប្រព័ន្ធ។ កំណត់ repository ជា private ប្រសិនបើ image មាន source code ឬទិន្នន័យដែលមិនគួរផ្សព្វផ្សាយ។ ចែកតែ credential ដែលមានសិទ្ធិចាំបាច់។

## ៥. Tagging សម្រាប់ release

- Development: tag ដែលបញ្ជាក់ commit ឬ build number ឧ. <code>sha-a1b2c3d</code>។
- Release: version ច្បាស់ ឧ. <code>1.4.2</code>។
- កុំប្រើ <code>latest</code> ជា pin សម្រាប់ production ព្រោះវាអាចផ្លាស់ប្តូរ។
- រក្សាទុក image digest ក្នុង release record បើត្រូវការតាមដាន artifact ជាក់លាក់។

## ជំហានសាកល្បង

1. Pull <code>php:8.4-cli</code> ហើយពិនិត្យវាក្នុង <code>docker image ls</code>។
2. Inspect image ហើយស្វែងរក architecture និង entrypoint។
3. ប្រសិនបើមាន registry ផ្ទាល់ខ្លួន សង់ image សាកល្បងដោយគ្មាន secret រួច tag និង push។
4. សាក pull image ដោយប្រើឈ្មោះ release ពេញ។

## កំហុសទូទៅ

- <code>denied</code>: ពិនិត្យ namespace, login និង permission។
- <code>manifest unknown</code>: ពិនិត្យ repository និង tag។
- image មិនសមនឹងម៉ាស៊ីន: ពិនិត្យ platform/architecture។
- ច្រឡំ tag ជា immutable: tag អាចត្រូវបានដាក់ឡើងវិញ; digest ជាអត្តសញ្ញាណ content។

## លំហាត់

សរសេរផែនការដាក់ឈ្មោះ image សម្រាប់ development, test និង release។ បញ្ជាក់ថាតើក្រុមអ្នកនឹងរក្សា commit SHA ឬ digest នៅកន្លែងណា។

## ឯកសារយោង

- [Docker Hub](https://docs.docker.com/docker-hub/)
- [docker image tag](https://docs.docker.com/reference/cli/docker/image/tag/)
- [docker login](https://docs.docker.com/reference/cli/docker/login/)
