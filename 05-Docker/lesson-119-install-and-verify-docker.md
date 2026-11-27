# មេរៀនទី ១១៩៖ ដំឡើង Docker និងផ្ទៀងផ្ទាត់បរិស្ថាន

## គោលដៅ

- ជ្រើសរើស Docker Desktop ឬ Docker Engine តាមប្រព័ន្ធប្រតិបត្តិការ។
- ពិនិត្យ CLI និង daemon ដំណើរការ។
- រត់ image សាកល្បង និងស្គាល់កន្លែងរក error ដំបូង។

## ១. ជ្រើសវិធីដំឡើង

- Windows និង macOS ជាទូទៅប្រើ Docker Desktop; លើ Windows ពិនិត្យតម្រូវការ WSL 2 និង Linux containers តាមឯកសារ Docker Desktop។
- Linux server/workstation អាចដំឡើង Docker Engine តាមការណែនាំសម្រាប់ distribution ផ្ទាល់។
- កុំយក installation command របស់ Ubuntu ទៅដំណើរការលើ Fedora ឬ distribution ផ្សេង។

ប្រើតែឯកសារដំឡើងផ្លូវការរបស់ Docker។ កុំ copy shell command ពីប្រភពមិនស្គាល់ ឬ run script ដោយសិទ្ធិ admin ដោយមិនអានវា។

## ២. បើក Docker daemon

បើប្រើ Docker Desktop បើកកម្មវិធី ហើយរង់ចាំ engine status ជា running។ លើ Linux អាចពិនិត្យ service តាម systemd បើប្រព័ន្ធអ្នកប្រើ systemd៖

~~~bash
sudo systemctl status docker
~~~

ការប្រើ <code>sudo</code> សម្រាប់ Docker គឺអាស្រ័យលើការកំណត់ម៉ាស៊ីន។ កុំបន្ថែម user ទៅ group ដែលអាចគ្រប់គ្រង Docker ដោយមិនយល់ពីសិទ្ធិដែលវាផ្តល់។

## ៣. ពិនិត្យ CLI និង engine

~~~bash
docker --version
docker compose version
docker info
~~~

Version command ពិនិត្យ CLI/Compose plugin។ <code>docker info</code> ទាក់ទងទៅ server/daemon; បើវាបរាជ័យ ពិនិត្យថា Docker Desktop/Engine កំពុងដំណើរការ និង context ត្រឹមត្រូវ។

## ៤. រត់ test container

~~~bash
docker run --rm hello-world
~~~

Docker ទាញ image បើមិនមានក្នុង local cache, បង្កើត container, រត់ process ហើយ <code>--rm</code> លុប container ក្រោយ process បញ្ចប់។ Image អាចនៅសល់ក្នុង cache។

## ៥. បើមានកំហុស

- <code>Cannot connect to the Docker daemon</code>: បើក Docker Desktop ឬចាប់ផ្តើម Engine service។
- <code>docker is not recognized</code>: ពិនិត្យ Docker CLI ត្រូវបានដំឡើង និង PATH ត្រូវបានកំណត់។
- Permission denied លើ Linux: ពិនិត្យការកំណត់សិទ្ធិ និងរបៀបភ្ជាប់ទៅ Docker daemon; កុំដោះស្រាយដោយផ្តល់សិទ្ធិ root ទូលំទូលាយដោយស្វ័យប្រវត្តិ។
- Pull timeout: ពិនិត្យ network, proxy, DNS និង registry availability។

## លំហាត់

ដំឡើងតាមឯកសារផ្លូវការរបស់ OS របស់អ្នក។ រក្សាទុក output នៃ <code>docker --version</code>, <code>docker compose version</code> និងបញ្ជាក់ថា <code>hello-world</code> បញ្ចប់ដោយជោគជ័យ។

## ឯកសារយោង

[Get Docker](https://docs.docker.com/get-docker/) · [Docker Desktop](https://docs.docker.com/desktop/) · [Docker Engine installation](https://docs.docker.com/engine/install/)
