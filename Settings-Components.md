# Settings Components
### `Settings List`
#### Description
Default list used in settings. On hovering an item, rest of elements fades slightly. It is required for all components that will be nested inside, to have a prop named `data`, which is an element of array.

Default key used for iteration is `data.id`, but if it is undefined, list will simply use array indexes.

#### Props
1. `component`
    * type: `Object`
    * required: `true`
1. `array`
    * type: `Array`
    * required: `true`

#### Import
Path: `@/components/settings/SettingsList`.

***

### `Settings Inline`
#### Description
Displays passed components via `slot` in one-line flex.

#### Import
Path: `@/components/settings/SettingsInline`.

***
