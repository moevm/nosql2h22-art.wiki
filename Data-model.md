# Схема данных и список сущностей модели.

В программе "Каталог произведений исскуства" используется единственная сущность, Произведение исскуства. Данная сущность описывается следующими свойствами:

| Описание               | Название свойства | Данные         |
|:---------------------- |:----------------- |:-------------- |
| ID произведения        | artworkId         | PK             |
| Название               | name_             | VARCHAR(200)   |
| Автор                  | author_           | VARCHAR(200)   |
| Описание               | description       | VARCHAR(10000) |
| Год начала создания    | start_year        | DATE           |
| Год окончания создания | end_year          | DATE           |
| Материалы              | materials         | VARCHAR(200)   |
| Тип                    | type_name         | VARCHAR(100)   |
| Название музея         | museum_name       | VARCHAR(200)   |
| Расположение музея     | museum_address    | VARCHAR(200)   |
| Жанр                   | genre_name        | VARCHAR(100)   |
| Изображение            | URL               | VARCHAR(10000) |

# Нереляционная модель данных

В качестве нереляционной БД в приложении используется Memcached. Memcached позволяет хранить отображения вида строка-строка.

## Графическое представление

![NoSQL_DB drawio](https://user-images.githubusercontent.com/48078801/197869440-eabcbf1d-b73c-46af-bbd6-39274136fb27.png)

*Структура нереляционной модели данных*

## Описание назначений коллекций, типов данных и сущностей

Будем хранить 2 типа отображений: 

1. `all_arts`

2. `{art_name}.{characteristic_name}`

Первое отображение специальное, имеет зарезервированный ключ и позволяет получить строку со списком всех названий произведений.

Отображения вида `{art_name}.{characteristic_name}` позволяют хранить его поля. Например, `Mona_Lisa.museum` содержит **Louvre**.

## Оценка удельного объема информации

Пусть **N** - количество произведений искусства в базе.

Для каждого поля создаётся свой ключ с помощью уникального **id** и названия поля.

Таким образом верхняяя оценка объёма: 

$$N\*Artwork\\_Size\+Num\\_key\*N\*Key\\_len$$

$Num\\_key=11$ - число ключей

$Key\\_len$ - длина ключа

Наша верхняя оценка для длины ключа составляет **21** (15 - самый длинный ключ, 7 - порядок уникального id, ~10млн. сущностей).

## Избыточность модели

Чистый объём модели составляет: 

$$N\*Artwork\\_Size$$, где $Artwork\\_Size = 21219\\ bytes$

Фактический объём модели: 

$$21219\*N \+ 11\*21\*N = 21450\*N\\ bytes$$

Избыточность модели составляет приблизительно:

$$\frac{21450\*N\\ bytes}{21219\*N\\ bytes} \approx 1,011$$

## Направление роста модели

Объем данных растет линейно относительно количества записей.

## Запросы к модели

Все запросы к к Memcached имеют вид:

`get`/`add`/`replace`/`set`/`delete` key.

- Создание новой картины:
  
  ![](https://lh6.googleusercontent.com/K3acTIZwjttW5Ngbs8HV4elvek55S3lnuXCmMzZQwpmnQEbga2WuVQAMa0-YKeEgQW8I9dsVQe-L6100oLKEEPks2Sz8NOTVXUMEYQ0MLCSPQxylm6FYvdnzW3Ryf_VO53iRUPUQI0NyP8L09p8OBRBvHCa2WZs599s-u6m9rrHIhOBKhL8gwkup6w)
  
  ![](https://lh4.googleusercontent.com/UheDYJa9FqLHWHdMZcuNHfv2yTfCr9t8D-9FVCxp8CevMxpTvDL7zsB49VXfnFJyYZXfsRiJpGDwvvxMDdQFxoHXHuy8YBiKQvin9dlGVzCNzPX_psMzAiZ8aMb-O96Z0KrmM_8jhUou7xhx-4ySESi8jVoPiq4PU93FGSP_tNraZqL4z8c17a4Yvw)
  
  ![](https://lh5.googleusercontent.com/gkAtHlnyMTmrWC3YOd5qXEcMcqmlvW2N1b1RZONSjWkfXvfbA6NWKdg8xEqmXyGSTia_uYRjVufaCG3czNoCt1HK_bIHnk_cPHkYO1ZMcBJucZP0LTQRN2Kapf_9pZJrGWbjLgelxyykYetzSi3lLPp7IayL8AlujqIlxBIE6uituCFfkoxAyhoVcQ)
  
  ![](https://lh3.googleusercontent.com/aZvmC5N4gG0QTPBkV_tF0tFSAg74VYY7BpwBtXOaYX2X1V3gXsxc7IcdoGF2LG2uBGexFuFEUoLxG_3jmeBzrBmBZ_Men-Mj2bBpNAnm1oyCApCEUlLYbOB1Uj1YphcacLFPkeSFbgEyKpJm-3FejtVhbu_EDrCHSlHxhx511KHuFBCHIaNMu14d9A)
  
  $...$
  
  ![](https://lh4.googleusercontent.com/BhXLmbsBa1xZI4uuvNfhwvx1T8nD_9avVmuUp4xDb6cT6Wp3RQ4gjkNKWTsUcylIcWuvcp5-8jw-P6dESYTkQXKcEl32r5yGo0GG991jnZepttnH5jgofnQVNwRIbqmQHp31ODQR8gxnU_8ETLRwNYRshnQQl89wjDuAKgV8ikcr1BPhQS0sB9lAVg)

- Редактирование картины:
  
  ![](https://lh6.googleusercontent.com/1puVpMOuqOlxtPjdPTg_SmLPU_v1LUODGOtoimzGWELxp2vCnR5H-kCzS7XQUCZ-UuIkdQ9_9AUP9Y39du5gBECXciPr8TPYRONM5YGQZz4r8Gq_qIP-SvhntfJIr2NTgOfAT-S1g6tFKzrqkUQWpyo4cVmLsKJ2P7HSBdI2BlOWxFEw8E8NjHTAFg)
  
  ![](https://lh5.googleusercontent.com/ksZf16JZOZI_deqQT1G8JPhnxKV4IpQugBIYWjtFCgD6mBvN9bUw2LyaarGc2s1B7j5gpEWGI93u_pgtMCyDaScfqlSizpzA1XHGc41G_GKEPOZMSxMpbch1BAMmHlS4t084riKAJnu_05OvTcn0OzZ-C4UNGJXkPOw9qlMHYFR4Yln7EAhjdi5T2w)
  
  ![](https://lh6.googleusercontent.com/yocg-J1gca0KgX9nTGojpXek6cYhRaPaSYCsDLAsIGVo_turyc0uERLptPEwGsog6lF0s56uz6jCQcWycC9ubFRXyp-Sbp1XVsDbwUVkRdP_zDwccJDUKCbmaWCWBRMNbKT5dwmX-Y0d2tSMvfDX2PqegWxI389xGvFSbjNb8r6Rw8dqrRcDe57paw)

- Удаление и просмотр полей аналогично при помощи операций `get key` и `delete key`

# Реляционная модель данных

Модель состоит из:

- идентификатора

- названия

- 2 характеристик типа `DATE`

- 8 характеристик типа `VARCHAR`

В качестве SQL решения будем опираться на Postgres.

## Графическое представление

*Структура реляционной модели данных*

![DB drawio](https://user-images.githubusercontent.com/48078801/197869215-6495f91e-9646-4cda-b5be-bf4f868273ec.png)

*ER-диаграмма*

![ER drawio](https://user-images.githubusercontent.com/48078801/197869285-f72c0e6d-87b4-4735-b3e6-c79922aaeaa7.png)

## Описание назначений коллекций, типов данных и сущностей

**<u>ArtWork</u>** - представляет из себя карточку произведения. 

Содержит его название, автора, краткое описание, год начала, год окончания и материалы, из которых оно сделано, ссылку на изображение, тип произведения, его жанр, музей в котором находится, адрес музея.

## Оценка удельного объема информации

Размеры типов характеристик и количество полей для реализованной сущности ArtWork.

| Тип            | Количество полей в ArtWork | Размер (байт) |
|:--------------:|:--------------------------:|:-------------:|
| SERIAL         | 1                          | 4             |
| DATE           | 2                          | 3             |
| VARCHAR(100)   | 2                          | 101           |
| VARCHAR(200)   | 5                          | 201           |
| VARCHAR(10000) | 2                          | 10001         |

Исходя из выше приведенной таблицы, одна запись содержит

$$4\+3\*2\+101\*2\+201\*5\+10001\*2=21219\\ bytes$$

А соответственно оценка для всей базы данных:

$$21219 \* N\\ bytes$$, где $N$ - количество объектов.

## Избыточность модели

В модели **нет** избыточности.

## Направление роста модели

Так как в модели одна сущность, то рост модели будет зависеть только от количества этих сущностей.

## Запросы к модели

- Сценарий "Поиск нужной картины"

```sql
select * FROM Main.artwork
WHERE name_ = 'Возьми мое сердце' AND
      author_ = 'Богданов Степан Семёнович' AND
      museum_name = 'Great Secrets Museum' AND
      museum_address = '109 Community College Rd Ahoskie NC 27910-9522 USA' AND
      materials = 'Краски' AND
      genre_name = 'Пейзаж';
```

- Сценарий "Создание новой картины"

```sql
DO $$
DECLARE
    new_type varchar(100) =  'Глина';
    new_genre varchar(100) = 'Рококо';
    new_name varchar(200) = 'Закат13';
    new_author varchar(200) = 'Мусоргский М.П.';
    new_description varchar(10000) = '[2022-10-16 23:05:22] Connecting to postgres@localhost…';
    new_museum_name VARCHAR(200) = 'Institute of Fire';
    new_museum_address VARCHAR(200) = '	1102 N Massey Blvd';
    new_materials varchar(200) = 'Краски, известь';
    new_start_year DATE = '2012-05-24';
    new_end_year DATE = '2014-07-12';
    new_url varchar(10000) = 'https://www.imgonline.com.ua/examples/bee-on-daisy.jpg';
BEGIN
    INSERT INTO Main.artwork(type_name, genre_name, name_, author_, description, museum_name, museum_address, materials, start_year_, end_year_)
    select new_type, new_genre, new_name, new_author, new_description, new_museum_name, new_museum_address, new_materials, new_start_year, new_end_year
    where NOT EXISTS (SELECT type_name, genre_name, name_, author_, description, museum_name, museum_address, materials, start_year_, end_year_
                      FROM Main.artwork WHERE type_name = new_type AND
                                              genre_name = new_genre AND
                                              name_ = new_name AND
                                              author_ = new_author AND
                                              description = new_description AND
                                              museum_name = new_museum_name AND
                                              museum_address = new_museum_address AND
                                              materials = new_materials AND
                                              start_year_ = new_start_year AND
                                              end_year_ = new_end_year AND
                                              URL = new_url);
END $$;
```

- Сценарий "Редактирование картины"

```sql
UPDATE Main.artwork
SET name_ = 'No name1'
    WHERE Main.artwork.artworkid = 2;
```

- Сценарий "Удаление картины"

```sql
DELETE  FROM Main.artwork
WHERE Main.artwork.artworkid = 3 ;
SELECT * from Main.artwork order by artworkid;
```

# Сравнение моделей
Оценка для нереляционной модели составляет 21450N байтов, где N - количество
произведений искусства. Это оценка сверху, так как она получена с рассчетом
на максимальный размер хранящихся в свойствах данных. Фактическое наполнение
свойств, например, с текстовым типом данных, будет значительно меньше.
Memcached позволит хранить эти данные без дополнения до максимальных значений.
Но данная модель обладает избыточностью, связанной с необходимостью реализации
ключей.

Для реляционной модели оценка составляет 21219N байтов, при этом данные
хранятся без избыточности.
Объем данных для обеих моделей растет линейно, при увеличении количества
произведений искусства.

При работе с реляционной моделью для каждого действия достаточно 1 запроса,
в то время как в нереляционной модели для выполнения тех же операций 
сложнее поддерживать согласованность данных, количество запросов слишком 
большое даже для простейших CRUD операций.

