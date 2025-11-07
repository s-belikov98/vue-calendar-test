<template>
  <main class="app">
    <section v-for="(data, i) in calendarsData" :key="i">
      <select v-model="data.locale">
        <option
          v-for="{ title, value } in localesList"
          :value
          v-text="title"
        />
      </select>
      <VueCalendar
        :date="data.date"
        :locale="data.locale"
      />
    </section>
  </main>
</template>

<script setup>
import { ref } from 'vue';
import VueCalendar from '@/components/VueCalendar.vue';

const calendarsData = ref([
  { locale: 'en', date: '2018-07-10' },
  { locale: 'fr', date: '2020-05-18' },
  { locale: 'ru' },
]);

const localesList = [
  { title: 'English', value: 'en' },
  { title: 'Русский', value: 'ru' },
  { title: 'Français', value: 'fr' },
];
</script>

<style lang="scss" scoped>
.app {
  display: flex;
  align-items: flex-start;
  gap: 20px;
  padding: 2rem;

  select {
    width: 100%;
    margin-bottom: 20px;
  }
}
</style>
