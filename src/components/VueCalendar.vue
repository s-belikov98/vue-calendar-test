<template>
  <div class="calendar">
    <div class="calendar__header">
      <button @click="prevMonth">◀</button>
      {{ title() }}
      <button @click="nextMonth">▶</button>
    </div>
    <ul class="calendar__days">
      <li
        v-for="day in weekDaysList"
        :key="day"
        v-text="day"
      />
    </ul>
    <ul class="calendar__list">
      <li
        v-for="({ day, date }, i) in datesList"
        :key="`${i}-${date}`"
        :class="{ selected: date === curDate }"
        v-text="day"
        @click="selectDate(date)"
      />
    </ul>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';
import { weekdayNames, monthNames } from '@/utils/calendarData';

import dayjs from 'dayjs';

const props = defineProps({
  locale: {
    type: String,
    default: 'en',
  },
  date: {
    type: String,
    default: '',
  },
});

const curDate = ref(null);
const curMonth = ref(null);
const datesList = ref([]);

const weekDaysList = computed(() => {
  return weekdayNames[props.locale] ?? weekdayNames.en;
});

const title = (() => {
  const months = monthNames[props.locale] ?? monthNames.en;
  const { month, year } = extractCurMonthParts();
  return `${months[month]} ${year}`;
});

function prevMonth() {
  curMonth.value = curMonth.value.subtract(1, 'month');
}

function nextMonth() {
  curMonth.value = curMonth.value.add(1, 'month');
}

function selectDate(date) {
  curDate.value = date;
  alert(`Selected ${date}`);
}

function fillDatesList(daysCount) {
  const weekStart = curMonth.value.startOf('month').day();

  const emptyDays = weekStart === 0
    ? []
    : Array(weekStart).fill(-1, 0, weekStart);

  const monthDays = [
    ...emptyDays,
    ...Array(daysCount).keys(),
  ];

  const { year, month } = extractCurMonthParts();

  datesList.value = monthDays.map(d => {
    const day = d + 1;
    return {
      day: day === 0 ? '' : day,
      date: `${year}-${month}-${day}`,
    };
  });
}

function extractCurMonthParts() {
  const year = curMonth.value?.year();
  const month = curMonth.value?.month();
  return { year, month };
}

watch(curMonth, () => {
  fillDatesList(curMonth.value.daysInMonth());
});

onMounted(() => {
  const initDate = props.date ? dayjs(props.date) : dayjs();
  curDate.value = `${initDate.year()}-${initDate.month()}-${initDate.date()}`;
  curMonth.value = initDate;
});
</script>

<style lang="scss" scoped>
$border-color: #cbcbcb;
$border-radius: 4px;
$list-item-size: 30px;
$list-item-padding: 4px;

.calendar {
  width: 250px;
  border: 1px solid $border-color;
  border-radius: $border-radius;
  font-size: 14px;
  text-align: center;

  &__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid $border-color;
    padding: 5px 10px;

    button {
      padding: 2px;
      cursor: pointer;
      background-color: transparent;
      border: none;
      outline: none;
    }
  }

  &__days,
  &__list {
    display: grid;
    gap: 4px;
    grid-template-columns: repeat(7, $list-item-size);
    padding: $list-item-padding;
    list-style-type: none;

    li {
      padding: $list-item-padding;
    }
  }

  &__days {
    font-size: 12px;
    font-weight: 500;
  }

  &__list {
    user-select: none;

    li {
      height: $list-item-size;
      border: 1px solid transparent;
      border-radius: $border-radius;
      transition: border-color 0.2s;

      &:not(:empty) {
        cursor: pointer;

        &:hover,
        &.selected {
          border-color: #0064c8;
        }
      }
    }
  }
}
</style>