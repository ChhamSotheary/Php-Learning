# មេរៀនទី ១៣៥៖ Docker security និង software supply chain

## គោលដៅ

- កាត់បន្ថយសិទ្ធិ និងផ្ទៃវាយប្រហាររបស់ container។
- ស្វែងយល់ពី base image, dependency, scan និង artifact provenance។
- កុំចែក Docker socket ឬ secret ដោយមិនចាំបាច់។

## ១. គិតពីស្រទាប់សុវត្ថិភាព

Container ជួយ isolate process ប៉ុន្តែមិនមែនជាព្រំដែនសុវត្ថិភាពពេញលេញទេ។ សុវត្ថិភាពអាស្រ័យលើ host kernel, Docker daemon, image, app និង configuration។ ចាប់ផ្តើមដោយបន្ថយការប៉ះពាល់ និងអនុញ្ញាតតែអ្វីដែល app ត្រូវការ។

## ២. ការកំណត់សំខាន់ៗ

- ប្រើ image ផ្លូវការឬប្រភពដែលអ្នកទុកចិត្ត និង update ជាប្រចាំ។
- កំណត់ image tag ច្បាស់; សម្រាប់ release តឹងរឹង pin digest និងកត់ត្រា provenance។
- ដំណើរការ non-root តាមសមត្ថភាព app និងដាក់ read-only filesystem ប្រសិនបើអាច។
- កុំប្រើ <code>--privileged</code> ឬ host network ដោយគ្មានតម្រូវការពិត។
- Publish តែ port ដែលត្រូវការ និងកំណត់ host binding ឱ្យត្រឹមត្រូវ។
- កុំដាក់ secret ក្នុង Dockerfile, build args, labels ឬ image layer។
- កំណត់ CPU/memory និង log retention ដើម្បីកុំឱ្យ workload មួយប៉ះពាល់ host លើស។

## ៣. Docker socket គឺសិទ្ធិខ្ពស់

ការភ្ជាប់ <code>/var/run/docker.sock</code> ទៅ container ជាទូទៅអាចអនុញ្ញាតឱ្យ container បញ្ជា Docker daemon និងបង្កើត workload ដែលចូលដល់ host។ កុំ mount socket ទៅ app container ឬ third-party action ដោយមិនយល់ពីសិទ្ធិ និង trust level។

Docker daemon rootful មានសិទ្ធិខ្ពស់លើ host។ Rootless mode អាចកាត់បន្ថយហានិភ័យមួយចំនួនដោយដំណើរការ daemon ក្នុង user namespace មិនមែន root; វាមានដែនកំណត់ និងតម្រូវការផ្ទាល់ខ្លួន។

## ៤. ពិនិត្យ image និង dependency

ក្នុង build/release pipeline:

1. កំណត់ base image និង dependency version។
2. រត់ vulnerability scanner ដែលក្រុមជឿទុកចិត្ត ហើយពិនិត្យ findings មុន release។
3. បង្កើត SBOM ឬ provenance ប្រសិនបើ platform របស់អ្នកគាំទ្រ។
4. រក្សា image digest ដែលបាន deploy និង commit ដែលបានប្រើ។
5. មានដំណើរការ rebuild/release ពេល base image ឬ package មាន security fix។

លទ្ធផល scanner មិនអាចធានាថា image មានសុវត្ថិភាពទេ។ ពិនិត្យភាពពាក់ព័ន្ធ និងដំណើរការកែសម្រួល finding។

## ៥. ទទួល image ពី registry

មុន deploy, ផ្ទៀងផ្ទាត់ថា image មកពី workflow និង repository ដែលត្រឹមត្រូវ។ ប្រើ registry permission តិចបំផុត និង token មានអាយុខ្លីតាមដែលអាច។ បើ image ត្រូវបានចុះហត្ថលេខា ប្រើ policy សម្រាប់ verify signature មុនទទួលយក។

## លំហាត់

ពិនិត្យ Compose file មួយ ហើយរក <code>privileged</code>, socket mounts, published ports, root user និង secret នៅក្នុង environment។ ចាត់ថ្នាក់អ្វីដែលចាំបាច់ និងអ្វីអាចកាត់ចេញ។

## ឯកសារយោង

- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Docker Scout](https://docs.docker.com/scout/)
