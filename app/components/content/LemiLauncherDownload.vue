<script setup>
const releaseUrl = 'https://github.com/LemiCraft/LemiCraft-Launcher/releases/latest'
const detectedOS = ref(null)

// Releases are fetched by the browser so the static build never pins an old version.
const { data, error } = await useAsyncData('lemi-launcher', () =>
  $fetch('https://lemicraft.ru/api/launcher/version'),
  { server: false, getCachedData: () => undefined }
)

onMounted(() => {
  const { platform, userAgent, maxTouchPoints } = navigator
  if (/android|iphone|ipad|ipod/i.test(userAgent) || (/mac/i.test(platform) && maxTouchPoints > 1)) return

  if (/win/i.test(platform)) detectedOS.value = 'windows'
  else if (/mac/i.test(platform)) detectedOS.value = 'macos'
  else if (/linux/i.test(platform)) detectedOS.value = 'linux'
})

const linuxAssets = computed(() => data.value?.platforms?.linux?.assets ?? [])
const macAssets = computed(() => data.value?.platforms?.macos?.assets ?? [])
const linuxPrimary = computed(() => linuxAssets.value.find(asset => asset.recommended) ?? linuxAssets.value[0])
const macPrimary = computed(() => macAssets.value.find(asset => asset.recommended) ?? macAssets.value[0])

const platforms = computed(() => [
  {
    os: 'windows', name: 'Windows', detail: 'Установщик (.exe)', icon: 'i-lucide-laptop',
    url: data.value?.downloadUrl, version: data.value?.version
  },
  {
    os: 'macos', name: 'macOS', detail: 'Образ диска (.dmg)', icon: 'i-lucide-apple',
    url: macPrimary.value?.url, version: data.value?.platforms?.macos?.version
  },
  {
    os: 'linux', name: 'Linux', detail: linuxPrimary.value?.label, icon: 'i-lucide-package',
    url: linuxPrimary.value?.url, version: data.value?.platforms?.linux?.version
  }
].filter(platform => platform.url))

const extras = computed(() => [
  { url: data.value?.portableUrl, label: 'Windows Portable' },
  ...linuxAssets.value.filter(asset => asset.url !== linuxPrimary.value?.url)
    .map(asset => ({ url: asset.url, label: asset.label })),
  ...macAssets.value.filter(asset => asset.url !== macPrimary.value?.url)
    .map(asset => ({ url: asset.url, label: asset.label }))
].filter(asset => asset.url))
</script>

<template>
  <div class="my-5 not-prose">
    <template v-if="platforms.length">
      <div class="grid gap-3 sm:grid-cols-3">
        <UButton
          v-for="platform in platforms"
          :key="platform.os"
          :to="platform.url"
          :color="platform.os === detectedOS ? 'primary' : 'neutral'"
          :variant="platform.os === detectedOS ? 'solid' : 'soft'"
          :icon="platform.icon"
          :aria-label="`Скачать LemiCraft Launcher для ${platform.name}`"
          external
          size="lg"
          class="min-h-16 justify-start rounded-lg px-4 py-3"
          :class="platform.os !== detectedOS && 'border border-accented'"
        >
          <span class="grid gap-0.5 text-left">
            <span class="font-semibold">{{ platform.name }}</span>
            <span class="text-xs" :class="platform.os === detectedOS ? 'opacity-80' : 'text-muted'">
              {{ [platform.detail, platform.version && `v${platform.version}`].filter(Boolean).join(' · ') }}
            </span>
          </span>
        </UButton>
      </div>

      <UAccordion
        v-if="extras.length"
        class="mt-2"
        :items="[{ label: 'Другие варианты загрузки', icon: 'i-lucide-package-open' }]"
        :ui="{ trigger: 'min-h-11 px-4' }"
      >
        <template #content>
          <div class="flex flex-wrap gap-2 px-2 pb-2">
            <UButton
              v-for="asset in extras"
              :key="asset.url"
              :to="asset.url"
              color="neutral"
              variant="soft"
              icon="i-lucide-download"
              external
              size="md"
              class="min-h-11 border border-accented"
            >
              {{ asset.label }}
            </UButton>
          </div>
        </template>
      </UAccordion>
    </template>

    <template v-else>
      <p v-if="error" class="mb-2 text-sm text-muted">
        Не удалось загрузить список файлов. Откройте релиз на GitHub
      </p>
      <UButton :to="releaseUrl" color="neutral" variant="outline" icon="i-lucide-external-link" external class="min-h-11">
        Скачать с GitHub
      </UButton>
    </template>
  </div>
</template>
