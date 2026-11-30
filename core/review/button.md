# Button

## Status

Draft / Reviewed Project Component

`Button` — текущая пересборка SDDS 2.0, повторно проверенная по Component Model, Properties Vocabulary, States Architecture, Component Rules, Accessibility Rules и Component Review Checklist.

Компонент имеет сильную базовую assembly model, но пока не готов к статусу `Final / Reference Component`: после третьего аудита остаются расхождения в vocabulary, public naming, Focused, Outline sizing, documentation completeness и accessibility.

---

## 1. Source

### Primary Source

Figma:

`🛠️ Components | SDDS 2.0`

Node:

`12:2893 — ❖ Button`

Source URL:

`https://www.figma.com/design/WaHbXMkGYevnCXElVsEkf9/🛠️-Components-|--SDDS-2.0?node-id=12-2893`

### Reviewed

- 2026-08-27 — initial audit;
- 2026-08-27 — second audit against current SDDS Knowledge;
- 2026-08-27 — third audit after designer corrections.

### Supporting Sources

- Official `Правила сборки компонента 2.0`;
- Official `Properties Vocabulary`;
- Official `States`;
- Official `Themes tokens`;
- Official `Accessibility`;
- [Component Model](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Model.md);
- [Component Rules](component-rules.md);
- [Properties Vocabulary](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Properties%20Vocabulary.md);
- [States Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/States%20Architecture.md);
- [Accessibility Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Accessibility%20Rules.md).

---

## 2. Current Figma Snapshot

```text
Configurations:             4
Sizes per configuration:    6
Public component sets:     24

Solid sets:                 6 × 70 variants
Transparent sets:           6 × 70 variants
Outline sets:               6 × 70 variants
Clear sets:                 6 × 60 variants

Final variants total:    1620
Structure assets:           12
  Auto:                      6
  Fixed:                     6 component sets

Public set descriptions:  0 / 24
```

Public Final Component properties:

```text
View
[Fixed]
[Hovered]
[Pressed]
Loading
Disabled
```

`[Focused]` в actual component sets отсутствует.

---

## 3. Changes Confirmed in Third Audit

### Completed

1. `View=Error` заменён на `View=Negative` во всех reviewed public component sets.
2. Documentation получила отдельный блок с `View` и актуальными values.
3. `SpaceBetween` добавлен в Structure Props documentation.
4. Nested text documentation приведена к actual property `✏️ Text` для `Label` и `Value`.
5. Нумерация properties sections теперь идёт последовательно: `5.1 / 5.2 / 5.3 / 5.4`.
6. Для `XL` добавлена подробная визуализация размеров и внутренних расстояний.
7. Loading по-прежнему сохраняет геометрию Button и визуально заменяет content Spinner-ом без скачка ширины.

### Partially Completed

1. `[Fixed]` вынесен из State Props в отдельный section, но category и текст ещё не финализированы.
2. `Focused` добавлен в documentation, но не добавлен в actual component API и указан без design-only brackets.
3. Sizes & Spacing начали заполняться, но полный уровень детализации есть только у `XL`; `M` показан частично, а `L / S / XS / XXS` содержат placeholders.

### Deferred by Current Agreement

- полная синхронизация token tables с actual Variable names пока не является задачей текущего этапа;
- anatomy illustration не рассматривается как blocker текущей доработки.

### Clarified as Not a Defect

- разные default values фиксированной ширины между sizes / configurations сами по себе не являются ошибкой;
- `SpaceBetween=True` не обязан быть включён в Final Component set: это capability внутреннего `Structure/Fixed`, которое должно быть описано в documentation.

---

## 4. Overview

**Definition:** основной интерактивный элемент для выполнения действий.

**Category:** `Actions & Buttons / Действия и кнопки`.

**Platforms в текущей Figma documentation:** Web / iOS / Android / TV.

**Related Components:** Counter, Avatar, LinkButton, IconButton, ButtonGroup.

Button может содержать:

- ContentBefore;
- Label;
- Counter;
- Value;
- ContentAfter.

---

## 5. Purpose

### When to Use

Текущая documentation описывает:

- ключевые действия на странице / в форме;
- авторизацию;
- начало процесса;
- подтверждение / отправку;
- критические действия;
- второстепенные действия;
- отмену / закрытие;
- сброс / очистку;
- переход между шагами процесса.

### When Not to Use

| Scenario | Alternative |
|---|---|
| Навигация / открытие страницы | LinkButton |
| Действие только иконкой | IconButton |
| Группа связанных действий | ButtonGroup |

---

## 6. Configurations

| Configuration | Visual treatment | Current documented role |
|---|---|---|
| Solid | Непрозрачный background | Ключевое действие |
| Transparent | Полупрозрачный background | Второстепенное действие |
| Outline | Transparent background + outline | Второстепенное действие в группе |
| Clear | Transparent default, surface появляется на interaction | Третичное действие |

Documentation должна явно разводить два измерения:

```text
Configuration = surface treatment / visual hierarchy
View          = semantic visual role
```

### Clear exception

Clear не содержит `View=Secondary`.

Current View documentation перечисляет `Secondary` как общее value без примечания об этом исключении. До Final необходимо либо:

- подтвердить, что отсутствие `Secondary` у Clear намеренно, и указать это в documentation;
- либо добавить пропущенную variation.

### Editorial issue

В подписи configurations всё ещё написано:

```text
1 – Solid, 2 – Transparent, 3 – Outline, 3 – Clear
```

Нужно исправить на `4 – Clear`.

---

## 7. Component Set Partitioning

Current split:

```text
Solid
  BasicButtonXL
  BasicButtonL
  BasicButtonM
  BasicButtonS
  BasicButtonXS
  BasicButtonXXS

Transparent
  same six sizes

Outline
  same six sizes

Clear
  same six sizes
```

Сам split можно сохранить: нет оснований автоматически объединять все configurations / sizes в giant set.

### Open blocker — public naming

Все четыре configurations повторяют одинаковые public set names:

```text
BasicButtonXL
BasicButtonL
BasicButtonM
BasicButtonS
BasicButtonXS
BasicButtonXXS
```

Figma Sections не входят в опубликованный component path. Поэтому assets остаются неоднозначными для library consumer.

Рекомендуемая форма после согласования naming convention:

```text
Button/Solid/M
Button/Transparent/M
Button/Outline/M
Button/Clear/M
```

или эквивалентный approved path.

### Open blocker — descriptions

Все `24 / 24` public component sets имеют пустой `description`.

Перед publication descriptions должны содержать approved полный path и краткое назначение согласно Component Rules.

Structure assets также не имеют descriptions, но приоритет — public Final Component sets.

---

## 8. Sizes and Spacing

Actual Figma values:

| Size | Height | Horizontal padding | Gap | Radius | Label font |
|---|---:|---:|---:|---:|---|
| XL | 64 | 26 | 6 | 16 | BodyL / 16px |
| L | 56 | 22 | 6 | 14 | BodyL / 16px |
| M | 48 | 18 | 4 | 12 | BodyM / 16px |
| S | 40 | 14 | 2 | 10 | BodyS / 14px |
| XS | 32 | 10 | 2 | 8 | BodyXS / 12px |
| XXS | 24 | 8 | 2 | 6 | BodyXXS / 10px |

### Documentation status

`XL` сейчас является хорошим reference по оформлению size documentation:

- показаны height;
- horizontal padding;
- размеры anatomy elements;
- gaps;
- Hug / fixed / fill-related examples;
- `SpaceBetween`-compatible fixed compositions.

`M` содержит только два visual examples без полного измерительного слоя.

`L / S / XS / XXS` всё ещё содержат placeholder:

```text
Пару конфигурациий с внутренними отступами между
```

До Final уровень `XL` нужно либо распространить на остальные sizes, либо определить более компактный, но единый documentation pattern для всей scale.

### Accessibility applicability

Current Accessibility Rules указывает для button text:

```text
minimum 14px
recommended 16px
```

Следовательно:

```text
S   = meets minimum
XS  = below general button minimum
XXS = below general button minimum
```

До Final нужно явно определить область применения `XS / XXS`:

- platform restrictions;
- dense / special scenarios;
- documented exception;
- либо изменение typography.

Необходимо избежать ситуации, где documentation одновременно заявляет `All platforms` и не объясняет ограничения smallest sizes.

---

## 9. Properties and Vocabulary Compliance

### 9.1 View — fixed

Actual values для Solid / Transparent / Outline:

```text
Default
Secondary
Accent
Positive
Warning
Negative
Info
```

Clear:

```text
Default
Accent
Positive
Warning
Negative
Info
```

`Negative` теперь соответствует Properties Vocabulary.

### 9.2 Interaction state naming — open

Actual Final Component property:

```text
[Pressed]
```

Current Properties Vocabulary / design notation использует:

```text
[Actived]
```

Если для Button нет отдельного approved component-specific exception, необходимо привести component и documentation к `[Actived]`.

Descriptions вида `состояние клика` лучше заменить на точное описание состояния в момент нажатия / активации.

### 9.3 Focused — documentation ahead of implementation

Documentation теперь содержит:

```text
Focused: True / False
```

Но actual component sets не имеют ни `Focused`, ни `[Focused]`.

Кроме того, documentation section сообщает, что State Props задаются на Final Component в Figma. Поэтому текущая строка создаёт прямое несоответствие source.

До Final требуется одно из двух:

1. добавить `[Focused]` во все applicable public sets и настроить visual/token state;
2. явно пометить Focused как pending implementation, а не как существующий Figma prop.

Предпочтительный notation для design-only состояния:

```text
[Focused]
```

### 9.4 Structure presence naming — open

Actual Structure properties:

```text
hasValue
hasCounter
hasContentBefore
hasContentAfter
◇ ContentBefore
◇ ContentAfter
```

Current Component Rules / Properties Vocabulary используют pattern:

```text
HasValue
HasCounter
HasContentBefore
HasContentAfter
```

Lower-case `has*` остаётся vocabulary mismatch и повторяется как в Figma Structure, так и в documentation.

### 9.5 Editable nested text — fixed

Actual implementation:

```text
Label instance → ✏️ Text
Value instance → ✏️ Text
Counter value  → ✏️ Text
```

Documentation теперь показывает:

```text
✏️ Text → Label
✏️ Text → Value
```

Это соответствует current nested property model.

Осталась только editorial-правка текста:

```text
Приментяется
```

→

```text
Применяется
```

---

## 10. `[Fixed]` — Confirmed Component Contract

`[Fixed]` остаётся design-only property Button.

Approved meaning:

> `[Fixed]` — design-only property. Переключает Button из Hug-режима в режим заданной фиксированной ширины контейнера. При необходимости эта ширина может быть равна всей доступной ширине родительского контейнера.

Actual implementation:

```text
[Fixed]=False → Structure/Auto/BasicButton*
[Fixed]=True  → Structure/Fixed/BasicButton*
```

Fixed Structure instance использует `layoutSizingHorizontal=FILL` внутри Final Component, а ширина самого Final Component задаётся пользователем / variant example.

### Documentation status

`[Fixed]` больше не находится в State Props — это исправлено.

Но current section всё ещё имеет draft title:

```text
5.2 Shape & Boundaries – форма и границы подходит ли эта категория???
```

а описание property остаётся старым:

```text
Отображает вариант кнопки с фиксированной шириной
```

До Final нужно:

1. удалить внутренний вопрос `подходит ли эта категория???`;
2. выбрать финальную category, например `Layout / Поведение по ширине` или approved equivalent;
3. заменить definition на approved wording выше.

`[Fixed]` не считается blocker внутренней assembly после component-specific clarification. Blocker относится к documentation accuracy / polish.

---

## 11. Structure Assembly

### Auto

```text
Structure/Auto/BasicButtonXL
Structure/Auto/BasicButtonL
Structure/Auto/BasicButtonM
Structure/Auto/BasicButtonS
Structure/Auto/BasicButtonXS
Structure/Auto/BasicButtonXXS
```

### Fixed

```text
Structure/Fixed/BasicButtonXL
Structure/Fixed/BasicButtonL
Structure/Fixed/BasicButtonM
Structure/Fixed/BasicButtonS
Structure/Fixed/BasicButtonXS
Structure/Fixed/BasicButtonXXS
```

Каждый Fixed set содержит:

```text
SpaceBetween=False
SpaceBetween=True
```

### SpaceBetween behavior

Actual `Structure/Fixed/BasicButtonM`:

#### False

- `MainContent` остаётся Hug;
- вся content group центрируется;
- ContentBefore / ContentAfter находятся рядом с MainContent.

#### True

- `MainContent` становится Fill;
- ContentBefore остаётся у start edge;
- ContentAfter остаётся у end edge;
- внутреннее расстояние между content groups растёт вместе с шириной Button.

### Documentation status

`SpaceBetween` теперь документирован:

> Распределяет контент по краям кнопки, увеличивая расстояние в центре.

Это соответствует actual implementation.

Остаётся добавить dependency note:

```text
Доступно только для Structure/Fixed / при [Fixed]=True.
```

Отсутствие `SpaceBetween=True` в current Final variants не считается ошибкой: capability хранится в Structure и должна быть понятна через documentation / approved exposure model.

---

## 12. Variant / State Matrix

### Actual axes

Solid / Transparent / Outline:

```text
View      = 7
[Fixed]   = 2
[Hovered] = 2
[Pressed] = 2
Loading   = 2
Disabled  = 2
```

Clear:

```text
View = 6
same other axes
```

На каждый `View × [Fixed]` materialized пять visual outcomes:

```text
Default
Hovered
Pressed
Loading
Disabled
```

Полный Cartesian product не создаётся, что защищает set от variant explosion.

Но public axes выглядят как independent booleans, хотя combined variants отсутствуют.

После добавления Focused необходимо определить явный contract:

- какие combinations доступны дизайнеру;
- какие states взаимозаменяются;
- какие suppress друг друга по priority;
- требуется ли enum interaction model;
- как отражается `Focused + Hovered`;
- нужен ли `Actived + Loading` как selectable design state или только runtime precedence.

Не создавать полный Cartesian product автоматически. Требуется понятная valid-combination model.

---

## 13. Layout QA

### Strong parts

- Auto Layout scale последователен;
- Auto / Fixed structures переиспользуются между configurations;
- Loading сохраняет width;
- Spinner absolute-centered;
- height / padding / gap scale системна;
- slots и optional elements не ломают базовую geometry в reviewed representative variants.

### Open defect — Outline Hug width

Actual Default / Auto widths:

```text
Size  Solid / Transparent / Clear  Outline
XL    255                          257
L     247                          249
M     219                          221
S     195                          197
XS    153                          155
XXS   126                          128
```

Outline Structure использует:

```text
strokeWeight = 1
strokeAlign = INSIDE
strokesIncludedInLayout = true
```

Stroke добавляет `2px` к Hug width.

Если configurations должны быть interchangeably styled при одинаковом content, Outline не должен менять external width. Рекомендуется исключить stroke из layout sizing или использовать другой approved construction.

Fixed width differences между sizes / configurations не рассматриваются как defect по current clarification.

---

## 14. Figma Consumer API

### Current public properties

```text
View
[Fixed]
[Hovered]
[Pressed]
Loading
Disabled
```

Structure props и text properties остаются nested.

Это не объявлено ошибкой current assembly, но перед publication полезно проверить реальный consumer flow:

- насколько быстро меняется Label;
- насколько быстро включаются ContentBefore / Counter / Value / ContentAfter;
- нужны ли exposed nested properties;
- не раскрывает ли exposure лишнюю technical complexity.

Главные подтверждённые consumer blockers сейчас:

- duplicate public names;
- empty descriptions;
- documentation / actual Focused mismatch.

---

## 15. Loading Behavior

Actual Loading implementation:

```text
ContentBefore opacity = 0
MainContent   opacity = 0
ContentAfter  opacity = 0
Spinner       opacity = 1, absolute centered
```

Плюсы:

- width Button не меняется;
- content composition сохраняется;
- Spinner центрируется независимо от anatomy;
- переход в Loading визуально стабилен.

Documentation / accessibility должна различать:

```text
visual Label
accessible name
```

В Loading визуальный Label может быть скрыт, но accessible name действия не должен исчезать. Runtime behavior требует development validation.

---

## 16. Documentation Review

### Improvements

- `View` добавлен;
- `Negative` синхронизирован;
- `[Fixed]` вынесен из State;
- `Focused` хотя бы обозначен;
- `SpaceBetween` описан;
- `✏️ Text` исправлен;
- section numbering нормализован;
- XL spacing documentation существенно улучшена.

### Remaining P0 / P1

1. Удалить draft note `подходит ли эта категория???`.
2. Обновить approved definition `[Fixed]`.
3. `[Pressed] → [Actived]` или зафиксировать explicit exception.
4. Добавить actual `[Focused]` либо пометить documentation как pending.
5. `has* → Has*` в Figma / docs.
6. Исправить public names / descriptions.
7. Исправить Outline `+2px`.
8. Закончить size visualization для `L / M / S / XS / XXS`.
9. Добавить Clear / Secondary exception.
10. Добавить `SpaceBetween` dependency on `[Fixed]=True`.
11. Переписать accessibility block.
12. Определить applicability `XS / XXS`.
13. Описать valid state combinations / priority.

### Editorial

- `3 – Clear` → `4 – Clear`;
- `Отображет` → `Отображает`;
- `Приментяется` → `Применяется`;
- `конфигурациий` → `конфигураций`;
- `По-умолчанию` → `По умолчанию`;
- `см. документация` → `см. документацию`;
- привести capitalization / Russian-English terminology к одному стилю.

---

## 17. Accessibility

Current section по-прежнему имеет status:

```text
Доступность уточнить с разработкой
```

Это корректно как maturity marker, но содержимое таблиц нельзя считать ready.

### Open errors

ARIA names всё ещё указаны без prefix:

```text
label
labelledby
describedby
pressed
expanded
haspopup
controls
busy
disabled
```

Требуется component-specific / development validation с корректным naming:

```text
aria-label
aria-labelledby
aria-describedby
aria-pressed
aria-expanded
aria-haspopup
aria-controls
aria-busy
aria-disabled
```

Не все attributes применяются к каждому Button instance:

- `aria-pressed` — toggle button scenario;
- `aria-expanded / aria-haspopup / aria-controls` — disclosure / popup scenario;
- disabled semantics зависят от native/platform implementation.

Keyboard table всё ещё содержит:

```text
Escape → Сброс фокуса с кнопки
Ctrl + A → Выделение всего текста в поле
```

и не содержит `Space` activation.

До Final:

- добавить `Space`;
- оставить `Enter`;
- убрать generic `Escape`;
- убрать `Ctrl + A`;
- разделить generic Button behavior и conditional composite scenarios;
- уточнить Loading / Disabled с development;
- заменить `Label всегда должен отображаться` на requirement про доступное имя, поскольку Loading визуально скрывает content.

### Focus

Documentation говорит, что Focused обязателен, но Figma state отсутствует. Это остаётся прямым blocker.

---

## 18. API

```text
Pending development source
```

Current Figma block всё ещё содержит только:

```text
Полный справочник всех пропсов компонента.
Блок от разработки
```

Не генерировать runtime API из design props.

API gap не обязательно является задачей дизайнера, но Button нельзя считать полностью product-ready до синхронизации design / development / accessibility source.

---

## 19. Revised Readiness Assessment

| Area | Score | Comment |
|---|---:|---|
| Assembly | 8 / 10 | Хорошая Structure / Final model, slots и reuse |
| Properties / Vocabulary | 6.5 / 10 | Negative исправлен; Pressed, Focused и lower-case has* остаются |
| Variant / State Model | 6.5 / 10 | Матрица компактна, но combined-state contract не определён |
| Layout / Resizing | 7.5 / 10 | Сильная scale и Loading; Outline по-прежнему +2px |
| Tokens / Themes | 8 / 10 | Actual bindings и contexts хорошие; token docs deferred |
| Figma Consumer API | 6 / 10 | Duplicate names и empty descriptions |
| Documentation | 6.5 / 10 | Существенно улучшена, но остаётся draft content и неполные sections |
| Accessibility | 4 / 10 | Keyboard / ARIA / Focused ещё не исправлены |
| Runtime / Design ↔ Code | Not Ready | Development source отсутствует |

### Overall

**7 / 10**

Button улучшился по сравнению со вторым аудитом, прежде всего за счёт `Negative`, новой properties structure, SpaceBetween documentation, text-property correction и XL size specification.

При этом статус остаётся `Draft / RC`, а не Final.

---

## 20. Recommended Fix Order

### P0 — перед финальной публикацией библиотеки

1. Добавить actual `[Focused]` и синхронизировать docs.
2. Привести `[Pressed]` к `[Actived]` либо зафиксировать approved exception.
3. Привести `has*` к `Has*` в Structure и documentation.
4. Исправить hierarchical public names и заполнить descriptions.
5. Исправить Outline Hug `+2px`.
6. Переписать accessibility keyboard / ARIA block.
7. Удалить draft note из `5.2` и заменить definition `[Fixed]` на approved wording.

### P1 — documentation completeness

8. Завершить Sizes & Spacing для `L / M / S / XS / XXS` по единому pattern.
9. Указать, что `SpaceBetween` применяется только в Fixed structure.
10. Объяснить отсутствие `Secondary` у Clear.
11. Определить applicability `XS / XXS`.
12. Описать state combinations / priority.
13. Исправить configuration numbering и editorial debt.

### Deferred

14. Token table migration к actual Variable names — отдельный согласованный этап.
15. Runtime API — после development source.

---

## 21. What Button Teaches for Future Generation

### Strong patterns worth reusing conditionally

- Structure instance inside Final Component;
- separate Auto / Fixed internal structures when width behavior требует этого;
- slots через presence + Swap properties;
- token-bound appearance;
- Loading overlay that preserves layout;
- set partitioning that limits variant count;
- documentation that показывает real geometry, как в current XL example.

### Patterns not to copy without correction

- `[Pressed]` без проверки vocabulary;
- lower-case `has*`;
- public duplicate names;
- empty descriptions;
- documentation state, которого нет в component API;
- outline stroke, меняющий Hug dimensions;
- generic copied accessibility tables;
- incomplete size rows / visible internal review notes.

### Confirmed component-specific decisions

- `[Fixed]` — accepted design-only width property с approved definition;
- default fixed widths могут отличаться и не являются дефектом сами по себе;
- `SpaceBetween=True` может жить только во внутреннем Fixed Structure и не обязан быть включён в Final sets, если capability корректно документирован;
- anatomy illustration не является blocker текущего этапа;
- token documentation migration отложена отдельно.

---

## Related

- [Component Model](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Model.md)
- [Component Template](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Template.md)
- [Component Review Checklist](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Review%20Checklist.md)
- [Properties Vocabulary](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Properties%20Vocabulary.md)
- [Component Rules](component-rules.md)
- [Documentation Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Documentation%20Rules.md)
- [Accessibility Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Accessibility%20Rules.md)
- [States Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/States%20Architecture.md)
- [Token Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Token%20Architecture.md)
- [Component Design Practice Log](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/07%20Artifacts/Research/Component%20Design%20Practice%20Log.md)
