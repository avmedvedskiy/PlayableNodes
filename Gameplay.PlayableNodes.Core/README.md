# Gameplay.PlayableNodes.Core

Основа PlayableNodes: компоненты, которые проигрывают анимации, собранные в инспекторе. Из кода такая анимация запускается одной строкой, а её цель можно подменить во время игры.

В этом пакете **нет готовых анимаций**. Они лежат в [Gameplay.PlayableNodes.Tween](https://github.com/avmedvedskiy/PlayableNodes/blob/main/Gameplay.PlayableNodes.Tween/README.md), а здесь — запуск, пины, взаимодействие с целью и базовый класс для своих узлов.

- [Когда использовать](#когда-использовать)
- [Установка](#установка)
- [Быстрый старт](#быстрый-старт)
- [Как устроен трек](#как-устроен-трек)
- [Проигрыватели](#проигрыватели)
- [Запуск, ожидание, остановка](#запуск-ожидание-остановка)
- [Выключение и уничтожение объекта](#выключение-и-уничтожение-объекта)
- [Начальное и конечное значение](#начальное-и-конечное-значение)
- [Пины](#пины)
- [Взаимодействие с целью](#взаимодействие-с-целью)
- [Свой узел](#свой-узел)
- [Сохранение треков в ассет](#сохранение-треков-в-ассет)
- [Предпросмотр в редакторе](#предпросмотр-в-редакторе)
- [Частые ошибки](#частые-ошибки)

## Когда использовать

**Пакет не заменяет DOTween.** Для простого одноразового движения подходит обычный твин в коде, и переписывать его на узлы не нужно.

Узлы нужны, когда анимация:

- настраивается в инспекторе, без правки кода;
- состоит из нескольких частей с разными задержками;
- используется повторно на разных префабах;
- получает цель во время игры: например, иконка летит к счётчику, который заранее неизвестен.

В одном проекте можно использовать оба способа.

## Установка

Unity **2022.3** или новее.

`package.json` не объявляет зависимостей, поэтому Unity их сама не поставит. Нужны все:

| Что | Зачем |
|---|---|
| [UniTask](https://github.com/Cysharp/UniTask) 2.4.0+ | запуск и ожидание, `UniTask.WaitForSeconds` |
| `com.avmedvedskiy.managedreference` 1.3.0 | выбор узла в инспекторе |
| DOTween | предпросмотр в редакторе. Без него сборка `PlayableNodes.Core.Editor` не компилируется, даже если пакет Tween не нужен |
| `com.unity.ugui` | предпросмотр |

`Packages/manifest.json`:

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
    "com.avmedvedskiy.playblenodes.core": "1.1.3"
  }
}
```

В id пакета действительно написано `playblenodes`, это не опечатка в документации.

Сборки:

| Сборка | Ссылки в asmdef |
|---|---|
| `PlayableNodes.Core.Runtime` | `UniTask`, `ManagedReference.Runtime` |
| `PlayableNodes.Core.Editor` | `PlayableNodes.Core.Runtime`, `UniTask`, `UniTask.Linq`, `ManagedReference.Editor`. Ещё использует `DOTweenEditor.dll`, в asmdef он не записан |

Дополнительных define этому пакету не нужно. Для пакета Tween нужен `UNITASK_DOTWEEN_SUPPORT`, см. его README.

## Быстрый старт

Пример использует узлы пакета Tween.

1. Добавьте на префаб компонент `TrackPlayerCollection`.
2. Нажмите **+ Add New Track** и назовите трек `Show`.
3. Раскройте трек и нажмите **+ Add New Track Node**.
4. Перетащите в появившееся поле объект, который нужно анимировать. Откроется меню «компонент / узел». Выберите, например, `CanvasGroup/FadeCanvasGroup`.
5. Настройте узел: `From` = 0, `To` = 1, `Duration` = 0.3, `Ease` = `Linear`.
6. Нажмите **Preview** рядом с именем трека и посмотрите результат.
7. Запустите трек из кода:

```csharp
using System.Threading;
using Cysharp.Threading.Tasks;
using PlayableNodes;
using UnityEngine;

public sealed class InfoPanel : MonoBehaviour
{
    [SerializeField] private TrackPlayerCollection _tracks;

    private CancellationTokenSource _playing;

    public UniTask<bool> ShowAsync() => PlayAsync("Show");
    public UniTask<bool> HideAsync() => PlayAsync("Hide");

    public void Stop()
    {
        _playing?.Cancel();
        _playing?.Dispose();
        _playing = null;
    }

    // true — трек доигран, false — его остановили или объект уничтожен
    private async UniTask<bool> PlayAsync(string trackName)
    {
        Stop();
        _playing = CancellationTokenSource.CreateLinkedTokenSource(destroyCancellationToken);
        var token = _playing.Token;

        await _tracks.PlayAsync(trackName, token)
            .AttachExternalCancellation(token)
            .SuppressCancellationThrow();

        return !token.IsCancellationRequested;
    }
}
```

Зачем здесь каждая строка, объясняет раздел [«Запуск, ожидание, остановка»](#запуск-ожидание-остановка).

## Как устроен трек

- **Трек** (`Track`) — анимация с именем: «Show», «Hide», «Fly».
- **`TrackNode`** — часть трека: один объект (`Context`) и список узлов для него.
- **Узел** (`IAnimation`) — одно действие: сдвинуть, изменить прозрачность, выключить объект.

У каждого узла есть `Duration` (длительность, по умолчанию 0.33 с), `Delay` (задержка перед стартом), галочка включения и пин.

**Всё внутри трека стартует одновременно**: и все `TrackNode`, и все их узлы. Порядок в списке ничего не значит. Чтобы одно шло после другого:

- поставьте второму узлу `Delay`, равный длительности первого;
- или сделайте два трека и вызовите их по очереди из кода.

Трек закончен, когда закончился самый долгий узел, с учётом его `Delay`.

Выключить можно трек, `TrackNode` или отдельный узел. `TrackNode` без объекта в `Context` молча пропускается.

## Проигрыватели

| Компонент | Когда брать |
|---|---|
| `TrackPlayerCollection` | обычный выбор: несколько треков, запуск по имени |
| `TrackPlayer` | ровно один трек. Имя в `PlayAsync` не проверяется, можно передать `null`. Выключенный трек он тоже проигрывает |
| `RetargetTrackPlayerCollection` | треки берутся из ассета `TrackClip`, а объекты назначаются на компоненте. Экспериментальный, см. [ограничения](#сохранение-треков-в-ассет) |

Все три реализуют `ITracksPlayer`:

```csharp
public interface ITracksPlayer
{
    IReadOnlyList<Track> Tracks { get; }
    bool IsPlaying { get; }
    UniTask PlayAsync(string trackName, CancellationToken cancellationToken = default);
}
```

`TrackPlayerCollection` играет первый **включённый** трек с таким именем. Если его нет, пишет в лог `Not found track name …` и сразу завершается без исключения.

## Запуск, ожидание, остановка

`PlayAsync` запускает трек, а `await` ждёт его конца. Методов `Stop` и `Pause` нет: остановить трек можно только через `CancellationToken`. Трек без токена не остановить.

**Отмена не возвращает объект в начало.** Каждый узел завершается по-своему:

| Узел в момент отмены | Что будет |
|---|---|
| наследник `TweenAnimation`: играет или ждёт `Delay` | сразу встаёт в конечное состояние |
| наследник `TargetAnimation`: ждёт `Delay` | не выполнится совсем |
| наследник `TargetAnimation`: играет | зависит от узла, см. README пакета Tween |

Поэтому после отмены часть объектов может быть в конечном состоянии, а отложенное «выключить объект» — не выполниться. Если важно итоговое состояние, задайте его в коде сами.

**`await` после отмены завершается по-разному.** С одними узлами он закончится обычным образом, с другими выбросит `OperationCanceledException`. Поэтому всегда:

- добавляйте `SuppressCancellationThrow()` или ловите исключение;
- после `await` проверяйте `token.IsCancellationRequested`.

**Повторный запуск не останавливает предыдущий.** Два запуска одного трека идут вместе и мешают друг другу. Перед новым запуском отмените старый, как в быстром старте.

**`IsPlaying` не подходит для проверки «трек свободен»:**

- при двух запусках он станет `false`, когда закончится первый;
- если трек завершился исключением, в том числе `OperationCanceledException`, он останется `true`.

**Ошибка в одном узле** приходит в `await` сразу, а остальные узлы продолжают играть.

**Время.** Задержки и твины идут по `Time.timeScale`. При `timeScale = 0` трек стоит, и `await` ждёт.

## Выключение и уничтожение объекта

**Объект выключен** (`SetActive(false)`). Трек продолжает играть: твины и задержки не зависят от того, включён ли объект. Запустить трек на выключенном объекте тоже можно. Если трек должен остановиться вместе с объектом, отмените токен в `OnDisable`.

**Объект уничтожен, токен не передан.** Твин на уничтоженном объекте DOTween удаляет с предупреждением в логе (при включённом Safe Mode, это его настройка по умолчанию). Окончания он при этом не сообщает, поэтому **`await` не завершится никогда**. То же случится, если удалить твин вручную: `DOKill`, `DOTween.KillAll`.

Чтобы код не зависал:

- передавайте `destroyCancellationToken` или связанный с ним токен;
- добавляйте `AttachExternalCancellation(token)`. Без него отмена не поможет, если твин к этому моменту уже удалён;
- если от трека зависит ход игры, ограничьте ожидание по времени.

## Начальное и конечное значение

Многие узлы хранят значения в `ToFromValue<T>`. В инспекторе у него два режима:

- **Direct** — значение из инспектора;
- **Dynamic** — текущее значение объекта.

Начало `Dynamic` и конец `Direct` означает «от того, что есть сейчас, до заданного».

У части узлов начало по умолчанию — `Direct` с нулём. Например, объект с `MoveTransform` при старте прыгнет в точку (0, 0, 0). Проверяйте `From` у каждого нового узла.

## Пины

**Пин** — номер узла от 0 до 10, который выбирают в инспекторе рядом с его именем. По пину код находит узлы и меняет их перед запуском.

```csharp
using System.Threading;
using Cysharp.Threading.Tasks;
using PlayableNodes;
using PlayableNodes.Extensions;
using UnityEngine;

public sealed class FlyingIcon : MonoBehaviour
{
    private const string FLY_TRACK = "Fly";
    private const int TARGET_PIN = 1;

    [SerializeField] private TrackPlayerCollection _tracks;

    public UniTask FlyAsync(Transform target, CancellationToken cancellationToken)
    {
        _tracks.ChangeEndValueByPin(TARGET_PIN, target);
        return _tracks.PlayAsync(FLY_TRACK, cancellationToken);
    }
}
```

Методы лежат в `PlayableNodes.Extensions` и работают с любым `ITracksPlayer`:

| Метод | Что делает |
|---|---|
| `ChangeEndValueByPin<T>(pin, value)` | меняет конечное значение узла. Работает только с узлами, которые реализуют `IChangeEndValue<T>` |
| `ChangeTargetByPin(pin, value)` | меняет объект (`Context`) у всего `TrackNode`, в котором есть узел с этим пином |
| `EnableAnimationByPin(pin, value)` | включает или выключает узлы |

Какие узлы поддерживают `ChangeEndValueByPin` и с каким типом, указано в таблицах README пакета Tween.

Правила:

- **0 — пин по умолчанию у всех узлов.** Для подмены берите 1–10, иначе изменятся все узлы без пина.
- **Пин ищется во всех треках компонента**, а не только в том, который вы запустите.
- **Тип должен совпадать.** `ChangeEndValueByPin(1, 2)` не изменит узел с `float`: нужно `2f`. Вместо `GameObject` передавайте его `transform`. Если ничего не подошло, сообщения не будет.
- **Выключенные узлы `ChangeEndValueByPin` пропускает.** Сначала `EnableAnimationByPin(pin, true)`, потом подмена.
- **Меняйте до `PlayAsync`.** Большинство узлов читает значение в момент запуска, даже если у них есть `Delay`.
- **Значение остаётся после трека.** У объекта из пула будет старая цель, задавайте её перед каждым запуском.
- `ChangeTargetByPin` не проверяет тип. Если компонент не подходит узлу, ошибка `Mismatch type` придёт из `PlayAsync`.
- Начальное значение по пину не меняется. Поставьте объект в нужное место до запуска и выберите в `From` режим `Dynamic`.

## Взаимодействие с целью

Когда анимация добралась до цели, цель может отреагировать: подпрыгнуть, обновить число, проиграть звук. Для этого на ней должен быть компонент с интерфейсом `ITargetInteract`:

```csharp
public interface ITargetInteract
{
    event UnityAction OnInteract;
    void Interact();
}
```

| Компонент | Что делает в `Interact()` |
|---|---|
| `BaseTargetInteract` | вызывает `UnityEvent` из инспектора и событие `OnInteract` |
| `TrackTargetInteract` | то же, а затем запускает трек из `TrackPlayerCollection`. Имя трека по умолчанию — `Interact` |

Реакции на DOTween (`PunchTargetInteract` и другие) и узлы, которые вызывают `Interact()`, находятся в пакете Tween.

```csharp
using PlayableNodes;
using UnityEngine;

public sealed class CounterView : MonoBehaviour
{
    [SerializeField] private BaseTargetInteract _interact;

    private void OnEnable() => _interact.OnInteract += Refresh;
    private void OnDisable() => _interact.OnInteract -= Refresh;

    private void Refresh() => Debug.Log("The icon has arrived");
}
```

- Компонент ищется **на том же объекте**, который задан целью. На родителях и детях он не ищется.
- Если таких компонентов на объекте несколько, сработает только один.
- `TrackTargetInteract` запускает трек без токена и не ждёт предыдущий. Для частых попаданий лучше `PunchTargetInteract`.
- Свою реакцию удобно сделать наследником `BaseTargetInteract` с переопределённым `Interact()`.

## Свой узел

Узел без DOTween наследуется от `TargetAnimation<T>`, где `T` — тип объекта, с которым он работает:

```csharp
using System;
using System.ComponentModel;
using System.Threading;
using Cysharp.Threading.Tasks;
using PlayableNodes;
using UnityEngine;

[Serializable]
[Category("Audio")]
[Description("Plays an AudioClip once and waits for Duration")]
public sealed class PlayAudioClip : TargetAnimation<AudioSource>, IChangeEndValue<AudioClip>
{
    [SerializeField] private AudioClip _clip;

    protected override async UniTask Play(CancellationToken cancellationToken)
    {
        Target.PlayOneShot(_clip);
        await UniTask
            .WaitForSeconds(Duration, cancellationToken: cancellationToken)
            .SuppressCancellationThrow();
    }

    public void ChangeEndValue(AudioClip value) => _clip = value;
}
```

Чтобы узел появился в меню, класс должен быть:

- `public`, не абстрактный, с атрибутом `[Serializable]` и конструктором без параметров;
- наследником `TargetAnimation<T>` или `TweenAnimation<T>`. Если только реализовать `IAnimation`, узел в меню не попадёт.

Полезно знать:

- `Delay` базовый класс уже выдержал, в `Play` его ждать не нужно.
- `Duration` сам по себе ничего не делает, его должен учесть ваш `Play`.
- `Target` проверяется по типу: `Context` должен быть `T`. Исключение — `T = Transform`: подойдёт любой компонент, узел возьмёт его `transform`.
- Реализуйте `IChangeEndValue<T>`, если значение нужно менять по пину.
- `[Category]` создаёт подменю, `[Description]` — подсказку в инспекторе.
- `IDrawGizmosSelected` рисует gizmos, пока выбран объект с проигрывателем.
- Имя класса, namespace и сборка записаны в префабах. При переименовании добавьте `[MovedFrom]`, иначе узел потеряется.
- Сборке с узлом нужны ссылки на `PlayableNodes.Core.Runtime` и `UniTask`.

Узел на DOTween наследуется от `TweenAnimation<T>`, пример есть в README пакета Tween.

## Сохранение треков в ассет

Кнопка **Save Track** в инспекторе `TrackPlayerCollection` сохраняет все треки в ассет `TrackClip` вместе с путями к объектам внутри префаба. **Load Track** загружает их в другой `TrackPlayerCollection` и ищет объекты по тем же путям. Объект, которого нет, останется пустым, и его `TrackNode` будет пропущен.

Перед сохранением заполните `Context` у всех `TrackNode`: с пустым сохранение прервётся ошибкой.

`RetargetTrackPlayerCollection` не копирует треки, а играет их прямо из ассета. Перед запуском он записывает в ассет свои объекты. Отсюда ограничения:

- два таких компонента с одним `TrackClip` нельзя запускать одновременно;
- `ChangeEndValueByPin` меняет сам ассет, то есть всех, кто его использует;
- ссылки узлов на объекты сцены не поддерживаются.

Если нужны независимые копии, используйте `TrackPlayerCollection` и **Load Track**.

## Предпросмотр в редакторе

Кнопка **Preview** рядом с именем трека проигрывает его без Play Mode, **Stop** прерывает. После окончания изменения отменяются через Undo.

- Отменяются изменения только у объектов из `Context` и их детей. Всё остальное, например цель, на которой сработал `Interact`, останется изменённым.
- Предпросмотр переключает `Physics.simulationMode` в `Script` и **не возвращает обратно**. Если после него в игре перестала работать физика, верните значение в Project Settings → Physics → Simulation Mode.
- По той же причине не нажимайте Preview в Play Mode.
- В инспекторе самого ассета `TrackClip` кнопка Preview не работает и выдаёт `InvalidCastException`. Смотрите трек на компоненте.

## Частые ошибки

| Симптом | Причина |
|---|---|
| узлы сработали одновременно, а не по порядку | внутри трека всё идёт параллельно, порядок задаёт `Delay` |
| код после `await` не выполнился | объект уничтожен или твин удалён, а токена нет |
| `Not found track name` | опечатка в имени или трек выключен |
| часть трека молча не играет | пустой `Context`, выключен `TrackNode` или узел |
| `Mismatch type Target=…` | в `Context` не тот компонент. `GameObject` не подходит ни одному готовому узлу, нужен компонент |
| `ChangeEndValueByPin` ничего не меняет | не тот тип значения, узел выключен или не поддерживает подмену |
| подмена изменила лишние узлы | использован пин 0 или тот же пин стоит в другом треке |
| `NullReferenceException` в `ChangeTargetByPin` или `EnableAnimationByPin` | в списке есть пустой узел (`Null`): не выбран или его класс переименован |
| анимация дёргается | один и тот же трек запущен дважды |
