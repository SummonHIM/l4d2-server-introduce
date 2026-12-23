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
          不想装客户端也可以用系统自带的终端，见下面的
          <span class="text-bone">终端传图</span>。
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

        <div class="mt-6 flex flex-wrap items-center gap-3">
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
      </section>

      <section class="mb-6 rounded-lg border border-white/10 bg-black/40 p-6">
        <h2 class="text-xl font-semibold text-bone mb-4">
          <span class="text-blood mr-2">高级</span>终端传图
        </h2>

        <p class="text-sm text-bone/70 mb-3">
          打开终端（Windows 用 PowerShell / cmd，macOS 用「终端」），先 cd 到地图文件所在目录，然后登录：
        </p>

        <div class="rounded-md border border-black/60 bg-[#101010] shadow-inner font-mono">
          <div class="flex items-center gap-1.5 border-b border-black/60 bg-[#161616] px-3 py-2">
            <span class="h-2.5 w-2.5 rounded-full bg-[#ff5f56]"></span>
            <span class="h-2.5 w-2.5 rounded-full bg-[#ffbd2e]"></span>
            <span class="h-2.5 w-2.5 rounded-full bg-[#27c93f]"></span>
            <span class="ml-2 text-xs text-bone/50">~ terminal</span>
          </div>
          <div class="flex items-center justify-between gap-2 px-3 py-3">
            <code class="!bg-transparent text-blood break-all">{{ sftpCommand }}</code>
            <Button
              icon="pi pi-copy"
              severity="secondary"
              variant="text"
              aria-label="复制 sftp 登录命令"
              @click="copy(sftpCommand, toast)"
            />
          </div>
        </div>

        <ol class="mt-4 list-decimal list-inside space-y-2 text-bone/80">
          <li>输入上面的命令，按提示输入你的 SummonAuth 密码（输入时不会显示字符）。</li>
          <li>登录成功后进入 <code>sftp&gt;</code> 提示符，用下面的命令传文件：</li>
        </ol>

        <div class="mt-3 divide-y divide-white/10 rounded-md border border-white/10 bg-black/40 text-sm">
          <div
            v-for="cmd in sftpCommands"
            :key="cmd.cmd"
            class="flex flex-col gap-1 px-4 py-2 sm:flex-row sm:items-center sm:gap-4"
          >
            <code class="w-fit shrink-0 select-all">{{ cmd.cmd }}</code>
            <span class="text-bone/60">{{ cmd.desc }}</span>
          </div>
        </div>

        <p class="mt-3 text-sm text-bone/60">
          例：上传地图 <code>c1m1_hotel.vpk</code> → <code>put c1m1_hotel.vpk</code>，
          看到 100% 后 <code>bye</code> 退出即可。
        </p>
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

// 连接地址直接用当前网页的 http host；端口优先读 env，没配就回退 13514
const sftpHost = window.location.hostname || 'localhost'
const sftpPort = String(import.meta.env.VITE_SFTP_PORT || '13514')
const sftpUser = '<SummonAuth用户名>'
const sftpPassword = '<SummonAuth密码>'

// 深链接只带 host:port，用户名密码由客户端自己弹框输入
const deepLink = computed(() => `sftp://${sftpHost}:${sftpPort}`)

const sftpCommand = computed(() => `sftp -P ${sftpPort} ${sftpUser}@${sftpHost}`)

const sftpCommands = [
  { cmd: 'put 地图.vpk', desc: '上传本地文件到服务器 addons 目录' },
  { cmd: 'ls', desc: '查看服务器上的文件（普通账号只能看到 .vpk）' },
  { cmd: 'get 地图.vpk', desc: '把服务器上的文件下载到本地' },
  { cmd: 'cd 目录名', desc: '切换服务器上的目录（/ 就是 addons）' },
  { cmd: 'bye', desc: '退出 sftp 会话' },
]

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
