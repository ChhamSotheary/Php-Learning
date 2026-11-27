# មេរៀនទី ១២៥៖ Volumes និងការរក្សាទុកទិន្នន័យ

## គោលដៅ

- បែងចែក writable layer, named volume និង bind mount។
- រក្សាទិន្នន័យ database ទោះ container ត្រូវបានបង្កើតឡើងវិញ។
- ស្គាល់ command ដែលអាចលុបទិន្នន័យ។

## ១. តើទិន្នន័យនៅទីណា?

Container មាន writable layer ផ្ទាល់ខ្លួន។ បើលុប container ទិន្នន័យដែលសរសេរតែក្នុង layer នោះក៏បាត់។ Database និង upload ដែលត្រូវរក្សាទុកគួរភ្ជាប់ volume ឬ storage ផ្សេងដែលមាន backup។

| ប្រភេទ | អ្នកគ្រប់គ្រងទីតាំង | ប្រើពេលណា |
| --- | --- | --- |
| Writable layer | Docker | ឯកសារបណ្តោះអាសន្នក្នុង container |
| Named volume | Docker | Database និងទិន្នន័យ persistent |
| Bind mount | អ្នកអភិវឌ្ឍ/host | Source code សម្រាប់ development ឬឯកសារដែលចង់ចែកពី host |

## ២. សាកល្បង named volume

~~~bash
docker volume create php-demo-data
docker run -d --name volume-demo -v php-demo-data:/data alpine:3.20 sleep 1d
docker exec volume-demo sh -c "echo kept > /data/note.txt"
docker rm -f volume-demo
docker run --rm -v php-demo-data:/data alpine:3.20 cat /data/note.txt
~~~

ទិន្នន័យនៅតែមានព្រោះវាស្ថិតក្នុង named volume មិនមែន container ដើម។ ពិនិត្យ volume ដោយ <code>docker volume inspect php-demo-data</code>។

## ៣. Bind mount សម្រាប់ការអភិវឌ្ឍ

ក្នុង folder ដែលមាន <code>index.php</code> អាចភ្ជាប់ source ដូចនេះ៖

~~~bash
docker run --rm -p 127.0.0.1:8000:8000 -v "$PWD:/app" -w /app php:8.4-cli php -S 0.0.0.0:8000 -t /app
~~~

<code>$PWD</code> ជា path folder បច្ចុប្បន្ននៅក្នុង shell Bash។ លើ PowerShell អាចប្រើ Compose file ឬបញ្ជាក់ path absolute ដែលបាន quote ត្រឹមត្រូវ។ Bind mount ជាទូទៅមានសិទ្ធិអាន/សរសេរ។ កំណត់ read-only ដោយបន្ថែម <code>:ro</code> នៅពេល app ត្រូវការតែអាន។

## ៤. ការប្រុងប្រយ័ត្នពេលលុប

- <code>docker rm</code> លុប container ប៉ុន្តែ named volume ជាទូទៅនៅសល់។
- <code>docker volume rm NAME</code> លុប volume និងទិន្នន័យក្នុងវា។
- <code>docker compose down -v</code> លុប volumes ដែល Compose គ្រប់គ្រងផងដែរ។

មុន command លុប សូមពិនិត្យឈ្មោះ volume និងថាតើមាន backup អាចស្ដារបានឬទេ។ កុំសាកល្បងលើ database ពិត។

## ៥. Permission និង backup

Container process ត្រូវមានសិទ្ធិសរសេរទៅ volume ដែលត្រូវការ។ កុំដោះស្រាយ permission error ដោយបើកសិទ្ធិគ្រប់គ្នាជានិច្ច; ពិនិត្យ UID/GID និង owner តាម image របស់អ្នក។ Volume មិនមែនជា backup ទេ៖ backup ត្រូវចម្លងចេញទៅទីតាំងផ្សេង និងសាកល្បង restore។

## លំហាត់

ធ្វើឱ្យឯកសារក្នុង <code>/data</code> នៅសល់ក្រោយលុប container និងបង្កើត container ថ្មី។ សរសេរជំហាន backup/restore ជាភាសារបស់អ្នក ដោយមិនប្រើទិន្នន័យសំខាន់។

## ឯកសារយោង

- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
