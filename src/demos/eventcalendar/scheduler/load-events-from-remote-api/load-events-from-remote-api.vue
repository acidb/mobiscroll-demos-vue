<script setup>
import { getJson, MbscEventcalendar, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref([])

const myView = {
  calendar: { type: 'week' },
  scheduler: { type: 'day' }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/events/?vers=5', (events) => {
    myEvents.value = events
  })
})
</script>

<template>
  <MbscEventcalendar :data="myEvents" :view="myView" />
</template>
