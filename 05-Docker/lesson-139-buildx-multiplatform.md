# មេរៀនទី ១៣៩៖ Buildx និង multi-platform images

## គោលដៅ

- យល់ពី BuildKit/Buildx និង platform architecture។
- បង្កើត image សម្រាប់ <code>linux/amd64</code> និង <code>linux/arm64</code>។
- ស្គាល់ពេលណា emulation យឺត និងពេលណាត្រូវប្រើ native builder។

## ១. Platform ជាអ្វី?

Image binary ត្រូវនឹង CPU architecture និង OS របស់ម៉ាស៊ីន។ Server x86-64 ជាទូទៅប្រើ <code>linux/amd64</code>; ARM server និង Apple Silicon ជាទូទៅប្រើ <code>linux/arm64</code>។ Multi-platform image មាន manifest ដែលភ្ជាប់ platform ទៅ image variant ត្រឹមត្រូវ។

## ២. ពិនិត្យ builder

~~~bash
docker buildx version
docker buildx ls
docker buildx create --name php-builder --use
docker buildx inspect --bootstrap
~~~

Docker Desktop ជាទូទៅផ្តល់ Buildx រួច។ កុំបង្កើត builder ថ្មី ប្រសិនបើ builder ដែលមានស្រាប់សមនឹងការងារ។

## ៣. Build និង push ពីរ architectures

~~~bash
docker login
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t YOUR_NAMESPACE/php-app:1.0.0 \
  --push .
~~~

ជំនួស <code>YOUR_NAMESPACE</code> ដោយ registry namespace របស់អ្នក។ Multi-platform build ជាញឹកញាប់ត្រូវ push ទៅ registry ដើម្បីរក្សា manifest list; ការផ្ទុក local image store មួយចំនួនមិនអាចរក្សា multi-platform manifest បានដោយផ្ទាល់។

ក្នុង PowerShell អាចវាយជាបន្ទាត់តែមួយ ដោយប្រើសញ្ញាដកឃ្លាជំនួស Bash line continuation៖

~~~powershell
docker buildx build --platform linux/amd64,linux/arm64 -t YOUR_NAMESPACE/php-app:1.0.0 --push .
~~~

## ៤. Build performance

QEMU emulation អាចងាយស្រួលសម្រាប់ build architecture មួយផ្សេង ប៉ុន្តែអាចយឺត ជាពិសេសពេល compile។ សម្រាប់ build ធ្ងន់ អាចប្រើ native builder សម្រាប់ architecture នីមួយៗ ឬ cross-compilation តាមការគាំទ្ររបស់ base image/project។

PHP extension ដែល compile native ត្រូវបាន build សម្រាប់ target platform ត្រឹមត្រូវ។ កុំចម្លង binary ពី builder architecture ខុសទៅ runtime image។

## ៥. ផ្ទៀងផ្ទាត់ image

~~~bash
docker buildx imagetools inspect YOUR_NAMESPACE/php-app:1.0.0
~~~

ពិនិត្យថា manifest មាន platform ដែលអ្នកចង់គាំទ្រ។ សាក pull/run លើម៉ាស៊ីន ឬ runner ដែលមាន architecture នីមួយៗ មុន release។

## លំហាត់

Build PHP image សម្រាប់ <code>linux/amd64</code> និង <code>linux/arm64</code>, ពិនិត្យ manifest ហើយសរសេរថាតើ extension ឬ package ណាដែលអាចបង្កបញ្ហា architecture។

## ឯកសារយោង

- [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
- [Docker Buildx](https://docs.docker.com/build/buildx/)
