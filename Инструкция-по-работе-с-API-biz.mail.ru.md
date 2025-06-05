## Инструкция по работе с API biz.mail.ru

Руководство по использованию API сервиса biz.mail.ru. Эта инструкция поможет вам разобраться с процессом авторизации и выполнения запросов к API.

### Оглавление
1.  [Введение](#введение)
    *   [Что такое API?](#что-такое-api)
2.  [Инструменты для работы с API](#инструменты-для-работы-с-api)
    *   [Терминальная утилита cURL](#терминальная-утилита-curl)
    *   [Графический клиент Postman](#графический-клиент-postman)
3.  [OAuth 2.0 Авторизация](#oauth-20-авторизация)
    *   [Шаг 1: Получение кода авторизации](#шаг-1-получение-кода-авторизации)
    *   [Шаг 2: Получение токена доступа](#шаг-2-получение-токена-доступа)
    *   [Шаг 3: Обновление токена доступа](#шаг-3-обновление-токена-доступа)
    *   [Шаг 4: Получение информации о текущем пользователе по токену](#шаг-4-получение-информации-о-текущем-пользователе-по-токену)
    *   [Шаг 5: Получение информации о доменах доступных текущему пользователю](#шаг-5-получение-информации-о-доменах-доступных-текущему-пользователю)    
    *   [Ошибки авторизации OAuth](#ошибки-авторизации-oauth)
4.  [Работа с API biz.mail.ru](#работа-с-api-bizmailru)
    *   [Общие сведения](#общие-сведения-api)
    *   [Параметры запросов](#параметры-запросов-api)
    *   [Авторизация в API запросах](#авторизация-в-api-запросах)
    *   [Постраничная навигация (Pagination)](#постраничная-навигация-pagination)
    *   [Ошибки клиента API](#ошибки-клиента-api)
    *   [Действующие ограничения (Rate Limits)](#действующие-ограничения-rate-limits)

---

### 1. Введение <a name="введение"></a>

#### Что такое API? <a name="что-такое-api"></a>

API (Application Programming Interface) — это набор правил и протоколов, который позволяет различным программам "общаться" друг с другом. Сервис biz.mail.ru предоставляет API для управления почтой, доменами, пользователями, личными хранилищами и другими функциями.

---

### 2. Инструменты для работы с API <a name="инструменты-для-работы-с-api"></a>

Для взаимодействия с API вы можете использовать различные инструменты. 
Рассмотрим два популярных:

#### Терминальная утилита cURL <a name="терминальная-утилита-curl"></a>
cURL — это инструмент командной строки для передачи данных с использованием различных сетевых протоколов, включая HTTP и HTTPS, которые используются для API-запросов. Он предустановлен на большинстве Linux-систем и macOS, а для Windows его можно скачать.

**Основной синтаксис:**
`curl [опции] [URL]`

*   `-X <МЕТОД>`: Указывает HTTP-метод (GET, POST, PUT, DELETE и т.д.). GET используется по умолчанию.
*   `-H "<Заголовок>: <Значение>"`: Добавляет HTTP-заголовок к запросу (например, для авторизации или указания типа контента).
*   `-d "<данные>"`: Отправляет данные в теле POST-запроса (например, параметры формы).
*   `-u <имя_пользователя:пароль>`: Для базовой HTTP-аутентификации.

Примеры использования cURL будут приведены далее в соответствующих разделах.

#### Графический клиент Postman <a name="графический-клиент-postman"></a>
Postman — это популярное приложение с графическим интерфейсом для тестирования и работы с API. Он позволяет легко создавать и отправлять запросы, просматривать ответы и управлять коллекциями запросов.

**Основные настройки в Postman для отправки запроса:**
1.  **HTTP Метод:** Можно выбрать из выпадающего списка GET, POST, PUT и т.д..
2.  **URL запроса:** Адрес конечной точки API.
3.  **Вкладка "Params":** Для GET-запросов здесь можно указать параметры URL (query parameters).
4.  **Вкладка "Authorization":** Здесь настраиваются различные типы авторизации.
5.  **Вкладка "Headers":** Здесь можно добавить или изменить HTTP-заголовки.
6.  **Вкладка "Body":** Для POST, PUT и других запросов, передающих данные в теле. Здесь вы выбираете тип данных (например, `form-data`, `x-www-form-urlencoded`, `raw` (для JSON, XML, Text)) и вводите сами данные.


---

### 3. OAuth 2.0 Авторизация <a name="oauth-20-авторизация"></a>

Для доступа к API biz.mail.ru используется протокол OAuth 2.0. Это стандартный способ предоставления приложению доступа к ресурсам пользователя без передачи логина и пароля напрямую. 
Процесс состоит из нескольких шагов:

Для примеров будем использовать следующие данные (предоставлены в документации https://biz.mail.ru/developer/oauth.html):
*   `client_id`: `J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5`
*   `client_secret`: `dJyVVMrC2cPftztWdXHjukt2SY97SZMT`
*   `redirect_uri`: `https://localhost` 

#### Шаг 1: Получение кода авторизации <a name="шаг-1-получение-кода-авторизации"></a>

Для начала нужно авторизацоваться на сайте OAuth 2.0 Mail.R под **Администратором или Владельцем** домена u получить код авторизации.

*   **URL запроса:** `GET https://o2.mail.ru/login`
*   **Параметры запроса:**
    *   `response_type`: `code` (обязательный, указывает, что мы хотим получить код авторизации)
    *   `client_id`: `J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5` (идентификатор приложения) 
    *   `redirect_uri`: `https://localhost` (адрес, на который пользователь будет перенаправлен после авторизации)
    *   `scope`: `biz.api userinfo` (запрашиваемые права доступа, через пробел)
    *   `state`: Произвольная строка для защиты от CSRF-атак (сервер должен вернуть её без изменений).

**Пример выполнения из адресной строки браузера:**

Скопируйте и вставьте следующую ссылку в адресную строку вашего браузера:
```
https://o2.mail.ru/login?response_type=code&client_id=J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5&redirect_uri=https://localhost&scope=biz.api%20userinfo&state=randomstring123
```
(Примечание: `%20` это кодированное представление пробела в URL)

Этот запрос откроет страницу авторизации в браузере, возможно потребуется ввод логина и пароля.

**Ответ:**
Если пользователь успешно авторизуется и разрешит доступ, он будет перенаправлен на ваш `redirect_uri` с параметрами в адресной строке:
`{redirect_uri}?state={state}&code={authorization_code}`
Пример: `https://localhost/?state=randomstring123&code=b42019a80b7d76b388b504cc4366e98425fcbd3e37363830`

Полученный `{authorization_code}` (код авторизации) действителен 5 минут и понадобится на следующем шаге.

#### Шаг 2: Получение токена доступа <a name="шаг-2-получение-токена-доступа"></a>

Теперь, имея код авторизации, можно обменять его на токен доступа (`access_token`) и токен обновления (`refresh_token`).

*   **URL запроса:** `POST https://o2.mail.ru/token`
*   **Метод:** `POST`
*   **Тело запроса (Content-Type: application/x-www-form-urlencoded):**
    *   `grant_type`: `authorization_code` (обязательный, указывает, что мы обмениваем код авторизации)
    *   `code`: Код авторизации, полученный на Шаге 1.
    *   `redirect_uri`: Тот же `redirect_uri`, который использовался на Шаге 1.
*   **Аутентификация:** Basic HTTP Authentication. Имя пользователя — это ваш `client_id`, пароль — это ваш `client_secret`.

**Пример для cURL:**
Замените `КОД_АВТОРИЗАЦИИ` на полученный код авторизации в предыдущем шаге и выполните команду в терменале.
```bash
curl -X POST "https://o2.mail.ru/token" -d "grant_type=authorization_code&code=КОД_АВТОРИЗАЦИИ&redirect_uri=https://localhost" -u "J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5:dJyVVMrC2cPftztWdXHjukt2SY97SZMT"
```

**Как сделать в Postman:**
1.  Выберите метод `POST`.
2.  Введите URL: `https://o2.mail.ru/token`.
3.  Перейдите на вкладку "Authorization".
    *   Type: `Basic Auth`
    *   Username: `J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5`
    *   Password: `dJyVVMrC2cPftztWdXHjukt2SY97SZMT`
4.  Перейдите на вкладку "Body".
    *   Выберите `x-www-form-urlencoded`.
    *   Добавьте параметры:
        *   Key: `grant_type`, Value: `authorization_code`
        *   Key: `code`, Value: `КОД_АВТОРИЗАЦИИ` (вставьте ваш код)
        *   Key: `redirect_uri`, Value: `https://localhost`
5.  Нажмите "Send".

**Ответ (JSON):**
```json
{
  "expires_in": 3600,
  "access_token": "6c3c7dcebeba73ba878439237b8cdc302031313737363830",
  "refresh_token": "b42019a80b7d76b388b504cc4366e98425fcbd3e37363830"
}
```
*   `access_token`: Токен доступа. Используется для авторизации запросов к API.
*   `refresh_token`: Токен обновления. Используется для получения нового `access_token`, когда текущий истечет.
*   `expires_in`: Время жизни `access_token` в секундах (например, 3600 секунд = 1 час).

#### Шаг 3: Обновление токена доступа <a name="шаг-3-обновление-токена-доступа"></a>

Когда `access_token` истекает, вы можете использовать `refresh_token` для получения нового `access_token` без повторного прохождения процесса авторизации через OAuth 2.0.

*   **URL запроса:** `POST https://o2.mail.ru/token`
*   **Метод:** `POST`
*   **Тело запроса (Content-Type: application/x-www-form-urlencoded):**
    *   `grant_type`: `refresh_token` (обязательный, указывает, что мы обновляем токен)
    *   `refresh_token`: Ваш `refresh_token`, полученный на Шаге 2.
    *   `client_id`: `J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5` (идентификатор приложения) 
    

**Пример для cURL:**
Замените `ВАШ_REFRESH_TOKEN` на ваш токен обновления.
```bash
curl -X POST "https://o2.mail.ru/token" -d "grant_type=refresh_token&refresh_token=ВАШ_REFRESH_TOKEN&client_id=J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5"
```

**Как сделать в Postman:**
1.  Выберите метод `POST`.
2.  Введите URL: `https://o2.mail.ru/token`.
3.  Перейдите на вкладку "Body".
    *   Выберите `x-www-form-urlencoded`.
    *   Добавьте параметры:
        *   Key: `client_id`, Value: `J34ZMt9oJv3jnx4KuSf2E5RQTxKmNbR5`   
        *   Key: `grant_type`, Value: `refresh_token`
        *   Key: `refresh_token`, Value: `ВАШ_REFRESH_TOKEN`
4.  Нажмите "Send".

**Ответ (JSON):**
```json
{
  "expires_in": 3600,
  "access_token": "4ab90dfebeb475d6aff3702120e6fa4125fcbd3e37363830"
}
```
Вы получите новый `access_token` и его время жизни `expires_in`. Старый `refresh_token` продолжает действовать.

#### Шаг 4: Получение информации о текущем пользователе по токену <a name="шаг-4-получение-информации-о-текущем-пользователе-по-токену"></a>

Если ваш `access_token` имеет право (`scope`) `userinfo`, вы можете получить информацию о пользователе.

*   **URL запроса:** `GET https://o2.mail.ru/userinfo`
*   **Метод:** `GET`
*   **Параметры URL:**
    *   `access_token`: Ваш действующий `access_token`.

**Пример выполнения из адресной строки браузера:**
Замените `ВАШ_ACCESS_TOKEN` на действующий токен. 
```
https://o2.mail.ru/userinfo?access_token=ВАШ_ACCESS_TOKEN
```

**Пример для cURL:**
```bash
curl "https://o2.mail.ru/userinfo?access_token=ВАШ_ACCESS_TOKEN"
```

**Пример для cURL с обработкой JSON-ответа:**
```bash
curl "https://o2.mail.ru/userinfo?access_token=ВАШ_ACCESS_TOKEN" | jq
```

**Как сделать в Postman:**
1.  Выберите метод `GET`.
2.  Введите URL: `https://o2.mail.ru/userinfo`.
3.  Перейдите на вкладку "Params".
    *   Key: `access_token`, Value: `ВАШ_ACCESS_TOKEN`
4.  Нажмите "Send".

**Ответ (JSON):**
```json
{
    "name": "Алексей Иванов",
    "locale": "ru_RU",
    "first_name": "Алексей",
    "last_name": "Иванов",
    "email": "alex@ivanov.ru"
}
```

#### Шаг 5: Получение информации о доменах доступных текущему пользователю <a name="шаг-5-получение-информации-о-доменах-доступных-текущему-пользователю"></a>

В большинстве запросов к API **biz.mail.ru** нужно будет указать `{domain_id}`, для этого получим список доменов доступных текущему пользователю и узнаем их `{domain_id}`. Запрос выполняется по базовому URL API `https://biz.mail.ru/api/v1/`

*   **URL запроса:** `GET https://biz.mail.ru/api/v1/domains`
*   **Метод:** `GET`
*   **Параметры URL:**
    *   `access_token`: Ваш действующий `access_token`.

**Пример выполнения из адресной строки браузера:**
Замените `ВАШ_ACCESS_TOKEN` на действующий токен. 
```
https://biz.mail.ru/api/v1/domains?access_token=ВАШ_ACCESS_TOKEN
```

**Пример для cURL:**
```bash
curl "https://biz.mail.ru/api/v1/domains?access_token=ВАШ_ACCESS_TOKEN"
```

**Пример для cURL с обработкой JSON-ответа:**
```bash
curl "https://biz.mail.ru/api/v1/domains?access_token=ВАШ_ACCESS_TOKEN" | jq
```

**Как сделать в Postman:**
1.  Выберите метод `GET`.
2.  Введите URL: `https://biz.mail.ru/api/v1/domains`.
3.  Перейдите на вкладку "Params".
    *   Key: `access_token`, Value: `ВАШ_ACCESS_TOKEN`
4.  Нажмите "Send".

**Ответ (JSON):**
```json
  {
    "id": 3112,
    "name": "test.com",
    "confirmed": true,
    "migration": false,
    "mx_status": -1,
    "spf_status": -1,
    "shared_address_book": true,
    "dkim": {
      "status": 0,
      "subdomain": "mail._domainkey.test.com",
      "value": "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQDDCXo2/9Yiap0jzdauCeCsAMsuYftQB7oCCE1FIDDMmwoq5hp8HK7KPA+u9Riwmj9zYBAMCBCQckP0wN9Oxs4WUteW1rFLt/6OmNh5b0QrV2M4jy7MLxneu7oqX+dKAKqNZKlH+FReQOoGmaPqadToBeRucif8f1+f8s2YCagzRwIDAQAB"
    },
    "mxs": {
      "records": [
        {
          "priority": 20,
          "record": "alt1.aspmx.l.test.com."
        },
        {
          "priority": 50,
          "record": "alt4.aspmx.l.test.com."
        },
        {
          "priority": 40,
          "record": "alt3.aspmx.l.test.com."
        },
        {
          "priority": 10,
          "record": "aspmx.l.test.com."
        },
        {
          "priority": 30,
          "record": "alt2.aspmx.l.test.com."
        }
      ],
      "next_at": "2013-01-15T07:17:34Z",
      "checked_at": "2013-01-15T07:17:34Z"
    },
    "created_at": "2013-01-04T17:29:49Z",
    "is_blocked": false,
    "user_count": 10,
    "is_deleted": false,
    "is_blocked": false,
    "features": [
        "contacts-enabled"
    ],
    "is_type_confirmed": false,
    "domain_version": 2,
    "confirmed_at": null,
    "confirmation_type": "html",
    "contacts": {
        "name": "Фамилия",
        "email": "test@test.ru",
        "phone": "81234567890"
    }
    "block_reason": null,
    "is_trial": false,
  }
```
Найдите в списке `id` соответствующий URL домена `name`и используйте его как `{domain_id}` в URL запросах к API biz.mail.ru.


#### Ошибки авторизации OAuth <a name="ошибки-авторизации-oauth"></a>
В случае ошибок сервер авторизации вернет JSON с описанием проблемы. HTTP статус может быть 200 OK, 401 Unauthorized или 500 Internal Server Error.

**Формат ответа об ошибке:**
```json
{
  "error": "текстовый_код_ошибки",
  "error_code": числовой_код_ошибки,
  "error_description": "описание ошибки"
}
```
**Пример:**
```json
{
  "error": "invalid_request",
  "error_code": 2,
  "error_description": "Client has issued malformed or illegal request"
}
```
**Основные коды ошибок:**
*   `invalid_client` (1): Неверный `client_id` или `client_secret`.
*   `invalid_request` (2): Неверные параметры, неправильный код авторизации или токен.
*   `token_not_found` (6): Неправильный токен (например, истекший `access_token`). В этом случае необходимо заново пройти процедуру обновления токена.

---

### 4. Работа с API biz.mail.ru <a name="работа-с-api-bizmailru"></a>
После того как вы получили `access_token`, вы можете использовать его для выполнения запросов к основному API сервиса biz.mail.ru.

#### Общие сведения <a name="общие-сведения-api"></a>
*   **Базовый URL API:** `https://biz.mail.ru/api/v1/`
*   **Протокол:** Только HTTPS.
*   **Формат ответов:** Всегда JSON.
*   **Формат времени (timestamps):** ISO 8601 в UTC, например, `YYYY-MM-DDTHH:MM:SSZ`.

#### Параметры запросов <a name="параметры-запросов-api"></a>
Параметры могут передаваться как часть URL или в теле запроса.

1.  **Параметры в URL (Path Parameters):**
    Некоторые идентификаторы (например, ID домена или пользователя) являются частью пути URL.
    Пример: `https://biz.mail.ru/api/v1/domain/{domain_id}/users/{user_id}`
    Здесь `{domain_id}` и `{user_id}` нужно заменить на реальные значения.

2.  **Параметры в строке запроса (Query Parameters):**
    Для `GET`-запросов параметры передаются в строке URL после знака `?`.
    Пример: `GET /api/v1/test?parameter1=value1&parameter2=value2`

3.  **Параметры в теле запроса (Body Parameters):**
    Для `POST`, `PUT` и других методов, изменяющих данные, параметры передаются в теле запроса. `Content-Type` заголовок указывает формат данных в теле.
    *   **`application/x-www-form-urlencoded`**: Стандартный формат для HTML-форм.
        Данные: `parameter1=value1&parameter2=value2`
    *   **`application/json`**: Параметры передаются как JSON-объект.
        Данные: `{"parameter1": "value1", "parameter2": "value2"}`
    *   **`multipart/form-data`**: Используется для загрузки файлов или передачи бинарных данных вместе с текстовыми параметрами.

**Примеры запросов:**

*   **GET-запрос (получение данных):**
    *   **cURL:**
        ```bash
        curl "https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN&parameter1=value1"
        ```
    *   **Браузер (адресная строка):**
        ```
        https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN&parameter1=value1
        ```
    *   **Postman:**
        1.  Метод: `GET`
        2.  URL: `https://biz.mail.ru/api/v1/test`
        3.  Вкладка "Params":
            *   Key: `access_token`, Value: `ВАШ_ACCESS_TOKEN`
            *   Key: `parameter1`, Value: `value1`

*   **POST-запрос с `application/x-www-form-urlencoded`:**
    *   **cURL:**
        ```bash
        curl -X POST "https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN" \
             -d "parameter1=value1&parameter2=value2"
        ```
    *   **Postman:**
        1.  Метод: `POST`
        2.  URL: `https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN` (токен можно передать и в URL, и в заголовке)
        3.  Вкладка "Body": выбрать `x-www-form-urlencoded`
            *   Key: `parameter1`, Value: `value1`
            *   Key: `parameter2`, Value: `value2`
        4.  Вкладка "Headers": Postman автоматически добавит `Content-Type: application/x-www-form-urlencoded`.

*   **POST-запрос с `application/json`:**
    *   **cURL:**
        ```bash
        curl -X POST "https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN" \
             -H "Content-Type: application/json" \
             -d '{"parameter1": "value1", "parameter2": "value2"}'
        ```
    *   **Postman:**
        1.  Метод: `POST`
        2.  URL: `https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN`
        3.  Вкладка "Headers":
            *   Key: `Content-Type`, Value: `application/json`
        4.  Вкладка "Body": выбрать `raw`, затем из выпадающего списка справа выбрать `JSON`.
            В текстовое поле ввести: `{"parameter1": "value1", "parameter2": "value2"}`

*   **POST-запрос с `multipart/form-data` (например, для загрузки файла):**
    *   **cURL:**
        ```bash
        curl -X POST "https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN" \
             -F "parameter1=value1" \
             -F "file_parameter=@/путь/к/вашему/файлу.txt"
        ```
    *   **Postman:**
        1.  Метод: `POST`
        2.  URL: `https://biz.mail.ru/api/v1/test?access_token=ВАШ_ACCESS_TOKEN`
        3.  Вкладка "Body": выбрать `form-data`
            *   Key: `parameter1`, Value: `value1`
            *   Key: `file_parameter`, справа от "Key" выберите "File" вместо "Text", затем в поле "Value" нажмите "Select Files" и выберите ваш файл.

#### Авторизация в API запросах <a name="авторизация-в-api-запросах"></a>
Каждый запрос к API (кроме запросов OAuth для получения токена) должен содержать ваш `access_token`. Его можно передать двумя способами:

1.  **Как параметр строки запроса `access_token`:**
    *   **cURL:**
        ```bash
        curl "https://biz.mail.ru/api/v1/domains?access_token=ВАШ_ACCESS_TOKEN"
        ```
    *   **Браузер (для GET-запросов):**
        ```
        https://biz.mail.ru/api/v1/domains?access_token=ВАШ_ACCESS_TOKEN
        ```
    *   **Postman:**
        Добавить `access_token` как параметр на вкладке "Params".

2.  **В заголовке `Authorization: Bearer`:** 
    *   **cURL:**
        ```bash
        curl -H "Authorization: Bearer ВАШ_ACCESS_TOKEN" "https://biz.mail.ru/api/v1/domains"
        ```
    *   **Postman:**
        1.  Выберите метод `GET`.
        2.  Введите URL: `https://biz.mail.ru/api/v1/domains`.
        3.  Перейдите на вкладку "Authorization".
            *   Type: `Bearer Token`.
            *   Token: `ВАШ_ACCESS_TOKEN`.
        
        Или:

        3.  Перейдите на вкладку "Headers".
            *   Key: `Authorization`, Value: `Bearer ВАШ_ACCESS_TOKEN`.

#### Постраничная навигация (Pagination) <a name="постраничная-навигация-pagination"></a>
Некоторые запросы, возвращающие списки (например, список пользователей), поддерживают постраничную навигацию.
*   `limit`: Количество элементов на странице (по умолчанию 25, максимум 100).
*   `offset`: Смещение от начала списка (сколько элементов пропустить).

**Пример запроса:**
`GET https://biz.mail.ru/api/v1/domains/1111/users?limit=50&offset=0` (получить первых 50 пользователей)
`GET https://biz.mail.ru/api/v1/domains/1111/users?limit=50&offset=50` (получить следующие 50 пользователей)

**Формат ответа для списков с пагинацией:**
```json
{
  "paging": {
    "previous": "url_предыдущей_страницы (если есть)",
    "next": "url_следующей_страницы (если есть)",
    "results_count": общее_количество_объектов
  },
  "data": [
    // ... массив объектов ...
    {
      "id": 14423,
      "username": "alex",
      "email": "alex@test.com",
      // ... другие поля пользователя ...
    }
  ]
}
```
Если все результаты помещаются на одну страницу или отсутствует пагинация, поля `previous` и `next` могут отсутствовать.

#### Ошибки клиента API <a name="ошибки-клиента-api"></a>
Если ваш запрос некорректен, API вернет ошибку.

*   **HTTP код 400 (Bad Request):** Ошибка в данных запроса.
    **Ответ:**
    ```json
    {
      "code": 0, // Уникальный код ошибки
      "message": "Ошибка валидации данных.", // Текст описания ошибки
      "data":  { // Дополнительная информация, может отсутствовать
        "name": ["Недопустимое имя домена"]
      }
    }
    ```
    **Общие коды ошибок (поле `code`):**
    *   `0`: Ошибка валидации данных.
    *   `1`: Домен не подтвержден.
    *   `2`: В данный момент Вы не можете воспользоваться выбранной услугой.

*   **HTTP код 403 (Forbidden):** Ошибка аутентификации (например, неверный или отсутствующий `access_token`). В этом случае возможно необходимо пройти процедуру обновления токена.

    **Ответ:**
    ```json
    {
      "message": "Authentication credentials were not provided."
    }
    ```

*   **HTTP код 429 (Too Many Requests):** Превышен лимит запросов.

#### Действующие ограничения (Rate Limits) <a name="действующие-ограничения-rate-limits"></a>
*   Любые запросы с одного IP-адреса: не более 200 запросов в минуту.
*   Запросы на добавление домена: не более 50 запросов в минуту.

---

Эта инструкция поможет начать работу с API biz.mail.ru. Внимательно изучите документацию по конкретным и актуальным методам API на сайте https://biz.mail.ru/developer/ 