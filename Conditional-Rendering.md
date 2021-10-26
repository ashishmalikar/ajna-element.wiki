## Conditional Rendering 

Blocks can be render conditionally, to display blocks conditionally we can use tag **if-true**

```html
<template>
  <div>
    <template if-true="isSectionVisible">
      <div>This section will render conditionlly</div>
    </template
  </div>
</template>
```