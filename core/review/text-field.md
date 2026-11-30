# TextField

## Status

Reference Component.

Эта страница следует Official SDDS TextField specification и не должна использоваться как универсальный набор props/states для других components.

---

## 1. Overview

TextField — однострочное поле ввода текста, позволяющее пользователю вводить и редактировать данные.

Поддерживает заголовки, подсказки, icons и различные состояния управления.

### Role in Design System

- **Platforms:** Web / iOS / Android / TV / All
- **Category:** Формы
- **Related Components:** Indicator, Divider
- **Configurations:** 6

---

## 2. Purpose

### When to Use

TextField используется в forms, где пользователь вводит короткие текстовые данные, умещающиеся в одну строку.

Official examples:

#### Identification and Authentication

- имя пользователя, имя и фамилия при регистрации;
- email при входе, регистрации или восстановлении пароля;
- пароль и подтверждение пароля;
- номер телефона.

#### Search and Filtering

- поиск по каталогу, базе данных или контенту;
- фильтр по названию, артикулу или тегу;
- быстрый поиск в tables и lists.

#### Address and Geolocation

- город, улица, номер дома, индекс — каждый в отдельном field;
- название компании или организации;
- страна, если используется ввод, а не выбор из списка.

#### Finance and Document Data

- номер карты, срок действия, CVV;
- ИНН, ОГРН, номер паспорта;
- промокод или реферальный код.

### When Not to Use

| Scenario | Use instead |
|---|---|
| выбор одного значения из фиксированного списка | Select или Combobox |
| длинный многострочный текст с autoresize | TextArea |
| только число с increment | NumberInput |
| OTP code или password | CodeField или CodeInput |

### Source Note

Official TextField source одновременно:

- приводит password как пример использования TextField;
- и в `When not to use` указывает OTP code или password → CodeField / CodeInput.

Knowledge Base не разрешает это противоречие самостоятельно. До уточнения использовать контекст конкретного сценария и официальный product decision.

---

## 3. Configurations

TextField представлен в шести configurations:

| Configuration | Description |
|---|---|
| `Default / LabelOuter` | стандартное поле, label над полем |
| `Default / LabelInner` | стандартное поле, label внутри / floating label |
| `Default / LabelNone` | стандартное поле без label |
| `Clear / LabelOuter` | прозрачный фон, label над полем |
| `Clear / LabelInner` | прозрачный фон, label внутри / floating label |
| `Clear / LabelNone` | прозрачный фон, без label |

**Важно:** `Clear` в этой specification означает **прозрачный фон**. Это не configuration с Clear Button.

---

## 4. Anatomy

Anatomy в source описана для базовой наиболее полной configuration.

| Element | Required | Purpose |
|---|---:|---|
| `root` | yes | интерактивный container действия |
| `label` | yes in base anatomy | видимый текст действия |
| `inputArea` | yes | container области ввода: input, prefix, suffix и content slots |
| `placeholder` | no | подсказка внутри пустого input |
| `textBefore` | no | текстовый prefix перед input |
| `textAfter` | no | текстовый prefix после input |
| `contentBefore` | no | slot перед input; принимает icon, avatar или другой component |
| `contentAfter` | no | slot после input; принимает icon, avatar или другой component |
| `titleCaption` | no | дополнительный текст над input |
| `caption` | no | дополнительный текст под input |
| `hint` | no | hint icon рядом с label или text field |
| `requiredIndicator` | no | marker обязательного field; не используется вместе с optionalIndicator |
| `optionalIndicator` | no | marker необязательного field; не используется вместе с requiredIndicator |
| `divider` | no | divider только для Clear configuration |

Не заменять эти element names на `LeadingIcon`, `TrailingIcon`, `HelperText`, `ClearButton` и другие aliases без отдельного source.

---

## 5. Sizes

Official TextField specification описывает sizes `XS / S / M / L / XL`.

| Size | Corner Radius | Label / Value Font | Inner Label / Caption / TitleCaption | Icon Size |
|---|---|---|---|---|
| `XS` | `cRXS` | `Body/BodyS N` | `Body/BodyXS N` | 16px |
| `S` | `cRS` | `Body/BodyS N` | `Body/BodyXS N` | 24px |
| `M` | `cRM` | `Body/BodyM N` | `Body/BodyXS N` | 24px |
| `L` | `cRL` | `Body/BodyL N` | `Body/BodyXS N` | 24px |
| `XL` | `cRXL` | `Body/BodyL N` | `Body/BodyXS N` | 24px |

Source не содержит в текущем PDF достаточных данных для переноса точных internal spacing values в Knowledge Base, поэтому они здесь не додумываются.

---

## 6. State Props

State Props задаются на Final Component в Figma и связаны с design-system tokens.

### ValidationState

```text
ValidationState:
- Default
- Success
- Warning
- Error
```

- `Default` — нейтральное стандартное состояние;
- `Success` — успешное состояние;
- `Warning` — данные приняты, но требуют внимания;
- `Error` — данные не прошли validation.

### Filled

```text
Filled: true | false
```

Показывает, что component заполнен данными. В design отображает Value.

### Interaction State

Official source использует design-only `[InteractionState]`:

```text
Default
Hovered
```

`Pressed` отсутствует: для Input group при нажатии component сразу получает focus.

### Focused

```text
[Focused]: true | false
```

Design-only state, отображающий component в focus.

### ReadOnly

```text
ReadOnly: true | false
```

Component доступен только для чтения.

### Disabled

```text
Disabled: true | false
```

Определяет доступность component для взаимодействия.

### Not in Source

В текущей TextField specification **не определены** как TextField props:

```text
Loading
[Actived]
View: Contained | Outlined | Text
Shape: Rounded | Square
Elevation
```

Не добавлять их в TextField по аналогии с другими components.

---

## 7. Structure Props

Structure Props задаются на Structure frame и управляют составом и компоновкой.

### Hint

```text
Hint:
- None
- Outer
- Inner
```

- `None` — hint отсутствует;
- `Outer` — hint расположен снаружи input; position зависит от TextField configuration;
- `Inner` — hint внутри input справа от text и ContentAfter; отсутствует в LabelOuter configuration.

### Presence Props

```text
hasTitleCaption: true | false
hasCaption: true | false
hasContentBefore: true | false
hasContentAfter: true | false
hasTextBefore: true | false
hasTextAfter: true | false
hasRequiredIndicator: true | false
```

### Slots

```text
◇ ContentBefore: SwapComponent
◇ ContentAfter: SwapComponent
```

Они позволяют заменить соответствующий slot на нужный instance.

### Inherited Nested Properties

#### RequiredIndicator

`Placement`:

```text
Start
End
```

- `Start` — marker перед Label или у начального края inputArea в зависимости от configuration;
- `End` — marker после Label или у конечного края inputArea.

#### Hint

`Placement` определяет сторону появления tooltip относительно trigger:

```text
Start
End
Top
Bottom
```

Source также содержит `TailAlign`, однако text extraction текущего PDF неоднозначно сопоставляет часть values и descriptions. Knowledge Base не нормализует этот список без уточнённого source.

`Opened`:

```text
Opened: true | false
```

Показывает / скрывает tooltip.

### Editable Nested Text

Text areas редактируются на уровне text instance и не выводятся как top-level TextField props.

```text
✏️ Text
```

---

## 8. Color Tokens

Ниже приведён mapping из Official TextField specification.

### Default

| Token | Elements |
|---|---|
| `SurfaceTransparentPrimary` | BG InputArea |
| `TextPrimary` | Label, Value |
| `TextSecondary` | Placeholder, Hint, TitleCaption, Caption, ContentBefore (Icon), ContentAfter (Icon) |
| `TextTertiary` | TextBefore, TextAfter, Optional |
| `SurfaceTertiary` | Divider |
| `SurfaceNegative` | RequiredIndicator |

### Hovered

| Token | Elements |
|---|---|
| `SurfaceTransparentPrimaryHover` | BG InputArea |

Остальные tokens остаются как в Default.

### Focused

| Token | Elements |
|---|---|
| `SurfaceTransparentSecondary` | BG InputArea |
| `TextTertiary` | Placeholder |
| `TextAccent` | Cursor |

Остальные tokens остаются как в Default.

### ReadOnly

| Token | Elements |
|---|---|
| `TechnicalReadOnly` | BG InputArea |

Остальные tokens остаются как в Default.

### Error

| Token | Elements |
|---|---|
| `SurfaceTransparentNegative` | BG InputArea |
| `TextNegative` | Caption; Placeholder и Value только в Clear configuration |
| `SurfaceNegative` | Divider |

Остальные tokens остаются как в Default.

### Warning

| Token | Elements |
|---|---|
| `SurfaceTransparentWarning` | BG InputArea |
| `TextWarning` | Caption; Placeholder и Value только в Clear configuration |
| `SurfaceWarning` | Divider |

Остальные tokens остаются как в Default.

### Success

| Token | Elements |
|---|---|
| `SurfaceTransparentPositive` | BG InputArea |
| `TextPositive` | Caption; Placeholder и Value только в Clear configuration |
| `SurfacePositive` | Divider |

Остальные tokens остаются как в Default.

### Not in Source

Текущая specification не задаёт придуманные mappings вроде:

```text
Surface/Default
Outline/Error
Text/Placeholder
Shape/Radius/Medium
Shadow/Elevation/1
```

Не использовать их для TextField без нового source.

---

## 9. Accessibility

### ARIA

| Attribute | Value / relation | Purpose |
|---|---|---|
| `role` | `textbox` | определяет text input |
| `aria-label` | string | описание field, если visual label скрыт |
| `aria-placeholder` | string | описание placeholder для screen reader |
| `aria-labelledby` | label id | связь с visible label |
| `aria-describedby` | caption id | связь с вспомогательным caption |
| `aria-required` | true / false | обязательность заполнения |
| `aria-invalid` | true / false | Error validation state |
| `aria-disabled` | source lists string | недоступность interaction в Disabled |

### Keyboard

| Key | Action |
|---|---|
| `Tab` | переход к component |
| `Shift + Tab` | переход к предыдущему element |
| `Enter` | подтверждение input или submit form |
| `Escape` | сброс focus с input |
| `Home` | cursor в начало строки |
| `End` | cursor в конец строки |
| `Ctrl + A` | выделить весь text |
| `Ctrl + Z` | отменить последнее action |
| `← / →` | перемещение cursor |
| `Shift + arrows` | посимвольное выделение |

### Accessibility Recommendations

- component всегда имеет visible Label или `aria-label`;
- при disabled component недоступен keyboard focus;
- error Caption связывается через `aria-errormessage`, а не только `aria-describedby`;
- Hint с важной информацией должен быть доступен screen reader через `aria-describedby`;
- RequiredIndicator дублируется через `aria-required=true`;
- Placeholder не заменяет Label;
- meaningful icons в ContentBefore / ContentAfter должны иметь `aria-label`;
- Focused state должен быть визуально различим.

### Source Wording Conflict

Accessibility source TextField содержит рекомендацию `view="negative" → aria-invalid=true`, при этом property table TextField использует `ValidationState` и не определяет `View`.

Knowledge Base не подменяет это автоматически на `ValidationState=Error`; wording требует уточнения в official specification.

---

## 10. API

```text
Pending development source
```

Official TextField PDF оставляет API block за development.

Не генерировать API props/events/methods по предположению.

---

## Source

Official SDDS Guidelines: `TextField`.

Supporting sources:

- `Правила сборки компонента 2.0`
- `Properties Vocabulary`
- `States`
- `Accessibility`

---

## Related

- [Component Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Component%20Architecture.md)
- [Component Model](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Model.md)
- [States Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/States%20Architecture.md)
- [Properties Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Properties%20Architecture.md)
- [Token Architecture](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/02%20Architecture/Token%20Architecture.md)
- [Accessibility Rules](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/04%20Rules/Accessibility%20Rules.md)
- [Component Library](https://github.com/kenymook/SDDS-Knowledge/blob/e3a4b2db13ec12d6512837a60bdf5dc07808503a/SDDS/05%20Components/Component%20Library.md)
