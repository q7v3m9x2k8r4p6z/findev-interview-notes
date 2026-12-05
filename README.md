# Техническое собеседование в FinDev по Angular и JavaScript

**Следите за обновлениями репозитория.** В ближайшие дни здесь появятся материалы второго этапа технического собеседования на английском языке.

**Предложения кандидатам** — от €7 000 до €10 000.

Сначала разберите ошибки в Angular-компоненте, затем решите две задачи на JavaScript. В устной части объясните, как Angular запускает Change Detection.

## Тестовое задание FinDev

Задание **Realtime Fintech Dashboard** предлагает сделать Angular-дашборд и симулятор рыночных данных на WebAssembly в Web Worker. Файл взят из публичного репозитория `testproject366/New-project-1`, самого свежего подтверждённого решения в подборке. [Скачать файл задания](market-maker-assignment.md) · [Источник на GitHub](https://github.com/testproject366/New-project-1/blob/a9b19485771394d2f9ce45d1b891bd44346e0bf7/.claude/tasks/main_task.md)

### Пять сильных решений

Подборка по результатам сравнения реализаций, автоматических тестов и поведения демо.

1. Нагрузочный тест сверяет результаты реального Worker с Wasm по всем 50 инструментам. [andreyp757/findev-test](https://github.com/andreyp757/findev-test)
2. Worker агрегирует данные из типизированного массива поверх памяти Wasm. Эталонный поток проверяется в Rust и на собранном Wasm. [ppdevart-a11y/realtime-market-dashboard](https://github.com/ppdevart-a11y/realtime-market-dashboard)
3. Пакетная агрегация сохраняет точность расчётов. Интеграционный тест проверяет, что каждая сделка учитывается при пропуске кадров интерфейса. [Romanakiko/Fintech-dashboard](https://github.com/Romanakiko/Fintech-dashboard)
4. Браузерные тесты проверяют доступность через axe и навигацию с клавиатуры. [ramon4uk/market-live](https://github.com/ramon4uk/market-live)
5. Публикация данных для интерфейса ограничена десятью обновлениями в секунду, а в расчёты попадает каждая сделка. [AnzhelikaDavidyan/realtime-fintech-dashboard](https://github.com/AnzhelikaDavidyan/realtime-fintech-dashboard)

## Отладка списка в Angular

Перед вами экран поиска и удаления пользователей. Воспроизведите каждый симптом, укажите его причину и предложите исправление.

- Счётчик пользователей продолжает обновляться после перехода на другой экран.
- Если удаление завершается ошибкой, индикатор загрузки остаётся на экране.
- Клик по кнопке удаления одновременно выбирает строку.
- При быстром наборе текста результаты предыдущего поиска иногда перезаписывают новые.
- Если удалённая запись уже отсутствует в списке, после успешного ответа исчезает последняя строка.

### `directory.component.ts`

```ts
import { Component, inject, type OnInit } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { firstValueFrom } from 'rxjs';
import { DirectoryApi, type DirectoryEntry } from './directory-api';

@Component({
  selector: 'app-directory',
  imports: [FormsModule],
  templateUrl: './directory.component.html',
})
export class DirectoryComponent implements OnInit {
  private readonly directory = inject(DirectoryApi);

  protected term = '';
  protected entries: DirectoryEntry[] = [];
  protected current: DirectoryEntry | null = null;
  protected online = 0;
  protected removing = false;

  ngOnInit(): void {
    void this.search(this.term);
    this.directory.onlineCount().subscribe((value) => {
      this.online = value;
    });
  }

  protected async search(term: string): Promise<void> {
    const matches = await firstValueFrom(this.directory.search(term));
    this.entries = matches;
  }

  protected choose(entry: DirectoryEntry): void {
    this.current = entry;
  }

  protected remove(id: number): void {
    this.removing = true;
    this.directory.remove(id).subscribe({
      next: () => {
        const index = this.entries.findIndex((entry) => entry.id === id);
        const before = this.entries.slice(0, index);
        const after = this.entries.slice(index).slice(1);
        this.entries = [...before, ...after];
        this.removing = false;
      },
      error: (error: unknown) => console.error(error),
    });
  }
}
```

### `directory.component.html`

```html
<label for="directory-search">Поиск по имени</label>
<input id="directory-search" [(ngModel)]="term" (ngModelChange)="search($event)" />

<p>Сейчас онлайн: {{ online }}</p>

@if (removing) {
  <p role="status">Удаляем запись…</p>
}

<ul>
  @for (entry of entries; track entry.id) {
    <li [class.selected]="current === entry" (click)="choose(entry)">
      {{ entry.name }}
      <button type="button" (click)="remove(entry.id)">Удалить</button>
    </li>
  }
</ul>
```

### `directory-api.ts`

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Injectable } from '@angular/core';
import { type Observable, switchMap, timer } from 'rxjs';

export interface DirectoryEntry {
  readonly id: number;
  readonly name: string;
}

@Injectable({ providedIn: 'root' })
export class DirectoryApi {
  private readonly http = inject(HttpClient);

  search(term: string): Observable<DirectoryEntry[]> {
    return this.http.get<DirectoryEntry[]>('/api/directory', { params: { q: term } });
  }

  remove(id: number): Observable<void> {
    return this.http.delete<void>(`/api/directory/${id}`);
  }

  onlineCount(): Observable<number> {
    return timer(0, 1000).pipe(
      switchMap(() => this.http.get<number>('/api/directory/online')),
    );
  }
}
```

<details>
<summary>Разбор пяти ошибок</summary>

1. Подписка на периодический опрос живёт дольше компонента. Привяжите её к уничтожению компонента через `takeUntilDestroyed` с `DestroyRef`, если подписываетесь в `ngOnInit`. Альтернатива — явная отписка в `ngOnDestroy`. [Angular: `takeUntilDestroyed`](https://angular.dev/api/core/rxjs-interop/takeUntilDestroyed)
2. Флаг `removing` сбрасывается только в `next`. Перенесите сброс в `finalize`, чтобы учесть завершение, ошибку и отписку. Обработку ошибки оставьте в `error`. [RxJS: `finalize`](https://rxjs.dev/api/operators/finalize)
3. Событие `click` всплывает от кнопки к строке. Передайте `$event` и вызовите `event.stopPropagation()` до отправки запроса.
4. Каждый вызов `search` независимо записывает результат. Объедините изменения текста в один поток и используйте `switchMap`, чтобы при новом запросе отписаться от предыдущего. `debounceTime` поможет сократить число запросов при наборе.
5. Если `findIndex()` вернул `-1`, `slice(0, -1)` отбрасывает последнюю строку, а `slice(-1).slice(1)` возвращает пустой массив. Проверьте индекс до изменения списка. Это воспроизводится, например, если два запроса на удаление одной записи завершились успешно.

</details>

## Задачи на JavaScript

### Сумма цепочки вызовов

Напишите `sum`, которая принимает по одному числу за вызов и позволяет продолжать цепочку. Свойство `.count` должно хранить накопленный результат. Дополнительное условие — унарный `+` должен возвращать ту же сумму.

```js
sum(7)(-2)(4).count; // 9
+sum(7)(-2)(4); // 9
```

<details>
<summary>Решение</summary>

```js
function sum(subtotal) {
  const next = (number) => sum(subtotal + number);
  next.count = subtotal;
  next.valueOf = () => subtotal;
  return next;
}
```

Каждый вызов создаёт функцию, которая замыкает текущую сумму. Унарный `+` приводит значение к числу. Для объекта без собственного преобразования через `Symbol.toPrimitive` обычное преобразование с числовой подсказкой сначала пробует `valueOf()`, затем `toString()`. [ECMAScript: унарный `+`](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-unary-plus-operator), [преобразование в примитив](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-ordinarytoprimitive)

</details>

### Подпоследовательности строки

Дана строка длины `n`, где `0 < n < 200`. Выведите все строки, которые можно получить, удалив хотя бы один символ и оставив хотя бы один. Порядок оставшихся символов сохраняется. Печатать результаты можно в любом порядке.

Для `wxyz` получится 14 вариантов.

```text
w, x, y, z, wx, wy, wz, xy, xz, yz, wxy, wxz, wyz, xyz
```

<details>
<summary>Решение</summary>

Идём слева направо. Для каждого символа пробуем два варианта — взять его или пропустить. Когда символы закончились, печатаем результат, если в нём осталась часть исходной строки.

```js
function printSubsequences(text) {
  const chars = [...text];

  function visit(index, selected) {
    if (index === chars.length) {
      if (selected && selected !== text) {
        console.log(selected);
      }
      return;
    }

    visit(index + 1, selected + chars[index]);
    visit(index + 1, selected);
  }

  visit(0, '');
}
```

На каждом из `n` шагов два варианта, поэтому перебор даёт `2^n` комбинаций. С учётом печати строк длиной до `n` время работы составляет `O(n × 2^n)`. Если символы повторяются, в выводе могут быть одинаковые строки.

</details>

## Дополнительные вопросы по JavaScript

### Как читается свойство по цепочке прототипов?

У обычного объекта `[[Prototype]]` указывает на другой объект либо равен `null`. При чтении свойства поиск начинается с самого объекта и идёт по цепочке до первого совпадения. `Object.hasOwn(obj, key)` проверяет только собственное свойство, а `key in obj` учитывает всю цепочку. [ECMAScript: поиск свойства](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-ordinaryget)

### Чем `Object.getPrototypeOf(Fn)` отличается от `Fn.prototype`?

- `Object.getPrototypeOf(Fn)` показывает внутренний прототип самой функции. У функции, объявленной через `function`, это обычно `Function.prototype`, откуда доступны `call`, `apply` и `bind`.
- `Fn.prototype` — собственное свойство обычной функции-конструктора. Если оно хранит объект, `new Fn()` использует этот объект как прототип нового экземпляра. [ECMAScript: функции-конструкторы](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-ordinarycreatefromconstructor), [`Function.prototype`](https://tc39.es/ecma262/multipage/fundamental-objects.html#sec-function.prototype)

```js
function Counter(initial) {
  this.value = initial;
}

Counter.prototype.read = function () {
  return this.value;
};

const counter = new Counter(12);
Object.getPrototypeOf(Counter) === Function.prototype; // true
Object.getPrototypeOf(counter) === Counter.prototype; // true
Object.hasOwn(counter, 'read'); // false
counter.read(); // 12
```

Метод `read` найден в прототипе, а вызов `counter.read()` передаёт `counter` как `this`. Обычный вызов функции использует внутренний метод `[[Call]]`, вызов через `new` — `[[Construct]]`. В задаче с суммой функция одновременно вызывается и хранит собственные свойства `count` и `valueOf`. [ECMAScript: вызов функции](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-evaluatecall), [внутренние методы функций](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-ecmascript-function-objects), [преобразование в примитив](https://tc39.es/ecma262/multipage/abstract-operations.html#sec-toprimitive)

## Устная часть

Выберите вопрос про Change Detection с Zone.js или в zoneless-приложении. Теорию нужно знать уверенно и уметь объяснить своими словами, без написания кода.

### Как Angular запускает Change Detection с Zone.js?

Zone.js сохраняет контекст через асинхронные границы. Он оборачивает поддерживаемые API, например таймеры, регистрацию обработчиков событий и `Promise.then()`, чтобы колбэки выполнялись в зоне регистрации. Zone.js различает `macroTask`, `microTask` и `eventTask`. Angular получает сведения о работе в своей зоне через `NgZone`. [Исходники Zone.js](https://github.com/angular/angular/blob/main/packages/zone.js/lib/zone-impl.ts)

1. При входе в зону Angular `NgZone` помечает её как нестабильную. Хук `onHasTask` сообщает, остались ли отслеживаемые микрозадачи.
2. Когда вложенность вызовов возвращается к нулю, микрозадач больше нет и зона была нестабильной, `NgZone` посылает `onMicrotaskEmpty`. При пустой очереди это может произойти сразу по выходе из синхронного обработчика. Ожидающий таймер при этом может оставаться активным. [Angular: `NgZone`](https://angular.dev/api/core/NgZone), [условие в исходниках](https://github.com/angular/angular/blob/main/packages/core/src/zone/ng_zone.ts)
3. В зональном режиме планировщик подписан на `onMicrotaskEmpty` и запускает проверку через `ApplicationRef`. Angular проверяет привязки в затронутых представлениях и обновляет DOM. Чистое поддерево с `OnPush` может быть пропущено. [Планировщик Angular](https://github.com/angular/angular/blob/main/packages/core/src/change_detection/scheduling/ng_zone_scheduling.ts), [правила `OnPush`](https://angular.dev/best-practices/skipping-subtrees)

Коалесинг событий или вызовов `NgZone.run()` позволяет объединить несколько уведомлений в один проход. `runOutsideAngular()` переводит работу в родительскую зону, а `run()` возвращает её в зону Angular. [Angular: `NgZone`](https://angular.dev/api/core/NgZone), [настройки зонального режима](https://angular.dev/api/core/provideZoneChangeDetection)

#### Зачем ждать завершения микрозадач?

Если обработчик сначала меняет значение, а затем микрозадача меняет его ещё раз, проход после очереди увидит итоговое значение в проверяемом представлении. Так Angular может применить итог цепочки изменений за одну проверку. Если сама проверка создаст микрозадачи, `onMicrotaskEmpty` может сработать повторно в том же обороте цикла. [Angular: `NgZone`](https://angular.dev/api/core/NgZone)

### Что запускает Change Detection в zoneless-приложении?

Angular планирует проверку после уведомления об изменении. Уведомление может дать обработчик события в шаблоне, запись в сигнал, который читает шаблон, вызов `ComponentRef.setInput()` или `ChangeDetectorRef.markForCheck()`. `AsyncPipe` вызывает `markForCheck()` при поступлении асинхронного значения. [Angular: zoneless](https://angular.dev/guide/zoneless)

Планировщик помечает представления для проверки или обхода и может обработать несколько уведомлений за один проход. Во время прохода Angular проверяет нужные привязки, применяет обновления к DOM и может пропустить чистые поддеревья с `OnPush`. [Планировщик Angular](https://github.com/angular/angular/blob/main/packages/core/src/change_detection/scheduling/zoneless_scheduling_impl.ts), [правила `OnPush`](https://angular.dev/best-practices/skipping-subtrees)

Из обработчика таймера можно вызвать `count.set(1)`, если шаблон читает `count()`. Таймер, который записывает значение в обычное поле, может после записи вызвать `markForCheck()`. [Angular: zoneless](https://angular.dev/guide/zoneless)

### Как event loop браузера связан с микрозадачами и отрисовкой?

1. Цикл выбирает готовую задачу. Например, обработчик клика выполняется синхронно в стеке, а колбэк `setTimeout(..., 0)` получает отдельную задачу. [HTML Standard: цикл событий](https://html.spec.whatwg.org/multipage/webappapis.html#event-loop-processing-model), [таймеры](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#timers)
2. `queueMicrotask()` добавляет микрозадачу сразу. `then()` у выполненного Promise ставит реакцию в очередь при вызове. У ожидающего Promise это происходит после его выполнения или отклонения. Функция, переданная в `new Promise(executor)`, вызывается синхронно. [HTML Standard: очередь микрозадач](https://html.spec.whatwg.org/multipage/timers-and-user-prompts.html#microtask-queuing), [ECMAScript: конструктор Promise](https://tc39.es/ecma262/multipage/control-abstraction-objects.html#sec-promise-executor)
3. После задачи выполняется microtask checkpoint. Браузер обрабатывает очередь в порядке добавления, включая микрозадачи, поставленные другими микрозадачами. Контрольная точка также возможна при выходе из скрипта, если стек контекстов JavaScript пуст. [HTML Standard: microtask checkpoint](https://html.spec.whatwg.org/multipage/webappapis.html#perform-a-microtask-checkpoint), [завершение скрипта](https://html.spec.whatwg.org/multipage/webappapis.html#clean-up-after-running-script)

При возможности обновить кадр браузер ставит задачу отрисовки. В ходе обновления выполняются колбэки `requestAnimationFrame`, затем браузер при необходимости рассчитывает стили и расположение элементов и выводит кадр. Между кадрами может выполниться несколько задач. Цепочка микрозадач, которая постоянно пополняет очередь, откладывает следующее обновление. Изменения DOM, внесённые Angular, становятся видны при выводе кадра. [HTML Standard: обновление отрисовки](https://html.spec.whatwg.org/multipage/webappapis.html#update-the-rendering)

#### Проверьте себя

```js
console.log('A');

setTimeout(() => {
  console.log('F');
  queueMicrotask(() => console.log('G'));
}, 0);

Promise.resolve().then(() => {
  console.log('C');
  queueMicrotask(() => console.log('E'));
});

queueMicrotask(() => console.log('D'));
console.log('B');
```

Порядок вывода — `A → B → C → D → E → F → G`.
