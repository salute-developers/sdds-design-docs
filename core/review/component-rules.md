# Component Rules

## Purpose

Правила сборки и развития компонентов SDDS 2.0.

Основной источник: Official SDDS Guidelines `Правила сборки компонента 2.0`.

---

## 1. Configuration Rules

Configuration создаётся, когда различия:

- меняют структуру: состав или расположение элементов;
- либо требуют синхронного изменения нескольких частей, spacing, sizes или tokens.

Не дробить component на configurations только ради одиночного property, если structural criteria не выполняются.

---

## 2. Variation and Property Rules

### Variation

Variation:

- является частью публичного API;
- имеет семантическое значение;
- состоит из набора properties;
- может иметь зависимости от других variations.

### Property

Property — неделимая характеристика component.

Для presence properties используется:

```text
hasX: true | false
```

Property:

- не зависит от variation;
- сохраняет одинаковый смысл для variations внутри configuration;
- использует vocabulary из [Properties Vocabulary](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Properties%20Vocabulary.md) или component-specific source.

Не использовать `is*` вместо целевого `has*` для presence properties. Публичные свойства уже существующих компонентов необходимо проверять перед изменением.

---

## 3. Structure Rules

Structure создаётся отдельно, если component имеет Structure properties.

Если Structure properties отсутствуют, отдельная Structure group может быть пропущена.

### No Final Styling

Structure — технический skeleton. На этом этапе не добавляется final visual styling.

### Property Order

```text
Variations → Boolean properties
```

### Text Elements

Все технические text elements используют editable property:

```text
✏️ Text
```

Text elements переименовываются по смыслу контента.

### Elements

Elements с собственным набором properties, кроме `✏️ Text`, выносятся в subcomponents:

```text
Elements/.../...
```

В layers elements именуются семантически, с prefix `↳` по assembly rules.

### Nested Properties

Structure может наследовать properties nested instances.

Исключения для lists и повторяющихся item groups должны явно фиксироваться в comment к component, а не подразумеваться.

### Auto Layout

В base auto-layout wrapper:

- удаляется лишний Gap;
- удаляется лишний Padding;
- отключается base color.

Для fixed-height components:

- min height = max height;
- vertical padding = 0.

Если component имеет только minimum height, используется min height.

### Corner Radius

Все corner radii задаются только через tokens.

Не вводить произвольные radius values.

### Slots

Если component содержит slot:

```text
hasSlotName: true | false
◇ SlotName
```

`◇ SlotName` — Swap Instance Property с предпочтительными components для подстановки.

---

## 4. Visual Compensation

Математическое выравнивание — отправная точка; допустима финальная optical compensation ради визуального баланса.

Примеры:

- optical padding с учётом icon;
- alignment с учётом baseline;
- компенсация visual weight.

Optical compensation не отменяет token rules.

---

## 5. Final Component Rules

Final Component — публичный component для библиотеки.

### Structure Instance

- создать Final Component в Components;
- поместить внутрь instance skeleton из Structure;
- переименовать instance в `Structure`;
- подтянуть его properties;
- не создавать новые Structure properties на Final Component.

### Auto Layout

Final Component собирается без base gap и padding.

Final Component может быть Fix или Hug по width; Structure — Fill или Hug в зависимости от конструкции.

### Appearance and State

На Final Component располагаются Appearance и State properties.

Все visual changes должны быть настроены через tokens.

### Design-Only Properties

System properties и interactive states, которых нет в API, но которые нужно показать в design, записываются в `[]`:

```text
[hasScrollBar]
[hasShadow]
[Hover]
[Focus]
[Active]
```

### Property Order

Рекомендуемый порядок сверху вниз:

1. `View / ValidationState`
2. `Selected / Checked`
3. `[Hover]`
4. `[Focus]`
5. `[Active]`
6. `Disabled`
7. `ReadOnly`
8. другие design-only `[...]`

Используются только properties, применимые к component.

### Component Description

В description обязательно указывается полное имя component — весь path через `/`.

---

## 6. Naming

- component names должны быть иерархичными;
- размер в имени обозначается буквенно;
- числовые значения в naming sizes не используются.

Детальные naming conventions находятся в [Naming Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Naming%20Rules.md).

---

## 7. Token Rules

Visual values component должны следовать token system.

Не допускаются без token source:

- raw colors / Hex;
- arbitrary corner radius;
- arbitrary typography styles;
- arbitrary shadows/effects.

Все visual changes variants должны быть настроены через tokens.

См. [Token Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Token%20Rules.md).

---

## 8. States

Component описывает только применимые states из [States Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/States%20Architecture.md).

Не существует универсального обязательного набора states для всех components.

Не переносить states из TextField или другого reference component без component-specific source.

---

## 9. Accessibility

Component-specific accessibility requirements должны опираться на официальный source.

Для интерактивных components необходимо учитывать общие [Accessibility Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Accessibility%20Rules.md), включая keyboard access, visible focus и semantic accessibility API.

Не генерировать ARIA или keyboard behavior по аналогии с другим component без source.

---

## 10. Component Ready

Согласно [DEC-COMPONENT-002](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/03%20Decisions/Component%20Decisions.md), в текущей операционной модели SDDS component считается ready, когда выполнено:

```text
Designed
+
Developed
+
Verified
+
Documented
+
Copied to client libraries
```

`Published in Component Library` не заменяет последний критерий, если отдельным Decision не зафиксировано изменение Definition of Component Ready.

---

## 11. Checklist before Publication

Перед публикацией design component проверить:

- configurations выделены по structural criteria;
- properties перечислены, понятны и задокументированы;
- skeleton собран в Structure, если есть Structure properties;
- elements правильно именованы и необходимые subcomponents вынесены в Elements;
- base auto-layout wrapper не содержит лишних gap/padding;
- corner radius использует tokens;
- Final Component не содержит новых Structure properties;
- variations и properties корректно переключаются без поломки layout;
- text и visual changes variants используют design-system tokens;
- naming иерархичен и component не дублируется как множество однотипных сущностей.

---

## Source

Official SDDS Guidelines:

- `Правила сборки компонента 2.0`
- `Properties Vocabulary`
- `States`
- `Corner Radius`
- `Accessibility`

Operational readiness дополняется `DEC-COMPONENT-002`.

---

## Status

Active

---

## Related

- [Component Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Component%20Architecture.md)
- [Component Model](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Model.md)
- [Component Decisions](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/03%20Decisions/Component%20Decisions.md)
- [Properties Vocabulary](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Properties%20Vocabulary.md)
- [Token Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Token%20Rules.md)
- [States Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/States%20Architecture.md)
- [Properties Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Properties%20Architecture.md)
- [Documentation Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Documentation%20Rules.md)
