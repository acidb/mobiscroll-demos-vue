<script setup>
import { getJson, MbscEventcalendar, setOptions /* localeImport */ } from '@mobiscroll/vue'
import { onMounted, ref } from 'vue'

setOptions({
  // locale,
  // theme
})

const myEvents = ref([])

const myView = {
  agenda: {
    type: 'month',
    showEmptyDays: true
  }
}

onMounted(() => {
  getJson('https://node.mobiscroll.com/trial/timeline-events/', (events) => {
    myEvents.value = events
  })
})
</script>

<template>
  <MbscEventcalendar :data="myEvents" :view="myView" />
</template>
