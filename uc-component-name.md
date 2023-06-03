# uc-component-name

> Description about the component and its genral use. 

`File Path: @/src/components/uc/component/name.vue`

### Props 
| property | Type | Default Value | Description |
|--|--|--|--|
|`items`|`Array[Object]`| `[]` | List of radio buttons
---
### Functions
| Name | Signature | Description |
|--|--|--|
| `close` | `(force: Boolean): void` | Close the modal, is force is true it will discard the changes and force close the modal |
---
### Events
| Name | Description | Parameter |
|--|--|--|
 | `closed` | Will trigger after popover modal is closed | `void` |
---
### Slots
|Name| Default | Description |
|--|--|--|
| `prepend-icon` | - | Prepend icon to the radio button text |
---
### Example
```html
<uc-component-name 
	:items="[
		{
			name: 'Button Name',
			icon: 'mdi-ice'
		}
	]"
	@closed="closedHandler"
/>
```
---
### Used At *(optional)*
 - `@/src/components/uc/pageOne.vue`
 - `@/src/components/uc/pageTwo.vue`
 ---
 ### Composible Dependancies *(optional)*
 - `@/src/composibles/composible.ts`
 