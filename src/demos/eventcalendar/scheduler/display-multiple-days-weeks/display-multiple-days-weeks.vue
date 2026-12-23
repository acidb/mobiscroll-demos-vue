<script setup>
import { getJson, MbscEventcalendar, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref([])

const myView = {
  scheduler: {
    type: 'week',
    size: 2
  }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/events/?vers=5', (events) => {
    myEvents.value = events
  })
})
</script>

<template>
  <!-- dragOptions -->
  <MbscEventcalendar :view="myView" :data="myEvents" />
</template>
