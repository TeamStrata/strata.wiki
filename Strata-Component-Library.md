# Badge
![image](https://github.com/user-attachments/assets/59e3efae-cbf9-4100-9e70-e7b7c05df90f)
### Usage
```html
<BadgeColor color="#ff0000">
  <!-- Put any content you want inside the badge -->
  Admin
</BadgeColor>
```
### Props
* `color` (String): Optional. Hex code for the base color.
  * Used for border, text, and lightly tinted background.

# Card
![image](https://github.com/user-attachments/assets/7b044418-d207-497b-8b2c-89ac3cee9a06)
### Usage

```html
<Card>
     <!-- literally just put whatever contents here and it will go inside the card -->
</Card>
```

# CardDotted
![image](https://github.com/user-attachments/assets/1e6ed14a-bd4b-47f0-bd8d-1a3ee240b24b)
### Usage
```html
<CardDotted>
     <!-- literally just put whatever contents here and it will go inside the card again -->
</CardDotted>
```

# Drawer
TODO: take a picture of this

### Usage
```html
<script setup>
import { ref } from 'vue'
import Drawer from './Drawer.vue'

const showDrawer = ref(false)
</script>

<template>
  <button @click="showDrawer = true">Open Drawer</button>

  <Drawer :show="showDrawer" @close="showDrawer = false">
    <h2 class="text-xl font-semibold">Settings</h2>
    <p>Your drawer content here.</p>
  </Drawer>
</template>
```

# Modal
![image](https://github.com/user-attachments/assets/e0bd35dc-bf66-44d5-83cc-196dc4568270)
### Usage
```html
<BaseModal :show="isVisible" @close="isVisible = false">
  <!-- Modal content goes here -->
  <h2 class="text-xl font-semibold">Settings</h2>
  <p>Adjust your preferences below.</p>
</BaseModal>
```
### Props
* `show` (Boolean): **Required**. Controls whether the modal is visible.
### Emits
* `close`: Emitted when the backdrop is clicked.

# Toast
![image](https://github.com/user-attachments/assets/040b67ee-1b05-4c60-86f6-ddf20cd0c0d8)
### Usage
```ts
// Inside your component
import Toast from '@/components/Toast.vue'

const toast = ref()

onMounted(() => {
  toast.value?.showToast('Changes saved!', ToastTypes.SUCCESS)
})
```

```html
<BaseToast ref="toast" />
```
### Props
*None.*
### Methods (via `ref`)
* `showToast(message: string, type?: ToastTypes, duration?: number)`:
  Displays the toast with the given message.

  * `message`: Text to display.
  * `type`: One of `ToastTypes.SUCCESS`, `ToastTypes.FAIL`, `ToastTypes.WARNING`, `ToastTypes.INFO`. Default is `ToastTypes.WARNING`.
  * `duration`: How long to show the toast (ms). Default is 5000.
### Enum
```ts
export enum ToastTypes {
  SUCCESS,
  FAIL,
  WARNING,
  INFO
}
```
