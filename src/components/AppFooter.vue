<template>
  <v-footer
    height="40"
    class="d-flex justify-space-between border-t border-primary border-opacity-100"
  >
    <div class="text-body-small text-disabled">
      &copy; {{ new Date().getFullYear() }} <span class="d-none d-sm-inline-block">Base Application: <a class="text-muted" href="https://www.hutton.ac.uk">The James Hutton Institute</a></span>
    </div>

    <div class="text-body-small text-disabled">
      <span class="text-muted">{{ $t('pageFooterVersion', { version: appVersion }) }}</span>
    </div>

    <div>
      <a
        v-for="item in items"
        :key="item.title"
        class="d-inline-block mx-2 social-link"
        :href="item.href"
        rel="noopener noreferrer"
        target="_blank"
        :title="item.title"
      >
        <v-icon :icon="item.icon" />
      </a>
    </div>
  </v-footer>
</template>

<script setup lang="ts">
  import { mdiGithub } from '@mdi/js'

  const appVersion = ref('1.0.0')

  const items = [
    {
      title: 'GitHub',
      icon: mdiGithub,
      href: 'https://github.com/sebastian-raubach/vuetify-base',
    },
  ]
</script>

<style scoped>
  .social-link :deep(.v-icon) {
    color: rgba(var(--v-theme-on-background), var(--v-disabled-opacity));
    text-decoration: none;
    transition: .2s ease-in-out;
  }

  .social-link :deep(.v-icon):hover {
    color: rgba(25, 118, 210, 1);
  }
</style>
