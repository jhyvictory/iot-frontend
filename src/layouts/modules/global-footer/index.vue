<script setup lang="ts">
import { useSysSettingStore } from '@/store/modules/sys-setting'
defineOptions({
  name: 'GlobalFooter'
})
const sysSettingStore = useSysSettingStore()
</script>

<template>
  <DarkModeContainer class="h-full flex-center">
      Copyright © 2024 ThingsFire
  </DarkModeContainer>
</template>

<style scoped></style>
