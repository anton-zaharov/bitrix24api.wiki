Добро пожаловать в bitrix24api wiki!

# Основные шаблоны применения пакета.

## Репликация таблиц из Битрикс24 в локальную базу данных.

Наиболее частой задачей, уже решенной в самой Битрикс224, но постоянно требующей улучшений и учета своих особенностей, является устранение дублей лидов, контактов, компаний.
Поскольку Битрикс24 API имеет довольно серьезные ограничения для уменьшения запросов в сторону API напрашивается  решение держать автообновляемую копию данных API в базе данных своего локального приложения.

На примере данных о контактах создадим такую реплику.

1. Создание миграции - файла с описанием полей таблицы.

Выполняем с консоли artisan комманду
`php artisan bitrix:migrate crm.contact`

Результатом станет файл /database/migrations/<метка_времени>_create_crm_contact.php, документация - [здесь](https://laravel.com/docs/8.x/migrations).

Файл можно отредактировать, убрав поля, которые не нужны для решения поставленной задачи.

2. Создание сидера.

Помимо миграции нужен seeder - код, заполняющий локальную таблицу данными из CRM. В соответствии с правилами Lumen\Laravel создадим файл TableContacts.php в нужном месте:
```
mkdir database/seeders/TableContacts.php
```
и заполним его следующим кодом
```
<?php
namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Schema;
use App\Models\CrmContact;
use DB;
use Bitrix24api\CRest;

class TableContacts extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {   
        DB::table('crm_contacts')->truncate();
        $start = 1;
        while ($start) {
            $data = CRest::call('crm.contact.list', ['start' => $start, 
                'select'=>['*', 'UF_*', 'PHONE']]);
            $start = $data['next'] ?? null;
            //dd($data);
            foreach ($data['result'] as $item) {
                CrmContact::create(
                            array_filter(
                                $item,
                                fn($key) => Schema::hasColumn('crm_contacts', $key),
                                ARRAY_FILTER_USE_KEY
                                )
                        );
                
            }
            sleep(1);
        }
    }
}

```
продолжение следует...