# Gameplay.PlayableNodes.Tween

Готовые узлы для [Gameplay.PlayableNodes.Core](https://github.com/avmedvedskiy/PlayableNodes/blob/main/Gameplay.PlayableNodes.Core/README.md): движение, поворот, масштаб, UI, материалы, текст, частицы, `Animator` и физика. Большинство работает на DOTween.

Как запускать треки, ждать конца, отменять и подменять цели, описано в README пакета Core. Здесь — установка, список узлов и их особенности.

- [Когда использовать](#когда-использовать)
- [Установка](#установка)
- [Узлы](#узлы)
- [Настройки, общие для узлов](#настройки-общие-для-узлов)
- [Полёт к цели](#полёт-к-цели)
- [Частицы, летящие к цели](#частицы-летящие-к-цели)
- [Свой узел на DOTween](#свой-узел-на-dotween)
- [Что происходит при отмене](#что-происходит-при-отмене)
- [Частые ошибки](#частые-ошибки)
- [Вспомогательные методы](#вспомогательные-методы)

## Когда использовать

**Пакет не заменяет DOTween, а использует его.** Простое одноразовое движение проще написать обычным твином в коде. Узлы нужны для анимаций, которые настраивают в инспекторе, используют повторно или которым цель задают во время игры.

## Установка

Unity **2022.3** или новее. `package.json` не объявляет зависимостей, их нужно поставить самим.

1. **DOTween.** Описание проверено на версии 1.2.825. В окне **Tools → Demigiant → DOTween Utility Panel** нажмите **Create ASMDEF**: пакету нужна сборка `DOTween.Modules`. Модули UI и Sprites не отключайте.
2. **Define `UNITASK_DOTWEEN_SUPPORT`.** Добавьте его в Project Settings → Player → Scripting Define Symbols **для каждой платформы**. Без него UniTask не умеет ждать твины, и пакет не компилируется. Если DOTween установлен как пакет `com.demigiant.dotween`, define включится сам.
3. **Пакеты** в `Packages/manifest.json`:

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

Ещё нужны `com.unity.ugui` и TextMeshPro, даже если в проекте нет узлов для текста: отключить их сборки нельзя.

| Сборка | Что внутри | Ссылки в asmdef |
|---|---|---|
| `PlayableNodes.Runtime` | почти все узлы | `PlayableNodes.Core.Runtime`, `ManagedReference.Runtime`, `DOTween.Modules`, `UniTask`, `UniTask.DOTween`, `UniTask.Linq` |
| `PlayableNodes.Text.Runtime` | узлы для текста | `PlayableNodes.Runtime`, `PlayableNodes.Core.Runtime`, `Unity.TextMeshPro`, `DOTween.Modules` |
| `PlayableNodes.TextExtensions.Runtime` | `SetSmoothValue` | `Unity.TextMeshPro`, `DOTween.Modules` |
| `PlayableNodes.Editor` | инспектор | `PlayableNodes.Core.Editor`, `PlayableNodes.Core.Runtime`, `PlayableNodes.Runtime`, `ManagedReference.Editor` |

## Узлы

Узел появляется в меню, если подходит к типу компонента в `Context`. Узлы для `Transform` доступны для любого компонента.

**Пин** — тип значения для `ChangeEndValueByPin`. Прочерк означает, что по пину этот узел не меняется.

### Transform

| Узел | Что делает | Пин |
|---|---|---|
| `MoveTransform` | двигает в заданную точку, локальную или мировую | `Vector3` |
| `MoveConstraintTransform` | то же в мировых координатах, с отдельным ease для X, Y и Z | `Vector3` |
| `MoveRelativeTransform` | сдвигает на заданный вектор, всегда в мировых координатах | — |
| `MoveToTargetTransform` | двигает к другому объекту | `Transform` |
| `MoveToTargetConstraintTransform` | то же, с отдельным ease для X, Y и Z | `Transform` |
| `MoveToTarget2DBezierTransform` | летит к объекту по дуге в плоскости XY, при мировом Z = 0 | `Transform` |
| `MoveToTarget3DBezierTransform` | летит по дуге в пространстве, может поворачиваться вдоль пути | `Transform` |
| `FollowToTargetTransform` | летит к объекту, который движется | `Transform` |
| `RotateTransform` | поворачивает до заданных углов | — |
| `RotateToTargetTransform` | поворачивает так же, как повёрнут другой объект | `Transform` |
| `LookAtTargetTransform` | поворачивает лицом к объекту | `Transform` |
| `ScaleTransform` | меняет масштаб, одинаково по всем осям | `float` |
| `ScaleToTargetTransform` | меняет масштаб до `localScale` другого объекта | `Transform` |
| `ScaleByCurveTransform` | умножает масштаб на кривую, общую или для каждой оси | — |
| `ScalePunchTransform` | «удар» масштабом | — |
| `PositionPunchTransform` | «удар» позицией | — |
| `ShakeTransform` | тряска **масштаба**, а не позиции | — |
| `SetActiveTransform` | включает или выключает объект | — |
| `InteractTarget` | вызывает `ITargetInteract.Interact()` у указанного объекта | `Transform` |

### RectTransform

| Узел | Что делает | Пин |
|---|---|---|
| `AnchoredPositionTransform` | двигает `anchoredPosition` | — |
| `SetAnchoredPositionTransform` | сразу ставит `anchoredPosition` | — |
| `SizeTransform` | меняет `sizeDelta` | — |
| `SizeByTargetTransform` | меняет `sizeDelta` до размера другого `RectTransform` плюс отступ | `Transform` |
| `SizeByTextTransform` | меняет `sizeDelta` под размер текста. Отступ и ограничение действуют только на высоту | — |
| `RebuildLayoutEveryFrame` | каждый кадр в течение `Duration` пересчитывает layout | — |

### UI и текст

| `Context` | Узел | Что делает | Пин |
|---|---|---|---|
| `CanvasGroup` | `FadeCanvasGroup` | меняет прозрачность | — |
| `Graphic` | `FadeGraphic` | меняет прозрачность | — |
| `Graphic` | `ColorGraphic` | меняет цвет | — |
| `Image` | `AnimateImageMaterialFloatVariable` | меняет `float` в материале | — |
| `Image` | `AnimateImageMaterialVectorVariable` | меняет `Vector4` в материале | — |
| `TMP_Text` | `MaxVisibleCharactersText` | печатает текст по буквам | — |

### Рендереры

| `Context` | Узел | Что делает | Пин |
|---|---|---|---|
| `SpriteRenderer` | `SpriteColorGraphic` | меняет цвет | — |
| `Renderer` | `AnimateRendererMaterialFloatVariable` | меняет `float` в материале | — |
| `Renderer` | `AnimateRendererMaterialFloatCurve` | меняет `float` в материале по кривой | — |
| `Renderer` | `AnimateRendererMaterialVectorVariable` | меняет `Vector4` в материале | — |
| `SortingGroup` | `ChangeSortingGroupOrder` | сразу ставит `sortingOrder` | — |

### Анимации, частицы, физика

| `Context` | Узел | Что делает | Пин |
|---|---|---|---|
| `Animation` | `PlayAnimation` | играет клип по имени и ждёт его конца | `string`, имя клипа |
| `Animator` | `SetTriggerAnimator` | включает триггер и ждёт `Duration` | — |
| `Animator` | `SetBoolAnimator` | ставит `bool` и ждёт `Duration` | — |
| `TrackPlayerCollection` | `TrackAnimation` | играет трек другого компонента и ждёт его конца | — |
| `ParticleSystem` | `PlayParticleSystem` | играет систему в течение `Duration` | — |
| `ParticleSystem` | `StopParticleSystem` | прекращает выпуск частиц и ждёт `Duration` | — |
| `MoveParticlesToTarget` | `PlayParticleToTarget` | играет частицы, которые летят к объекту | `Transform` |
| `Rigidbody` | `AddForceRigidbody` | выключает `isKinematic`, толкает и ждёт `Duration` | — |
| `Rigidbody` | `AddRandomForceRigidbody` | то же со случайной силой из диапазона | — |
| `Collider` | `EnableCollider` | включает или выключает коллайдер | — |

### Узлы, у которых `Duration` работает не так, как ждёшь

- `SetActiveTransform`, `InteractTarget`, `EnableCollider`, `SetAnchoredPositionTransform`, `ChangeSortingGroupOrder` срабатывают мгновенно, `Duration` не учитывают.
- `PlayAnimation` и `TrackAnimation` длятся столько, сколько сам клип или трек. Зацикленный клип не закончится, пока трек не отменят.
- `MaxVisibleCharactersText` по умолчанию считает `Duration` на **одну букву**. Для общего времени выберите `Total`.
- `PlayParticleSystem` через `Duration` останавливает систему **и убирает живые частицы**, если она не зациклена. Стандартных 0.33 с обычно мало. Зацикленная система продолжит играть и после конца узла.
- `MoveConstraintTransform` ждёт `Delay` дважды: до старта пройдёт `Delay × 2`.

## Настройки, общие для узлов

### Ease

Кроме стандартных кривых DOTween можно выбрать `INTERNAL_Custom` и нарисовать свою. Второе поле умножает силу «перелёта» у `Back`, `Elastic` и `Flash`, на остальные не влияет.

**По умолчанию стоит `OutBack`**: значение проскакивает конец и возвращается. Для движения и масштаба это красиво, а для прозрачности, цвета, материалов и печати текста выбирайте `Linear` или `OutQuad`.

### Начальное значение

Начало `Direct` с нулём по умолчанию у `MoveTransform`, `MoveConstraintTransform`, `AnchoredPositionTransform`, `SizeTransform`, `SizeByTargetTransform`, `SizeByTextTransform`, `ScalePunchTransform`, `FadeCanvasGroup` и `FadeGraphic`. У цвета начало и конец — белый. Чтобы начать с текущего состояния, выберите `Dynamic`. `ScalePunchTransform` с настройками по умолчанию сделает объект невидимым: его масштаб станет 0.

Если у узла есть `Delay`, важно, **когда** начальное значение применяется:

| Узлы | Когда применяется начало |
|---|---|
| прозрачность, цвет, `AnchoredPositionTransform`, `SizeTransform`, `SizeByTextTransform`, `ScalePunchTransform`, `PositionPunchTransform` | сразу при запуске трека, до `Delay` |
| `MoveTransform`, `MoveToTargetTransform`, `MoveToTargetConstraintTransform`, `MoveConstraintTransform`, `ScaleTransform`, `ScaleToTargetTransform`, `SizeByTargetTransform` | после `Delay` |

Например, `FadeCanvasGroup` с началом 0 и задержкой скроет объект сразу. `ScaleTransform` с началом 0 и задержкой оставит его в полном размере, а после задержки он резко станет нулевым и начнёт расти. Чтобы объект с масштабом не мигал, поставьте ему 0 заранее.

### Когда читается цель

`MoveToTargetTransform`, `MoveToTargetConstraintTransform`, `InteractTarget` и `PlayParticleToTarget` берут цель после `Delay`. Остальные узлы берут её при запуске трека. Дуги Безье тогда же запоминают и начальную точку: если за время задержки объект сдвинется, он прыгнет обратно.

За целью во время полёта следит только `FollowToTargetTransform`. Если цель сдвинулась в середине пути, отсчёт времени начинается почти заново, и полёт займёт больше, чем `Duration`.

## Полёт к цели

Типичная задача: награда летит к счётчику, счётчик подпрыгивает и меняет число.

На летящем объекте — `TrackPlayerCollection` с треком `Fly`:

1. Создайте `TrackNode`, `Context` — сам объект.
2. Добавьте `MoveToTargetTransform`, начало `Dynamic`, пин 1.
3. Оставьте включённым **Interact Target**: по прилёте узел сам вызовет `Interact()` у цели.

На счётчике — `PunchTargetInteract`. Он подпрыгивает и вызывает `UnityEvent`, по которому обновляется число.

Из кода задайте цель и запустите трек:

```csharp
using System.Threading;
using Cysharp.Threading.Tasks;
using PlayableNodes;
using PlayableNodes.Extensions;
using UnityEngine;

public sealed class RewardIcon : MonoBehaviour
{
    private const int TARGET_PIN = 1;

    [SerializeField] private TrackPlayerCollection _tracks;

    public async UniTask FlyToAsync(Transform counter)
    {
        var token = destroyCancellationToken;
        _tracks.ChangeEndValueByPin(TARGET_PIN, counter);

        await _tracks.PlayAsync("Fly", token)
            .AttachExternalCancellation(token)
            .SuppressCancellationThrow();

        if (!token.IsCancellationRequested)
            Destroy(gameObject);
    }
}
```

### Кто вызывает `Interact()`

| Узел | Вызывает сам |
|---|---|
| `MoveToTargetTransform`, `MoveToTargetConstraintTransform`, `MoveToTarget2DBezierTransform`, `MoveToTarget3DBezierTransform` | да, если включён **Interact Target** (включён по умолчанию) |
| `FollowToTargetTransform`, `MoveTransform` и остальные | нет, добавьте узел `InteractTarget` |

- Узел `InteractTarget` стартует вместе с остальными. Поставьте ему `Delay`, равный времени полёта, и тот же пин.
- Не используйте оба способа сразу: `Interact()` сработает дважды.

### Компоненты для цели

| Компонент | Что делает |
|---|---|
| `PunchTargetInteract` | «удар» масштабом |
| `PunchTargetPositionInteract` | «удар» позицией. Сила по умолчанию 0.2 — для UI это незаметно, увеличьте |
| `AnimationTargetInteract` | играет клип legacy-компонента `Animation` |

Все три сначала вызывают `UnityEvent` из `BaseTargetInteract`.

- `PunchTargetInteract` рассчитан на частые попадания: новый удар начинает анимацию сначала, и масштаб не накапливается.
- Исходный масштаб он запоминает при первом ударе и хранит до выключения объекта. Если масштаб счётчика меняет другая анимация, следующий удар вернёт старое значение.
- Если выключить объект посреди удара, масштаб останется промежуточным. То же относится к `PunchTargetPositionInteract` и позиции.
- У `AnimationTargetInteract` поле **Target** обязательно, хотя подсказка в инспекторе обещает другое.

## Частицы, летящие к цели

`MoveParticlesToTarget` ведёт каждую частицу системы к объекту и вызывает `Interact()` **для каждой долетевшей частицы**.

1. Добавьте компонент рядом с `ParticleSystem` и заполните поле **System**. С пустым полем он выдаст `NullReferenceException` при включении.
2. **Elapsed Move Time** — какую долю жизни частица летит сама, прежде чем повернуть к цели (0–1).
3. **Elapsed End Time** — на сколько **секунд** раньше конца жизни она долетит.
4. В треке выберите `Context` = `MoveParticlesToTarget`, узел `PlayParticleToTarget`.
5. `Duration` узла сделайте не меньше, чем проживёт последняя частица. Иначе система остановится раньше, часть частиц исчезнет и не вызовет `Interact()`.

Частица запоминает место цели, когда поворачивает к ней. Если цель потом сдвинется, частица прилетит в старую точку. Цель без `ITargetInteract` допустима: частицы просто долетят.

Без трека компонент тоже работает: вызовите `SetTarget(target)` и запустите `System`.

## Свой узел на DOTween

Наследуйте `TweenAnimation<T>` и верните твин из `GenerateTween()`:

```csharp
using System;
using System.ComponentModel;
using DG.Tweening;
using PlayableNodes;
using PlayableNodes.Values;
using UnityEngine;
using UnityEngine.UI;

[Serializable]
[Category("UI")]
[Description("Tweens fillAmount of an Image")]
public sealed class FillImage : TweenAnimation<Image>, IChangeEndValue<float>
{
    [SerializeField] private ToFromValue<float> _from = ToFromValue<float>.Dynamic;
    [SerializeField] private ToFromValue<float> _to = new(1f);

    protected override Tween GenerateTween() =>
        Target
            .DOFillAmount(_to, Duration)
            .ChangeValuesFloat(_to, _from);

    public void ChangeEndValue(float value) => _to = new ToFromValue<float>(value);
}
```

- `Delay`, `Ease` и запуск добавляет базовый класс. В `GenerateTween()` их не задавайте.
- Твин должен быть конечным: без `SetLoops(-1)`.
- `OnComplete` твина не вызывается при отмене, не полагайтесь на него для очистки.
- `ChangeValues…` применяет начало сразу, `ChangeValuesVectorOnStart` — после `Delay`.
- Сборке с узлом нужны ссылки на `PlayableNodes.Core.Runtime`, `PlayableNodes.Runtime`, `UniTask` и `DOTween.Modules`.

Общие требования к классу узла и пример без DOTween — в README пакета Core.

## Что происходит при отмене

| Узел в момент отмены | Результат | Исключение в `await` |
|---|---|---|
| наследники `TweenAnimation` | сразу конечное состояние, даже если шла задержка | нет |
| `MoveToTargetTransform`, `MoveToTargetConstraintTransform`, `MoveConstraintTransform` в движении | сразу конечная точка | `OperationCanceledException` |
| `SetTriggerAnimator`, `SetBoolAnimator`, `AddForceRigidbody`, `AddRandomForceRigidbody` во время ожидания | действие уже выполнено | `OperationCanceledException` |
| `PlayParticleSystem`, `PlayParticleToTarget` | система останавливается, частицы исчезают (у зацикленной — нет) | нет |
| `PlayAnimation` | клип останавливается, последний кадр не применяется | нет |
| любой наследник `TargetAnimation`, который ждёт `Delay` | не выполнится | нет |

При отмене `Interact()` **не вызывается**, а материал **не возвращается** к исходному.

Исключение: если токен отменён ещё до `PlayAsync`, узлы полёта сразу поставят объект в цель и **вызовут** `Interact()` (`MoveToTargetTransform` и `MoveToTargetConstraintTransform` — только без `Delay`). Проверяйте токен перед запуском.

## Частые ошибки

| Симптом | Причина |
|---|---|
| ошибка компиляции про `AwaitForComplete` или `TweenCancelBehaviour` | нет `UNITASK_DOTWEEN_SUPPORT` для текущей платформы |
| сборка `DOTween.Modules` не найдена | в DOTween Utility Panel не нажата **Create ASMDEF** |
| объект прыгает в (0, 0, 0) | у `MoveTransform` начало `Direct` с нулём |
| `NullReferenceException` или `UnassignedReferenceException` при запуске полёта | не задана цель |
| счётчик подпрыгнул дважды | включён **Interact Target** и добавлен узел `InteractTarget` |
| счётчик не отреагировал | на самом объекте цели нет `ITargetInteract` или полёт отменён |
| объект уходит на Z = 0 | `MoveToTarget2DBezierTransform` строит путь с мировым Z = 0. Если объекты лежат на другой глубине, берите `MoveToTarget3DBezierTransform` |
| `MoveToTarget3DBezierTransform` возвращается в ту же точку | выбрано `Local`, а у объекта нет родителя. Выберите `Global` |
| `LookAtTargetTransform` и `MoveRelativeTransform` не реагируют на **Move Space** | это поле у них не используется |

**Узлы материалов.** В поле **Material** укажите материал, копию которого узел поставит на объект на время анимации. Для узлов `Image` и `AnimateRendererMaterialVectorVariable` оно обязательно. У двух других узлов `Renderer` его можно не заполнять, тогда меняется копия текущего материала.

- Узлы `Image` записывают начальное значение в **текущий** материал объекта ещё до замены. Если это ассет, он изменится прямо в проекте. Дайте объекту отдельный материал.
- `AnimateRendererMaterialFloatVariable` и `AnimateRendererMaterialVectorVariable` возвращают не исходный материал, а его копию, и в ней уже записано начальное значение. Если общий материал важен для батчинга, верните `sharedMaterial` сами. `AnimateRendererMaterialFloatCurve` возвращает исходный.
- Без **Reset Material On Complete** копия остаётся на объекте, удалить её должен ваш код.

## Вспомогательные методы

Их можно вызывать и в обычных твинах.

| Метод | Что делает |
|---|---|
| `tween.SetEase(easing)` | применяет `Easing` из инспектора |
| `transform.DOFollowTarget(target, duration)` | полёт к движущейся цели |
| `transform.DOMoveConstraint(from, to, x, y, z, duration)` | движение с отдельным ease для каждой оси |
| `transform.DOEvaluateScaleByCurve(curve, duration)` | масштаб по кривой |
| `tween.DOInteractWhenComplete(target, active)` | вызывает `Interact()` в конце твина. Заменяет его `OnComplete` |
| `gameObject.DOSetActive(value)` | включает или выключает объект с анимацией масштаба. Вернёт `null`, если состояние уже такое |
| `animation.PlayOrPreviewAsync(name, token)` | играет legacy-клип и ждёт конца |
| `particleSystem.PlayAsync(duration)`, `StopAsync(duration)` | запуск и остановка частиц с ожиданием |
| `text.DOMaxVisibleCharacters(endValue, duration)` | печать текста |
| `text.SetSmoothValue(from, to, duration)` | плавная смена числа в тексте: `int`, `long`, `float` |

```csharp
using DG.Tweening;
using TMPro;
using UnityEngine;

public sealed class ScoreLabel : MonoBehaviour
{
    [SerializeField] private TMP_Text _label;

    public void Show(int from, int to)
    {
        _label
            .SetSmoothValue(from, to, 0.5f)
            .SetLink(gameObject);
    }
}
```
