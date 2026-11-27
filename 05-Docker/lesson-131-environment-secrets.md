# មេរៀនទី ១៣១៖ Environment variables និង Secrets

## គោលដៅ

- បែងចែក configuration ធម្មតាពី password/token។
- ប្រើ Compose secrets ដោយមិន hard-code secret ក្នុង image។
- អាន secret file ពី PHP និង MySQL image។

## ១. Environment variables

Environment variables ងាយស្រួលសម្រាប់ port, feature flag និង database hostname។ តម្លៃទាំងនេះអាចបង្ហាញតាម <code>docker inspect</code>, log ឬ process diagnostics ដូច្នេះមិនគួរចាត់ទុក environment variable ជា secret vault ទេ។

## ២. រៀបចំ local secret files

បង្កើត <code>secrets/db_password.txt</code> និង <code>secrets/db_root_password.txt</code> ដោយដាក់ password សាកល្បង។ បន្ថែមទៅ <code>.gitignore</code>៖

~~~text
.env
secrets/*.txt
~~~

កុំបញ្ចូល password ពិតក្នុងឯកសារឧទាហរណ៍ ឬ commit។ កំណត់សិទ្ធិ file តាមប្រព័ន្ធប្រតិបត្តិការ និងប្រើ secret manager នៅ production។

## ៣. Compose secrets

~~~yaml
services:
  app:
    build: .
    environment:
      DB_HOST: db
      DB_NAME: learning
      DB_USER: app
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: learning
      MYSQL_USER: app
      MYSQL_PASSWORD_FILE: /run/secrets/db_password
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
    secrets:
      - db_password
      - db_root_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
  db_root_password:
    file: ./secrets/db_root_password.txt
~~~

Compose secrets ត្រូវបាន mount ជា file នៅ <code>/run/secrets/</code> ទៅ services ដែលបានអនុញ្ញាត។ MySQL Official Image គាំទ្រប្រភេទ environment variables ដែលបញ្ចប់ដោយ <code>_FILE</code> សម្រាប់ password files; ពិនិត្យឯកសាររូបភាពជាក់លាក់មុនប្រើ។

## ៤. PHP អាន secret file

កែ code ឱ្យអាន password ពី file៖

~~~php
<?php
$passwordFile = getenv('DB_PASSWORD_FILE') ?: '/run/secrets/db_password';
$password = is_readable($passwordFile)
    ? trim((string) file_get_contents($passwordFile))
    : '';
~~~

Production code គួរបរាជ័យដោយច្បាស់ ប្រសិនបើ secret មិនមាន; កុំស្ងាត់ស្ងៀមបន្តជាមួយ password ទទេ។ កុំបោះពុម្ព password ឬ secret file content ក្នុង log។

## ៥. ដែនកំណត់ និងប្រតិបត្តិការ

Compose secrets file ប្រភេទ local គឺមានប្រយោជន៍សម្រាប់ lab និង deployment ដែលមានការគ្រប់គ្រង host សមស្រប។ វាមិនផ្តល់ encryption/rotation/central access control ដូច secret manager ពេញលេញដោយស្វ័យប្រវត្តិទេ។ សម្រាប់ production ប្រើ platform secret store ហើយកំណត់អ្នកអាចអានបានតិចបំផុត។

## កំហុសទូទៅ

- Build argument ឬ Dockerfile <code>ENV</code> មាន password: secret អាចនៅក្នុង image metadata/history។
- Commit <code>.env</code> ឬ <code>secrets/</code>: ប្តូរ/rotate secret ដែលបានបង្ហាញ។
- អោយ app container ទទួល root password ទាំងមូល: ផ្តល់តែ credential ដែលវាត្រូវប្រើ។
- ប្តូរ secret ប៉ុន្តែ MySQL data volume ចាស់: initial environment variables ជាទូទៅមិនប្តូរគណនីដែលបាន initialize រួចដោយស្វ័យប្រវត្តិទេ។

## លំហាត់

កែ PHP service ដើម្បីអាន <code>DB_PASSWORD_FILE</code>, បញ្ឈប់ការបញ្ជូន password តាម environment ហើយផ្ទៀងផ្ទាត់ថា log មិនបង្ហាញ secret។

## ឯកសារយោង

- [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)
- [MySQL Official Image](https://hub.docker.com/_/mysql)
