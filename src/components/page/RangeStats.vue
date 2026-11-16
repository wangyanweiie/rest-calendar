<script setup lang="ts">
export interface StatItem {
  /**
   * 统计名称
   */
  label: string;

  /**
   * 统计数字
   */
  value: number;

  /**
   * 数字下面的补充说明
   */
  note: string;

  /**
   * 颜色修饰，hot 或 gold
   */
  tone: string;
}

interface Props {
  /**
   * 父组件算好的统计项
   */
  items: StatItem[];
}

defineProps<Props>();
</script>

<template>
  <div class="stats">
    <div v-for="item in items" :key="item.label" class="stat" :class="item.tone">
      <div class="label">{{ item.label }}</div>
      <div class="value">{{ item.value }}</div>
      <div class="note">{{ item.note }}</div>
    </div>
  </div>
</template>
