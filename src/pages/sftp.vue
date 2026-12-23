<template>
  <div class="zombie-bg" aria-hidden="true"></div>

  <div class="relative min-h-screen flex flex-col">
    <div class="flex-1 mx-auto pt-8 pb-8 container max-w-3xl px-4">
      <div class="mb-6">
        <RouterLink
          to="/"
          class="inline-flex items-center gap-2 text-bone/70 hover:text-blood transition-colors"
        >
          <i class="pi pi-arrow-left"></i>
          返回首页
        </RouterLink>
      </div>

      <h1 class="font-display text-4xl md:text-5xl tracking-wide text-bone mb-3">自助传图</h1>
      <p class="text-bone/70 mb-8">
        用 SFTP 客户端把 <code>.vpk</code> 地图传进服务器的
        <code>addons</code> 目录，传完换图或重启即可生效。
      </p>

      <section class="mb-6 rounded-lg border border-white/10 bg-black/40 p-6">
        <h2 class="text-xl font-semibold text-bone mb-3">
          <span class="text-blood mr-2">第一步</span>推荐 SFTP 客户端
        </h2>

        <ul class="space-y-3">
          <li
            v-for="client in clients"
            :key="client.name"
            class="flex flex-col gap-1 rounded-md border border-white/10 bg-white/5 px-4 py-3 sm:flex-row sm:items-center sm:justify-between"
          >
            <div>
              <a
                class="font-semibold text-bone underline decoration-blood/70 hover:text-blood transition-colors"
                :href="client.url"
                target="_blank"
                rel="noopener"
                @click.prevent="openClient(client.url)"
                >{{ client.name }}</a
              >
              <p class="text-sm text-bone/60">{{ client.desc }}</p>
            </div>
            <span class="text-xs uppercase tracking-wider text-bone/40">{{ client.platform }}</span>
          </li>
        </ul>

        <p class="mt-4 text-sm text-bone/60">
          也可以用系统自带的命令行：
          <code class="select-all">sftp -P {{ sftpPort }} {{ sftpUser }}@{{ sftpHost }}</code>
        </p>
      </section>

      <section class="mb-6 rounded-lg border border-white/10 bg-black/40 p-6">
        <h2 class="text-xl font-semibold text-bone mb-4">
          <span class="text-blood mr-2">第二步</span>连接信息
        </h2>

        <div class="divide-y divide-white/10 rounded-md border border-white/10 bg-black/40">
          <div
            v-for="row in connectionRows"
            :key="row.label"
            class="flex items-center justify-between gap-3 px-4 py-3"
          >
            <div class="min-w-0">
              <p class="text-xs uppercase tracking-wider text-bone/50">{{ row.label }}</p>
              <p class="font-mono break-all" :class="row.placeholder ? 'text-blood' : 'text-bone'">
                {{ row.value }}
              </p>
            </div>
            <Button
              icon="pi pi-copy"
              severity="secondary"
              variant="text"
              :aria-label="`复制${row.label}`"
              @click="copy(row.value, toast)"
            />
          </div>
        </div>

        <p class="mt-4 text-sm text-bone/60">
          用户名和密码就是你的
          <span class="text-bone">SummonAuth</span> 账号密码（占位符处填自己的）。
          普通账号只能看到并上传 <code>.vpk</code> 文件；要管理全部文件需由管理员加入
          <code>l4d2_admin</code> 组。
        </p>
      </section>

      <section class="mb-6 rounded-lg border border-white/10 bg-black/40 p-6">
        <h2 class="text-xl font-semibold text-bone mb-4">
          <span class="text-blood mr-2">第三步</span>一键连接
        </h2>

        <div class="flex flex-wrap items-center gap-3">
          <Button as-child raised size="large" v-slot="slotProps">
            <a :href="deepLink" :class="slotProps.class" @click="onDeepLinkClick">
              <i class="pi pi-link"></i>
              一键连接
            </a>
          </Button>
          <span class="text-sm text-bone/50"
            >需要本机已安装并关联 SFTP 客户端（如 WinSCP / FileZilla）</span
          >
        </div>

        <div class="mt-4 rounded-md border border-black/60 bg-[#101010] shadow-inner font-mono">
          <div class="flex items-center gap-1.5 border-b border-black/60 bg-[#161616] px-3 py-2">
            <span class="h-2.5 w-2.5 rounded-full bg-[#ff5f56]"></span>
            <span class="h-2.5 w-2.5 rounded-full bg-[#ffbd2e]"></span>
            <span class="h-2.5 w-2.5 rounded-full bg-[#27c93f]"></span>
            <span class="ml-2 text-xs text-bone/50">~ sftp</span>
          </div>
          <div class="flex items-center justify-between gap-2 px-3 py-3">
            <code class="!bg-transparent text-blood break-all">{{ deepLink }}</code>
            <Button
              icon="pi pi-copy"
              severity="secondary"
              variant="text"
              aria-label="复制连接链接"
              @click="copy(deepLink, toast)"
            />
          </div>
        </div>
      </section>
    </div>

    <footer class="relative">
      <GlobalFooter />
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

import { useToast } from 'primevue/usetoast'

import { openExternal } from '@/tauri'
import { copy } from '@/utils'

defineOptions({
  name: 'SftpPage',
})

const toast = useToast()

// 连接地址直接用当前网页的 http host；端口是 SFTPGo 的映射端口
const sftpHost = window.location.hostname || 'localhost'
const sftpPort = '13514'
const sftpUser = '<SummonAuth用户名>'
const sftpPassword = '<SummonAuth密码>'

const deepLink = computed(() => `sftp://${sftpUser}:${sftpPassword}@${sftpHost}:${sftpPort}`)

const clients = [
  {
    name: 'WinSCP',
    url: 'https://winscp.net/',
    desc: 'Windows 首选，免费开源，支持 SFTP / SCP，拖拽上传即可',
    platform: 'Windows',
  },
  {
    name: 'FileZilla Client',
    url: 'https://filezilla-project.org/',
    desc: '跨平台，配置简单，支持拖拽队列上传',
    platform: 'Windows / macOS / Linux',
  },
  {
    name: 'Cyberduck',
    url: 'https://cyberduck.io/',
    desc: '界面清爽，支持书签与快速连接',
    platform: 'macOS / Windows',
  },
]

const connectionRows = [
  { label: '主机 Host', value: sftpHost, placeholder: false },
  { label: '端口 Port', value: sftpPort, placeholder: false },
  { label: '用户名 Username', value: sftpUser, placeholder: true },
  { label: '密码 Password', value: sftpPassword, placeholder: true },
]

function openClient(url: string) {
  void openExternal(url)
}

function onDeepLinkClick() {
  toast.add({
    severity: 'info',
    summary: '正在唤起 SFTP 客户端',
    detail: '如果没有任何反应，请确认已安装 WinSCP / FileZilla 等 SFTP 客户端。',
    life: 4000,
  })
}
</script>
