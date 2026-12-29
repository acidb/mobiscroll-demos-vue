<script setup>
import { MbscDatepicker, setOptions /* localeImport */ } from '@mobiscroll/vue'

setOptions({
  // locale,
  // theme
})
</script>

<template><MbscDatepicker :controls="['datetime']" :rtl="true" display="inline" /></template>
