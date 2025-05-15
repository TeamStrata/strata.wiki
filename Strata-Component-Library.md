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