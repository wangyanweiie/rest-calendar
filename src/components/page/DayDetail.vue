<script setup lang="ts">
import type { DayInfo } from '../../lib/schedule';

interface Props {
  /**
   * 当前选中的日期，没有选中时显示提示
   */
  day: DayInfo | null;

  /**
   * 本地今天，用来标出「今天」
   */
  today: string;
}

defineProps<Props>();

const emit = defineEmits<{
  /**
   * 点击标注，让父组件打开编辑弹窗
   */
  edit: [iso: string];
}>();
</script>

<template>
  <div class="detail">
    <template v-if="day">
      <span class="d-date">{{ day.iso }}</span>
      <span class="d-week">{{ day.weekdayLabel }}</span>
      <span v-if="day.lunarFull" class="d-lunar">农历{{ day.lunarFull }}</span>
      <span class="pill" :class="day.isWork ? 'work' : 'rest'">
        {{ day.isWork ? '上班' : '休息' }}
      </span>
      <span v-if="day.restOnWeekend" class="pill red">休息日与周末重合 · 已标红</span>
      <span v-else-if="day.weekend" class="pill">周末</span>
      <!-- prettier-ignore -->
      <span v-if="day.holiday" class="pill gold">
        {{ day.holiday.name }}{{ day.isStatutory ? ' · 法定节假日' : ' · 假期（调休）' }}
      </span>
      <span v-if="day.makeup" class="pill dark">{{ day.makeup }} 上班</span>
      <span v-if="day.solarBirthdays.length" class="pill solar">公历生日</span>
      <span v-if="day.lunarBirthdays.length" class="pill lunar">农历生日</span>
      <span v-if="day.meeting" class="pill meet">见面</span>
      <span v-if="day.overtime" class="pill ot">加班</span>
      <span v-if="day.leave" class="pill leave">请假</span>
      <span v-if="day.note" class="pill note">备注：{{ day.note }}</span>
      <span v-if="day.iso === today" class="pill red">今天</span>
      <span class="d-note">
        循环第 {{ day.cycleIndex }} / 5 天
        <template v-if="day.holiday && day.isWork">· 法定节假日当天仍按上二休三上班</template>
        <template v-if="day.makeup && day.isRest">· 官方调休上班，与上二休三休息日冲突</template>
      </span>
      <button class="detail__edit" type="button" @click="emit('edit', day.iso)">标注</button>
    </template>
    <span v-else class="detail-hint">点击日期查看详情，再点「标注」写备注</span>
  </div>
</template>
