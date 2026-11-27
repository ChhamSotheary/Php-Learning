# វគ្គ Docker សម្រាប់ PHP Developers

វគ្គនេះបង្រៀន Docker ជាភាសាខ្មែរ ពីការរត់ container ដំបូង រហូតដល់ការបង្កើត image សម្រាប់ production និងការដាក់ PHP application ឱ្យដំណើរការ។ មេរៀននីមួយៗមានគោលដៅ, ពន្យល់គំនិត, ជំហានសាកល្បង, code/commands, កំហុសទូទៅ និងលំហាត់។

## មុនចាប់ផ្តើម

- ស្គាល់ terminal/PowerShell និង command line មូលដ្ឋាន។
- មាន project PHP មួយ ឬប្រើ code សាកល្បងក្នុងមេរៀន។
- ដំឡើង Docker Desktop លើ Windows/macOS ឬ Docker Engine លើ Linux តាមការណែនាំផ្លូវការសម្រាប់ OS របស់អ្នក។
- បើប្រើ Windows សូមពិនិត្យតម្រូវការ WSL 2 និង Linux containers ក្នុង Docker Desktop docs។
- Commands ភាគច្រើនជាទម្រង់ Bash ដែលអាចរត់ក្នុង WSL/Git Bash; បើប្រើ PowerShell សូមវាយ command មួយៗ និងប្តូរ line continuation/path តាម shell។
- ប្រើ tag image ជាក់លាក់សម្រាប់ project; កុំសន្មតថា tag <code>latest</code> តំណាង version ដដែលជានិច្ច។

## ផែនទីសិក្សា

### ផ្នែកទី ១៖ មូលដ្ឋាន Docker

118. [Docker និង Container ជាអ្វី?](lesson-118-docker-introduction-containers.md)
119. [ដំឡើង Docker និងផ្ទៀងផ្ទាត់បរិស្ថាន](lesson-119-install-and-verify-docker.md)
120. [Image និង Container lifecycle](lesson-120-images-containers-lifecycle.md)
121. [គ្រប់គ្រង Container ដោយ docker run](lesson-121-docker-run-options-ports.md)
122. [Registry, tag និងការចែករំលែក image](lesson-122-registries-tags.md)

### ផ្នែកទី ២៖ សរសេរ និង Build image

123. [សរសេរ Dockerfile ដំបូងសម្រាប់ PHP](lesson-123-first-php-dockerfile.md)
124. [Build context, .dockerignore និង build cache](lesson-124-build-context-ignore-cache.md)
125. [Volumes និងការរក្សាទុកទិន្នន័យ](lesson-125-volumes-persistence.md)
126. [Docker networking និង DNS](lesson-126-networking-dns.md)

### ផ្នែកទី ៣៖ Multi-container PHP app

127. [Docker Compose មូលដ្ឋាន](lesson-127-compose-fundamentals.md)
128. [ដំណើរការ PHP និង MySQL ជាមួយ Compose](lesson-128-php-mysql-compose.md)
129. [PHP-FPM និង Nginx ជា services ដាច់ដោយឡែក](lesson-129-php-fpm-nginx.md)
130. [Composer និង Multi-stage build](lesson-130-composer-multistage-build.md)
131. [Environment variables និង Secrets](lesson-131-environment-secrets.md)

### ផ្នែកទី ៤៖ ប្រតិបត្តិការ និង production

132. [Health checks, logs និង resource limits](lesson-132-health-logs-resources.md)
133. [Debugging container និង Compose](lesson-133-debugging-containers.md)
134. [Production image និង non-root user](lesson-134-production-images-nonroot.md)
135. [Docker security និង supply chain](lesson-135-security-supply-chain.md)
136. [CI/CD សម្រាប់ Docker image](lesson-136-docker-ci-cd.md)
137. [Deploy Compose app ទៅ server](lesson-137-deploy-compose.md)

### ផ្នែកទី ៥៖ Advanced

138. [Docker Swarm និង orchestration](lesson-138-swarm-orchestration.md)
139. [Buildx និង multi-platform images](lesson-139-buildx-multiplatform.md)
140. [Capstone — PHP Task Manager ជាមួយ Docker](lesson-140-docker-capstone.md)

## គម្រោង Compose ដែលមានស្រាប់

Repository មាន [មេរៀនទី ៥០៖ Docker Compose សម្រាប់ PHP និង MySQL](../01-Beginner/lesson-50-docker-compose-php-mysql.md) រួចហើយ។ វគ្គនេះពន្យល់ Docker ពីគ្រឹះ ហើយបំបែកប្រធានបទឱ្យរៀនតាមជំហាន មុនធ្វើគម្រោង Compose ធំ។

## ឯកសារយោងផ្លូវការ

- [Docker: Get started](https://docs.docker.com/get-started/)
- [Docker Learn: Get started with containers](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)
- [Install Docker](https://docs.docker.com/get-docker/)
- [Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker Compose Quickstart](https://docs.docker.com/compose/gettingstarted/)
- [Compose in production](https://docs.docker.com/compose/how-tos/production/)
- [Docker Engine security](https://docs.docker.com/engine/security/)
- [Docker Build GitHub Actions](https://docs.docker.com/build/ci/github-actions/)
- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)

## របៀបរៀន

1. ធ្វើមេរៀនតាមលំដាប់ និងពិនិត្យ output របស់ command មុនបន្ត។
2. បង្កើត project សាកល្បងក្នុង folder ដាច់ដោយឡែក; កុំភ្ជាប់ volume ទៅ folder សំខាន់របស់ម៉ាស៊ីន។
3. មុនប្រើ <code>down -v</code>, <code>volume rm</code>, <code>system prune</code> ឬ command លុបទិន្នន័យ សូមពិនិត្យថាវានឹងលុបអ្វី។
4. កុំ commit <code>.env</code>, registry token, database password ឬ production secret។
5. ពេលដល់ production សូមរត់ image ដែលអ្នកបាន build/test និងមានផែនការ backup, update និង rollback។
