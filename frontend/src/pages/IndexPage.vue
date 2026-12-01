

<template>
  <q-page padding>
    <div class="text-h4 q-mb-md">
      Version Control + Docker Demo (Quasar)
    </div>

    <q-card class="q-mb-md">
      <q-card-section>
        <div class="text-h6">Git Workflow (ตัวอย่างขั้นตอนทำงาน)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(step, index) in gitSteps" :key="index">
            <q-item-section avatar>
              <q-badge>{{ index + 1 }}</q-badge>
            </q-item-section>
            <q-item-section>
              <q-item-label>{{ step.title }}</q-item-label>
              <q-item-label caption>{{ step.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card>
      <q-card-section>
        <div class="text-h6">Docker Concepts (สรุปสั้น ๆ)</div>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(item, index) in dockerItems" :key="index">
            <q-item-section>
              <q-item-label>{{ item.title }}</q-item-label>
              <q-item-label caption>{{ item.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>

    <q-card>
  <q-card-section>
    <div class="text-h6">ข้อมูลจาก Express API</div>

    <q-spinner v-if="loading" color="primary" size="2em" aria-label="กำลังโหลด" />
    <q-banner v-else-if="apiError" class="bg-red-1 text-red-9" role="alert">
      {{ apiError }}
    </q-banner>
    <q-list v-else-if="apiData" bordered separator class="q-mt-sm">
      <q-item>
        <q-item-section>
          <q-item-label>{{ apiData.mataData.title }}</q-item-label>
          <q-item-label caption>{{ apiData.mataData.detail.code }}</q-item-label>
          <q-item-label caption>{{ apiData.mataData.detail.name }}</q-item-label>
        </q-item-section>
      </q-item>
      <q-item v-for="item in [apiData.git, apiData.docker]" :key="item.title">
        <q-item-section>
          <q-item-label>{{ item.title }}</q-item-label>
          <q-item-label caption>{{ item.detail }}</q-item-label>
        </q-item-section>
      </q-item>
    </q-list>

    <q-btn
      class="q-mt-md"
      color="primary"
      label="โหลดข้อมูลใหม่"
      :disable="loading"
      @click="fetchData"
    />
  </q-card-section>
</q-card>

    <div class="text-h4 q-mb-md">
      LAB 1.1 homework: Git Workflow + Docker Compose (ตัวอย่างการบ้าน)
    </div>
    <div class="text-h4 q-mb-md">
      Docker Compose Commands (ตัวอย่างคำสั่ง)
    </div>
    <q-card>
      <q-card-section>
        <q-list bordered separator class="q-mt-sm">
          <q-item v-for="(cmd, index) in dockerComposeCommands" :key="index">
            <q-item-section>
              <q-item-label>{{ cmd.title }}</q-item-label>
              <q-item-label caption>{{ cmd.detail }}</q-item-label>
            </q-item-section>
          </q-item>
        </q-list>
      </q-card-section>
    </q-card>
  </q-page>
</template>

<script setup lang="ts">

import { onMounted, ref } from 'vue'
import axios from 'axios'


const gitSteps = [
  {
    title: 'แก้โค้ด Quasar ใน src/',
    detail: 'เพิ่มหน้า / component ใหม่ เช่น IndexPage.vue, Layout ต่าง ๆ',
  },
  {
    title: 'ตรวจสอบสถานะไฟล์',
    detail: 'ใช้คำสั่ง `git status` ดูว่าไฟล์ไหนเปลี่ยนแปลงบ้าง',
  },
  {
    title: 'เพิ่มไฟล์เข้า staging',
    detail: 'จากรากโปรเจกต์ ใช้ git add frontend/src/pages/IndexPage.vue',
  },
  {
    title: 'สร้าง commit พร้อมข้อความแบบ Conventional Commits',
    detail: 'เช่น `feat: add Git workflow demo page`',
  },
  {
    title: 'push ขึ้น GitHub',
    detail: 'ใช้ git push -u origin feature/quasar-demo แล้วเปิด Pull Request',
  },
]

const dockerItems = [
  {
    title: 'Image',
    detail: 'แพ็กเกจที่มีไฟล์และการตั้งค่าที่ใช้สร้าง container เช่น image ที่รวม Quasar SPA กับ Nginx',
  },
  {
    title: 'Container',
    detail: 'อินสแตนซ์ที่สร้างจาก image เช่น container ที่รัน Nginx เพื่อเสิร์ฟไฟล์ Quasar',
  },
  {
    title: 'Volume',
    detail: 'เก็บข้อมูลให้คงอยู่แยกจากวงจรชีวิตของ container เช่น ไฟล์อัปโหลดของ backend',
  },
  {
    title: 'Network',
    detail: 'ให้บริการใน Docker ติดต่อกันได้ เช่น Nginx ส่งต่อคำขอไปยัง Express',
  },
]

const dockerComposeCommands = [
  {
    title: 'docker compose config',
    detail: 'ตรวจสอบความถูกต้องของไฟล์ docker-compose.yml',
  },
  {
    title: 'docker compose up -d',
    detail: 'สร้างและรัน container ตามที่กำหนดใน docker-compose.yml',
  },
  {
    title: 'docker compose ps',
    detail: 'แสดงสถานะของ container ที่รันอยู่',
  },
  {
    title: 'docker compose down',
    detail: 'หยุดและลบ container, network, volume ที่สร้างโดย docker-compose',
  },
  {
    title: 'curl -I http://localhost:8080/',
    detail: 'ตรวจสอบว่า Quasar SPA ถูกเสิร์ฟโดย Nginx หรือไม่ (ควรได้ HTTP/1.1 200 OK)',
  }

]
interface ApiResponse {
  mataData: {
    title: string
    detail: {
      code: string
      name: string
    }
  }
  git: {
    title: string
    detail: string
  }
  docker: {
    title: string
    detail: string
  }
}
const apiData = ref(<ApiResponse | null>(null))
const loading = ref(false)
const apiError = ref('')

async function fetchData() {
  loading.value = true
  apiError.value = ''

  try {
    const { data } = await axios.get<ApiResponse>('/api/demo', { timeout: 5000 })
    apiData.value = data
  } catch {
    apiError.value = 'โหลดข้อมูลจาก Express API ไม่สำเร็จ ลองกดโหลดข้อมูลใหม่'
  } finally {
    loading.value = false
  }
}

onMounted(fetchData)
</script>
