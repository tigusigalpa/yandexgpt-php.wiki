'''# Интеграция с Laravel

YandexGPT PHP SDK разработан для бесшовной интеграции с фреймворком Laravel. Это руководство описывает, как использовать SDK в ваших Laravel-приложениях.

---

## Service Provider и Facade

Пакет включает в себя сервис-провайдер и фасад, которые автоматически регистрируются механизмом автообнаружения пакетов Laravel.

-   **Service Provider:** `Tigusigalpa\YandexGPT\Laravel\YandexGPTServiceProvider`
-   **Facade:** `Tigusigalpa\YandexGPT\Laravel\Facades\YandexGPT`

### Как это работает

1.  **Конфигурация:** Сервис-провайдер объединяет конфигурационный файл пакета (`yandexgpt.php`) с конфигурацией вашего приложения.
2.  **Внедрение зависимостей:** Он регистрирует `YandexGPTClient` как синглтон в сервис-контейнере, что означает, что один экземпляр создается и используется повторно на протяжении всего жизненного цикла приложения.
3.  **Фасад:** Он предоставляет удобный статичный интерфейс для доступа к экземпляру `YandexGPTClient`.

---

## Использование с помощью фасада

Фасад `YandexGPT` — это самый простой способ получить доступ к функциональности SDK.

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\YandexGPT\Laravel\Facades\YandexGPT;
use Tigusigalpa\YandexGPT\Models\YandexGPTModel;

class AiController extends Controller
{
    public function generateSummary(Request $request)
    {
        $articleText = $request->input('text');
        $prompt = "Сделай краткое изложение следующей статьи: \n\n{$articleText}";

        // Используйте фасад для генерации текста
        $response = YandexGPT::generateText(
            $prompt,
            YandexGPTModel::YANDEX_GPT_LITE
        );

        $summary = $response['result']['alternatives'][0]['message']['text'];

        return response()->json(['summary' => $summary]);
    }
}
```

---

## Использование с помощью внедрения зависимостей

Для лучшей тестируемости и явного управления зависимостями вы можете внедрять `YandexGPTClient` напрямую в ваши контроллеры или другие сервисы.

```php
<?php

namespace App\Services;

use Tigusigalpa\YandexGPT\YandexGPTClient;

class ContentService
{
    protected $yandexGptClient;

    // Внедрение клиента через конструктор
    public function __construct(YandexGPTClient $yandexGptClient)
    {
        $this->yandexGptClient = $yandexGptClient;
    }

    public function generateProductDescription(string $productName): string
    {
        $prompt = "Напиши привлекательное описание для продукта: {$productName}";

        $response = $this->yandexGptClient->generateText($prompt);

        return $response['result']['alternatives'][0]['message']['text'];
    }
}
```

---

## Публикация конфигурации

Чтобы настроить параметры по умолчанию, опубликуйте конфигурационный файл:

```bash
php artisan vendor:publish --tag=yandexgpt-config
```

Эта команда скопирует файл `yandexgpt.php` в вашу папку `config`. Затем вы сможете изменить модель по умолчанию, таймауты API и другие параметры.
'''
