<script setup lang="ts">
import type { DayInfo } from '../../lib/schedule';

export interface BirthdayRow {
  /**
   * 列表键，同一个人的第几次生日
   */
  key: string;

  /**
   * 内部名字，页面上不展示
   */
  name: string;

  /**
   * 这一次对应的公历生日，范围内没有时为空
   */
  solar: DayInfo | null;

  /**
   * 这一次对应的农历生日，范围内没有时为空
   */
  lunar: DayInfo | null;
}

interface Props {
  /**
   * 每人一行，左列公历生日，右列农历生日
   */
  rows: BirthdayRow[];
}

defineProps<Props>();

const emit = defineEmits<{
  /**
   * 点击某次生日，让父组件把月历跳到对应月份
   */
  jump: [year: number, month: number];
}>();
</script>

<template>
  <div v-if="rows.length" class="birthdays">
    <h2>每年单独标注</h2>
    <div v-for="row in rows" :key="row.key" class="birthdays__pair">
      <button
        v-if="row.solar"
        class="birthdays__row"
        type="button"
        @click="emit('jump', row.solar.year, row.solar.month)"
      >
        <span class="d">{{ row.solar.iso }}</span>
        <span class="t">
          公历生日
          <template v-if="row.solar.lunarFull">· {{ row.solar.lunarFull }}</template>
        </span>
        <span class="s">{{ row.solar.weekdayLabel }}</span>
      </button>
      <span v-else class="birthdays__row birthdays__row--empty">范围内无公历生日</span>
      <button
        v-if="row.lunar"
        class="birthdays__row"
        type="button"
        @click="emit('jump', row.lunar.year, row.lunar.month)"
      >
        <span class="d">{{ row.lunar.iso }}</span>
        <span class="t">
          农历生日
          <template v-if="row.lunar.lunarFull">· {{ row.lunar.lunarFull }}</template>
        </span>
        <span class="s">{{ row.lunar.weekdayLabel }}</span>
      </button>
      <span v-else class="birthdays__row birthdays__row--empty">范围内无农历生日</span>
    </div>
  </div>
</template>
