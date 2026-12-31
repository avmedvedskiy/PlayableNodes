# PlayableNodes 🎬

Анимации для Unity, которые собирают в инспекторе из готовых узлов, а из кода запускают одной строкой.

## 📑 Содержание
- [📝 Введение](#-введение)
- [📦 Состав](#-состав)
- [🔧 Установка](#-установка)
- [💻 Пример](#-пример)
- [📚 Документация](#-документация)
- [🔍 Инспектор](#-инспектор)
- [🤝 Совместимость](#-совместимость)

## 📝 Введение

**Узел** — одно действие с объектом: сдвинуть, изменить прозрачность, проиграть частицы. Из узлов собирают **трек** — анимацию с именем, например `Show`. Компонент на префабе хранит треки и играет их по имени.

Что это даёт:

- длительность, задержки и кривые меняют в инспекторе, без правки кода;
- результат видно в редакторе без Play Mode;
- код может подменить цель анимации: например, иконка летит к счётчику, который заранее неизвестен;
- окончания трека можно дождаться через `await` (UniTask);
- можно добавлять свои узлы.

**Пакет не заменяет DOTween.** Для простого одноразового движения подходит обычный твин в коде. Узлы нужны для анимаций, которые настраивают в инспекторе, используют повторно или которым цель задают во время игры. В одном проекте можно использовать оба способа.

## 📦 Состав

| Пакет | Что внутри |
|---|---|
| `com.avmedvedskiy.playblenodes.core` | компоненты для запуска треков, пины, взаимодействие с целью, базовый класс узла. Готовых анимаций нет |
| `com.avmedvedskiy.playblenodes.tween` | 46 готовых узлов, большинство на DOTween |

Обычно нужны оба.

## 🔧 Установка

1. Установите [DOTween](https://dotween.demigiant.com/) и в окне **Tools → Demigiant → DOTween Utility Panel** нажмите **Create ASMDEF**.
2. Добавьте `UNITASK_DOTWEEN_SUPPORT` в Project Settings → Player → Scripting Define Symbols для каждой платформы.
3. Добавьте в `Packages/manifest.json`:

```json
{
  "scopedRegistries": [
    {
      "name": "avmedvedskiy",
      "url": "https://registry.npmjs.org",
      "scopes": ["com.avmedvedskiy"]
    }
  ],
  "dependencies": {
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask",
    "com.avmedvedskiy.managedreference": "1.3.0",
    "com.avmedvedskiy.playblenodes.core": "1.1.3",
    "com.avmedvedskiy.playblenodes.tween": "1.1.5"
  }
}
```

Пакеты не объявляют зависимостей, поэтому UniTask, ManagedReference и DOTween нужно указать самим. Ещё нужны `com.unity.ugui` и TextMeshPro. Подробности по сборкам — в README пакетов.

## 💻 Пример

На префабе — компонент `TrackPlayerCollection` с треком `Intro`. Запуск из кода:

```csharp
using Cysharp.Threading.Tasks;
using PlayableNodes;
using UnityEngine;

public sealed class Intro : MonoBehaviour
{
    [SerializeField] private TrackPlayerCollection _tracks;

    private void Start() => PlayAsync().Forget();

    private async UniTaskVoid PlayAsync()
    {
        var token = destroyCancellationToken;

        await _tracks.PlayAsync("Intro", token)
            .AttachExternalCancellation(token)
            .SuppressCancellationThrow();

        if (token.IsCancellationRequested)
            return;

        Debug.Log("Intro is over");
    }
}
```

Не запускайте трек без токена, если ждёте его конца: когда объект уничтожен, такой `await` не завершится никогда. Почему так, описано в README пакета Core.

## 📚 Документация

- [Gameplay.PlayableNodes.Core](Gameplay.PlayableNodes.Core/README.md) — быстрый старт, запуск и отмена, пины, взаимодействие с целью, свой узел, предпросмотр, частые ошибки.
- [Gameplay.PlayableNodes.Tween](Gameplay.PlayableNodes.Tween/README.md) — список узлов, полёт к цели, частицы, свой узел на DOTween, особенности узлов.

## 🔍 Инспектор
![image](https://github.com/avmedvedskiy/PlayableNodes/assets/17832838/a639a671-1c21-438c-8feb-444a1323a185)
![image](https://github.com/avmedvedskiy/PlayableNodes/assets/17832838/4f66e48a-be8e-4527-8bc6-5205bc65c99e)

**Сохранение в ScriptableObject**
![image](https://github.com/avmedvedskiy/PlayableNodes/assets/17832838/7a992f24-6018-4dd3-b2d7-50a247016042)

**Ретаргет из ScriptableObject**
![image](https://github.com/avmedvedskiy/PlayableNodes/assets/17832838/a96554f3-6ca7-45d5-81f7-9fbbfac79748)

## 🤝 Совместимость

Unity **2022.3** или новее, UniTask **2.4.0** или новее, ManagedReference **1.3.0**, DOTween (проверено на 1.2.825).
