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
   * 公历生日当天的周岁，没有公历生日时为空
   */
  solarAge: number | null;

  /**
   * 这一次对应的农历生日，范围内没有时为空
   */
  lunar: DayInfo | null;

  /**
   * 农历生日当天的周岁，没有农历生日时为空
   */
  lunarAge: number | null;
}

export interface DatedNote {
  /**
   * 公历日期
   */
  iso: string;

  /**
   * 这一天的说明
   */
  label: string;

  /**
   * 周几
   */
  weekdayLabel: string;
}

interface Props {
  /**
   * 每人一行，左列公历生日，右列农历生日
   */
  rows: BirthdayRow[];

  /**
   * 和生日排在同一组里的一次性日期
   */
  notes: DatedNote[];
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
  <div v-if="notes.length || rows.length" class="birthdays">
    <h2>重要时刻</h2>
    <div class="birthdays__pair">
      <div v-for="note in notes" :key="note.iso" class="birthdays__row birthdays__row--static">
        <span class="d">{{ note.iso }}</span>
        <span class="t">{{ note.label }}</span>
        <span class="s">{{ note.weekdayLabel }}</span>
      </div>
      <template v-for="row in rows" :key="row.key">
        <button
          v-if="row.solar"
          class="birthdays__row"
          type="button"
          @click="emit('jump', row.solar.year, row.solar.month)"
        >
          <span class="d">{{ row.solar.iso }}</span>
          <span class="t">
            {{ row.solarAge }}岁公历生日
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
            {{ row.lunarAge }}岁农历生日
            <template v-if="row.lunar.lunarFull">· {{ row.lunar.lunarFull }}</template>
          </span>
          <span class="s">{{ row.lunar.weekdayLabel }}</span>
        </button>
        <span v-else class="birthdays__row birthdays__row--empty">范围内无农历生日</span>
      </template>
    </div>
  </div>
</template>
