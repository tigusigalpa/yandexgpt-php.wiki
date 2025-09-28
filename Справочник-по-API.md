'''# Справочник по API

На этой странице представлен справочник по основным классам и методам в YandexGPT PHP SDK.

---

## `Tigusigalpa\YandexGPT\YandexGPTClient`

Основной клиентский класс для взаимодействия с YandexGPT API.

### `__construct(string $oauthToken, string $folderId, ?GuzzleHttp\Client $httpClient = null)`

-   **`$oauthToken`**: Ваш OAuth-токен Яндекса.
-   **`$folderId`**: ID вашего каталога в Yandex Cloud.
-   **`$httpClient`**: (Опционально) Пользовательский экземпляр Guzzle HTTP клиента.

### `generateText(string $prompt, string $modelUri = null, array $options = []): array`

Отправляет один текстовый промпт модели.

-   **`$prompt`**: Текстовый промпт для отправки.
-   **`$modelUri`**: (Опционально) Модель для использования. По умолчанию используется модель из конфигурации.
-   **`$options`**: (Опционально) Массив параметров генерации. См. [Параметры генерации](#параметры-генерации).
-   **Возвращает**: Массив, содержащий ответ API.

### `generateFromMessages(array $messages, string $modelUri = null, array $options = []): array`

Отправляет историю переписки модели.

-   **`$messages`**: Массив объектов сообщений.
-   **`$modelUri`**: (Опционально) Модель для использования.
-   **`$options`**: (Опционально) Массив параметров генерации.
-   **Возвращает**: Массив, содержащий ответ API.

### `getAuthManager(): OAuthTokenManager`

Возвращает экземпляр `OAuthTokenManager` для управления облачными ресурсами.

-   **Возвращает**: Экземпляр `OAuthTokenManager`.

---

## `Tigusigalpa\YandexGPT\Auth\OAuthTokenManager`

Вспомогательный класс для аутентификации и управления ресурсами.

### `getIamToken(): string`

Получает новый IAM-токен, используя настроенный OAuth-токен.

-   **Возвращает**: Строка с новым IAM-токеном.

### `listClouds(): array`

Возвращает список всех облаков, доступных пользователю.

-   **Возвращает**: Массив объектов облаков.

### `listFolders(string $cloudId): array`

Возвращает список всех каталогов в указанном облаке.

-   **`$cloudId`**: ID облака.
-   **Возвращает**: Массив объектов каталогов.

### `createFolder(string $cloudId, string $name, string $description = ''): array`

Создает новый каталог.

-   **`$cloudId`**: ID облака, в котором будет создан каталог.
-   **`$name`**: Имя нового каталога.
-   **`$description`**: (Опционально) Описание для каталога.
-   **Возвращает**: Массив, представляющий созданный каталог.

### `assignRole(string $folderId, string $subjectType, string $subjectId, string $role)`

Назначает роль пользователю или сервисному аккаунту для указанного каталога.

-   **`$folderId`**: ID каталога.
-   **`$subjectType`**: Тип субъекта (например, `userAccount`, `serviceAccount`).
-   **`$subjectId`**: ID пользователя или сервисного аккаунта.
-   **`$role`**: Роль для назначения (например, `ai.languageModels.user`).

---

## Параметры генерации

Эти опции можно передать в массиве `$options` в методы `generateText` и `generateFromMessages`.

```php
$options = [
    'completionOptions' => [
        'stream' => false,        // Потоковая передача пока не поддерживается SDK
        'temperature' => 0.6,     // Значение от 0.0 до 1.0. Контролирует креативность.
        'maxTokens' => 2000      // Максимальное количество токенов для генерации.
    ]
];
```

Для полного и актуального списка параметров обратитесь к официальной [документации YandexGPT API](https://yandex.cloud/ru/docs/foundation-models/concepts/api-reference/v1/TextGeneration/completion).
'''
