# មេរៀនទី ១១៨៖ Docker និង Container ជាអ្វី?

## គោលដៅ

- យល់ពី Docker, image និង container។
- បែងចែក container ពី virtual machine។
- ស្គាល់ថា Docker សមស្របនៅដំណាក់កាលណានៃការអភិវឌ្ឍ PHP។

## ១. បញ្ហាដែល Docker ជួយដោះស្រាយ

PHP app អាចពឹង PHP version, extensions, web server និង database version ជាក់លាក់។ បរិស្ថានអ្នកអភិវឌ្ឍ និង server អាចខុសគ្នា ហើយបង្កើតបញ្ហា “ដំណើរការលើម៉ាស៊ីនខ្ញុំ តែមិនដំណើរការលើម៉ាស៊ីនផ្សេង”។ Docker អនុញ្ញាតអោយកំណត់ runtime និង dependencies ជា image ដែលអាច build និង run ដដែលនៅបរិស្ថានច្រើន។

## ២. Image និង container

- **Image** ជា template read-only មាន filesystem និង default metadata សម្រាប់ app។
- **Container** ជា process ដំណើរការពី image ដោយមាន filesystem layer បន្ថែមសម្រាប់ការសរសេរបណ្តោះអាសន្ន។
- **Registry** ជាកន្លែងរក្សាទុក និងចែករំលែក images។
- **Volume** រក្សាទិន្នន័យក្រៅ lifecycle របស់ container។
- **Network** អនុញ្ញាតអោយ containers ទាក់ទងគ្នា។

Image មួយអាចបង្កើត containers ច្រើន។ Container មិនមែនជា VM ទេ៖ វាចែករំលែក kernel របស់ host តាម runtime isolation ហើយជាទូទៅស្រាលជាង VM។

## ៣. Docker មាន client និង daemon

Command <code>docker</code> ជា CLI client។ វាផ្ញើសំណើទៅ Docker daemon/engine ដើម្បី pull image, build, create និង run container។ លើ Docker Desktop daemon ដំណើរការក្នុងបរិស្ថានដែល Desktop គ្រប់គ្រង; លើ Linux ជាធម្មតា Engine ដំណើរការជា service។

## ៤. តើអ្វីនៅក្នុង image?

Image មាន base filesystem និង layers ដែលបង្កើតតាម build instructions។ វាមាន command default, working directory និង metadata ផ្សេងៗ។ Source code, PHP runtime និង extension ដែលត្រូវការ អាចត្រូវបានដាក់ក្នុង image តាម Dockerfile។

## ៥. ដំណើរការ flow មួយ

1. អ្នកអាន <code>Dockerfile</code> ដែលពិពណ៌នារបៀបសង់ image។
2. <code>docker build</code> បង្កើត image ពី Dockerfile និង build context។
3. <code>docker run</code> បង្កើត container ពី image។
4. CLI/Compose កំណត់ ports, environment, volumes និង networks។
5. ពេលកូដផ្លាស់ប្តូរ អ្នក rebuild image ឬប្រើ bind mount សម្រាប់ development។

## កំហុសគំនិតដែលជួបញឹកញាប់

- គិតថា container ជា VM ពេញលេញ និងអាចមាន kernel ផ្សេងពី host។
- រក្សាទិន្នន័យសំខាន់តែក្នុង writable layer របស់ container។
- គិតថា image និង container ជារឿងដូចគ្នា។
- ប្រើ Docker ដោយមិនយល់ថា volume អាចសរសេរទៅ filesystem របស់ host បាន។

## លំហាត់

គូរផែនទីតូចមួយសម្រាប់ PHP app របស់អ្នក៖ បញ្ជាក់ image សម្រាប់ PHP, service database, volume ដែលរក្សាទិន្នន័យ និង port ដែល browser នឹងចូល។ មិនទាន់ចាំបាច់សរសេរ Dockerfile ទេ។

## ឯកសារយោង

[Docker Learn: Get started with containers](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)
