# មេរៀនទី ១៣៤៖ Production image និង non-root user

## គោលដៅ

- បង្កើត image ដែលមានតែ artifact ចាំបាច់សម្រាប់ runtime។
- ដំណើរការ process ដោយ user មិនមែន root តាមដែល architecture អនុញ្ញាត។
- កំណត់ filesystem និង resource access ឱ្យតិចបំផុត។

## ១. Production image ខុសពី development

Development អាចប្រើ bind mount ដើម្បីឃើញ source change ភ្លាម។ Production គួរប្រើ image ដែលបានសង់ពី commit ជាក់លាក់, មាន dependency lock, មិនចាំបាច់ bind-mount project source និងអាចធ្វើ rollback ទៅ image release មុនបាន។

## ២. ឧទាហរណ៍ PHP worker ដែលមិនមែន root

សម្រាប់ worker ដែលគ្រាន់តែអាន code និងដំណើរការការងារ៖

~~~dockerfile
FROM php:8.4-cli
WORKDIR /app
COPY --chown=10001:10001 worker.php /app/worker.php
USER 10001:10001
CMD ["php", "/app/worker.php"]
~~~

<code>USER</code> កំណត់ user សម្រាប់ process ចុងក្រោយ។ បើកម្មវិធីត្រូវសរសេរ file សូមបង្កើតតែ directory ដែលត្រូវការ ហើយផ្តល់ ownership ទៅ UID/GID ដែលត្រឹមត្រូវ។ កុំផ្តល់សិទ្ធិសរសេរទៅ source tree ទាំងមូល។

## ៣. ហេតុអ្វីត្រូវប្រយ័ត្នជាមួយ web images

PHP Apache image អាចចាប់ផ្តើមជាមួយ root master ដើម្បី bind low port រួចបន្ថយសិទ្ធិ worker។ PHP-FPM ក៏អាចប្រើ root master ដើម្បីគ្រប់គ្រង worker user។ កំណត់ <code>USER www-data</code> ដោយមិនពិនិត្យ entrypoint, PID/socket និង port អាចធ្វើឱ្យ service ចាប់ផ្តើមមិនបាន។ ពិនិត្យ image documentation និងសាក config របស់អ្នក មុនកែ process model។

## ៤. បន្ថែមការកំណត់ runtime

Compose អាចប្រើជម្រើសសុវត្ថិភាពសម្រាប់ worker ឬ service ដែលបានផ្ទៀងផ្ទាត់ថាដំណើរការបានជាមួយវា៖

~~~yaml
services:
  worker:
    image: php-worker:1.0
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
~~~

<code>read_only</code> រារាំងការសរសេរទៅ root filesystem ប៉ុន្តែ app ត្រូវមាន writable mount/tmpfs សម្រាប់ cache, upload ឬ temporary files ដែលត្រូវការ។ <code>cap_drop</code> អាចបំបែកកម្មវិធីដែលត្រូវការសិទ្ធិ kernel ជាក់លាក់ ដូច្នេះសាកល្បងនៅ lab ហើយបន្ថែមសិទ្ធិតែចាំបាច់។

## ៥. Production checklist

- កំណត់ base image version និងធ្វើ update ជាប្រចាំ។
- ប្រើ multi-stage build និង <code>.dockerignore</code>។
- កុំបញ្ចូល secret, test data, Git history និង local cache។
- ប្រើ non-root process និង writable path តិចបំផុត។
- បិទ port ដែលមិនត្រូវការ និងដាក់ healthcheck/limits។
- រក្សា logs ទៅ stdout/stderr និងកំណត់ retention។
- បង្កើត backup/restore និង rollback plan សម្រាប់ទិន្នន័យ/ការចេញផ្សាយ។

## លំហាត់

ពិនិត្យ PHP service មួយ ហើយរាយបញ្ជី path ដែលត្រូវ writable, ports ដែលត្រូវបើក និង user ដែលដំណើរការ។ កែ image ដើម្បីកាត់បន្ថយសិទ្ធិដោយមិនបំបែក app។

## ឯកសារយោង

- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Docker rootless mode](https://docs.docker.com/engine/security/rootless/)
