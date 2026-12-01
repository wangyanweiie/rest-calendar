<script setup lang="ts">
import { nextTick, onMounted, ref, watch } from 'vue';
import type { DayInfo, HolidayPeriod } from '../../lib/schedule';

interface Props {
  /**
   * 按轮次分行的撞周末休息日
   */
  redRows: DayInfo[][];

  /**
   * 本地今天，用来把已经过去的日期标淡
   */
  today: string;

  /**
   * 范围内的法定节假日区间
   */
  periods: HolidayPeriod[];

  /**
   * 范围内的调休上班日
   */
  makeups: DayInfo[];
}

const props = defineProps<Props>();

const emit = defineEmits<{
  /**
   * 点击节假日，让父组件把月历跳到对应月份
   */
  jump: [year: number, month: number];
}>();

/**
 * 撞周末休息日列表，用来滚到第一个未过期项
 */
const chipsRef = ref<HTMLElement | null>(null);

/**
 * 把 YYYY-MM-DD 收成 M/D
 */
function md(iso: string) {
  const [, month, day] = iso.split('-');
  return `${Number(month)}/${Number(day)}`;
}

/**
 * 从区间起点取出年月，交给父组件跳转
 */
function openMonth(iso: string) {
  emit('jump', Number(iso.slice(0, 4)), Number(iso.slice(5, 7)));
}

/**
 * 把滚动条对齐到第一个没置灰的日期所在行
 */
function scrollToFirstActive() {
  const container = chipsRef.value;
  if (!container) return;
  const firstActive = container.querySelector('.date-chip:not(.date-chip--past)');
  if (!(firstActive instanceof HTMLElement)) return;
  const row = firstActive.closest('.chips__row');
  const target = row instanceof HTMLElement ? row : firstActive;
  container.scrollTop =
    target.getBoundingClientRect().top -
    container.getBoundingClientRect().top +
    container.scrollTop;
}

onMounted(() => {
  nextTick(scrollToFirstActive);
});

watch(
  () => [props.redRows, props.today],
  () => {
    nextTick(scrollToFirstActive);
  },
);
</script>

<template>
  <div class="cols">
    <div class="card">
      <h2>
        <span class="dot"></span>
        休息日与周末重合
      </h2>
      <div ref="chipsRef" class="chips">
        <span v-if="!redRows.length" class="empty">范围内没有与周末重合的休息日</span>
        <div v-for="row in redRows" :key="row[0].iso" class="chips__row">
          <span
            v-for="day in row"
            :key="day.iso"
            class="date-chip"
            :class="{ 'date-chip--past': day.iso < today }"
          >
            {{ day.iso }}
            <i>{{ day.weekdayLabel }}</i>
            <span v-if="day.meeting || day.overtime || day.leave" class="date-chip__marks">
              <em v-if="day.meeting" class="date-chip__mark date-chip__mark--meeting" title="见面">
                <span class="date-chip__mark-full">见面</span>
                <span class="date-chip__mark-short">见</span>
              </em>
              <em v-if="day.overtime" class="date-chip__mark date-chip__mark--overtime" title="加班">
                <span class="date-chip__mark-full">加班</span>
                <span class="date-chip__mark-short">加</span>
              </em>
              <em v-if="day.leave" class="date-chip__mark date-chip__mark--leave" title="请假">
                <span class="date-chip__mark-full">请假</span>
                <span class="date-chip__mark-short">请</span>
              </em>
            </span>
            <b>第 {{ day.restDayIndex }} 休息日</b>
          </span>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="hol-split">
        <section>
          <h2 class="gold">
            <span class="dot"></span>
            法定节假日
          </h2>
          <div class="hol-list">
            <button
              v-for="period in periods"
              :key="period.festival + period.start"
              class="hol-row"
              type="button"
              @click="openMonth(period.start)"
            >
              <span class="d">
                {{
                  period.start === period.end
                    ? md(period.start)
                    : `${md(period.start)} ~ ${md(period.end)}`
                }}
              </span>
              <span class="t">{{ period.festival }} · {{ period.days }} 天</span>
              <span class="s">法定 {{ period.statutory }} 天</span>
            </button>
            <span v-if="!periods.length" class="empty">范围内无法定节假日</span>
          </div>
        </section>
        <section>
          <h2>
            <span class="dot dot--makeup"></span>
            调休
          </h2>
          <div class="hol-list">
            <div v-for="day in makeups" :key="day.iso" class="hol-row makeup">
              <span class="d">{{ day.iso }}</span>
              <span class="t">{{ day.makeup }}上班</span>
              <span class="s">{{ day.weekdayLabel }}</span>
            </div>
            <span v-if="!makeups.length" class="empty">范围内无调休上班</span>
          </div>
        </section>
      </div>
    </div>
  </div>
</template>
