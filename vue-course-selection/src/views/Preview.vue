<template>
  <div class="container">
    <header class="toolbar">
      <Button label="← 返回选课" text @click="goBack" />
    </header>

    <LoadingOverlay :show="store.loading" />
    <Message v-if="store.error" severity="error" :closable="false">
      {{ store.error }}
      <Button label="重试" @click="store.loadCourses()" />
    </Message>
    <main v-else-if="store.semester">
      <div class="grid">
        <div class="col-12">
          <SelectedSchedule />
        </div>
        <div class="col-12">
          <SelectedCourses />
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { onMounted } from 'vue';
import LoadingOverlay from '@/components/LoadingOverlay.vue';
import { useRouter } from 'vue-router';
import { useCourseStore } from '@/store/courseStore';
import SelectedCourses from '@/components/SelectedCourses.vue';
import SelectedSchedule from '@/components/SelectedSchedule.vue';
import Button from 'primevue/button';

const router = useRouter();
const store = useCourseStore();
onMounted(() => {
  if (!store.originalCourses.length && !store.loading) store.loadCourses();
});

function goBack() { router.push('/'); }
</script>

<style scoped>
.container { max-width: 1400px; margin: 0 auto; padding: 0 15px; min-height: 100vh; display: flex; flex-direction: column; }
.toolbar { display: flex; align-items: center; gap: 0.5rem; padding: 1rem 0; }
.spacer { flex: 1; }
main { flex: 1; display: flex; flex-direction: column; }
</style>


