<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import BirthdayList from './components/page/BirthdayList.vue';
import DayDetail from './components/page/DayDetail.vue';
import RangeStats from './components/page/RangeStats.vue';
import RestCalendar from './components/RestCalendar.vue';
import ScheduleBoards from './components/page/ScheduleBoards.vue';
import { buildICS, downloadText } from './lib/ics';
import {
  STORAGE_KEY,
  exportMarks,
  loadMarks,
  mergeMarks,
  parseMarksImport,
  saveMarks,
  type MarkMap,
} from './lib/marks';
import { parseISO, todayISO, WEEK_LABEL } from './lib/dates';
import { ANNUAL_BIRTHDAYS, birthdayAge, solarToLunar } from './lib/lunar';
import { getDays, getHolidayPeriods, getSummary, groupByCycle, type DayInfo } from './lib/schedule';

/**
 * 静态资源前缀，二维码用它拼地址
 */
const baseUrl = import.meta.env.BASE_URL;

/**
 * 默认排班起点
 */
const DEFAULT_START = '2026-09-30';

/**
 * 默认排班终点
 */
const DEFAULT_END = '2027-12-31';

/**
 * 上二休三循环的第一天
 */
const CYCLE_START = '2026-09-30';

/**
 * 当前范围起点
 */
const start = ref(DEFAULT_START);

/**
 * 当前范围终点
 */
const end = ref(DEFAULT_END);

/**
 * 本机保存的备注、见面、加班和请假
 */
const marks = ref<MarkMap>({});

/**
 * 首次从本地读完之后才允许写回
 */
const marksReady = ref(false);

/**
 * 详情条正在展示的那一天
 */
const selected = ref<DayInfo | null>(null);

/**
 * 导入导出后的提示文案
 */
const notice = ref('');

/**
 * 提示是否为错误
 */
const noticeError = ref(false);

/**
 * 标题旁的说明，点外面时收起
 */
const tipRef = ref<HTMLDetailsElement | null>(null);

/**
 * 窄屏工具栏里收起的操作
 */
const moreRef = ref<HTMLDetailsElement | null>(null);

/**
 * 页脚节假日依据是否已展开
 */
const footnoteOpen = ref(false);

/**
 * 月历实例，用来跳月和打开标注弹窗
 */
const calendarRef = ref<{
  goToMonth: (year: number, month: number) => void;
  openDialog: (iso: string) => void;
} | null>(null);

/**
 * 传给排班计算的当前范围和标记
 */
const schedule = computed(() => ({
  start: start.value,
  end: end.value,
  cycleStart: CYCLE_START,
  workDays: 2,
  restDays: 3,
  marks: marks.value,
}));

/**
 * 范围内的天数统计
 */
const summary = computed(() => getSummary(schedule.value));

/**
 * 范围内的每一天
 */
const days = computed(() => getDays(schedule.value));

/**
 * 本地今天，用来把已经过去的撞周末休息日标淡
 */
const today = computed(() => todayISO());

/**
 * 同一轮撞周末的休息日放在同一行
 */
const redRows = computed(() =>
  groupByCycle(
    days.value.filter((day) => day.restOnWeekend),
    schedule.value.cycleStart,
    schedule.value.workDays + schedule.value.restDays,
  ),
);

/**
 * 范围内的法定节假日区间
 */
const periods = computed(() => getHolidayPeriods(start.value, end.value));

/**
 * 范围内的调休上班日
 */
const makeups = computed(() => days.value.filter((day) => day.makeup));

/**
 * 和生日排在同一组的一次性日期，不随排班范围变化
 */
const datedNotes = [
  { iso: '2026-05-10', label: '初次联系' },
  { iso: '2026-06-06', label: '初次见面' },
].map((item) => ({
  ...item,
  weekdayLabel: WEEK_LABEL[parseISO(item.iso).getUTCDay()],
}));

/**
 * 每人一行，左列公历生日，右列农历生日，并标出周岁
 */
const birthdayRows = computed(() =>
  ANNUAL_BIRTHDAYS.flatMap((person) => {
    const solar = days.value.filter((day) => day.solarBirthdays.includes(person.name));
    const lunar = days.value.filter((day) => day.lunarBirthdays.includes(person.name));
    const count = Math.max(solar.length, lunar.length);
    return Array.from({ length: count }, (_, index) => {
      const solarDay = solar[index] ?? null;
      const lunarDay = lunar[index] ?? null;
      const lunarYear = lunarDay ? solarToLunar(lunarDay.iso)?.year : undefined;
      return {
        key: `${person.name}-${solarDay?.iso ?? lunarDay?.iso ?? index}`,
        name: person.name,
        solar: solarDay,
        solarAge: solarDay ? birthdayAge(person.birthYear, solarDay.year) : null,
        lunar: lunarDay,
        lunarAge: lunarYear === undefined ? null : birthdayAge(person.birthYear, lunarYear),
      };
    });
  }),
);

/**
 * 详情下方的六项统计
 */
const stats = computed(() => [
  {
    label: '总天数',
    value: summary.value.total,
    note: `${start.value} → ${end.value}`,
    tone: '',
  },
  {
    label: '上班',
    value: summary.value.work,
    note: `其中周末上班 ${summary.value.weekendWork} 天`,
    tone: '',
  },
  {
    label: '休息',
    value: summary.value.rest,
    note: `占 ${summary.value.total ? Math.round((summary.value.rest / summary.value.total) * 100) : 0}%`,
    tone: '',
  },
  {
    label: '休息日与周末重合',
    value: summary.value.redOnWeekend,
    note: '红色高亮',
    tone: 'hot',
  },
  {
    label: '法定节假日',
    value: summary.value.statutoryDays,
    note: `官方假期共 ${summary.value.holidayPeriodDays} 天`,
    tone: 'gold',
  },
  { label: '调休上班', value: summary.value.makeupDays, note: '需正常上班', tone: '' },
]);

/**
 * 标记变化后写回本机，初次加载时不写
 */
watch(marks, (value) => {
  if (marksReady.value) saveMarks(value);
});

/**
 * 应用新的起止日期，起点晚于终点时把终点对齐到起点
 */
function applyRange(nextStart: string, nextEnd: string) {
  if (nextStart && nextEnd && nextStart > nextEnd) nextEnd = nextStart;
  start.value = nextStart;
  end.value = nextEnd;
}

/**
 * 保存某一天的备注和三个开关
 */
function onSave(iso: string, note: string, overtime: boolean, meeting: boolean, leave: boolean) {
  marks.value = { ...marks.value, [iso]: { note, overtime, meeting, leave } };
  refreshSelected(iso);
}

/**
 * 删掉某一天的备注和开关
 */
function onClear(iso: string) {
  const next = { ...marks.value };
  delete next[iso];
  marks.value = next;
  refreshSelected(iso);
}

/**
 * 正在查看的那一天被改过时，用新数据刷新详情
 */
function refreshSelected(iso: string) {
  if (selected.value?.iso === iso) {
    selected.value = days.value.find((day) => day.iso === iso) ?? selected.value;
  }
}

/**
 * 单击日期后展示当天详情
 */
function selectDay(day: DayInfo) {
  selected.value = day;
}

/**
 * 把月历跳到指定年月，并滚回月历
 */
function jump(year: number, month: number) {
  calendarRef.value?.goToMonth(year, month);
  document.querySelector('.cal')?.scrollIntoView({ behavior: 'smooth', block: 'start' });
}

/**
 * 跳到本月
 */
function goToday() {
  const now = new Date();
  jump(now.getFullYear(), now.getMonth() + 1);
}

/**
 * 导出当前范围的休息日历
 */
function exportIcs() {
  downloadText('上二休三休息日历.ics', buildICS(days.value, 2, 3), 'text/calendar;charset=utf-8');
}

/**
 * 导出本机备注
 */
function exportJson() {
  const stamp = todayISO().replace(/-/g, '');
  downloadText(`rest-calendar-marks-${stamp}.json`, exportMarks(marks.value), 'application/json');
  showNotice('已导出当前浏览器里的备注');
}

/**
 * 从 JSON 文件合并备注，同一天以文件为准
 */
async function importJson(event: Event) {
  const input = event.target as HTMLInputElement;
  const file = input.files?.[0];
  input.value = '';
  if (!file) return;
  try {
    const incoming = parseMarksImport(await file.text());
    marks.value = mergeMarks(marks.value, incoming);
    showNotice(`已导入 ${Object.keys(incoming).length} 天，同日期以文件为准`);
  } catch (error) {
    showNotice(error instanceof Error ? error.message : '导入失败', true);
  }
}

/**
 * 在工具栏下方显示一条提示
 */
function showNotice(text: string, error = false) {
  notice.value = text;
  noticeError.value = error;
}

/**
 * 其他标签页改了备注时，同步到当前页
 */
function onStorage(event: StorageEvent) {
  if (event.key === STORAGE_KEY) marks.value = loadMarks();
}

/**
 * 点说明外面时收起
 */
function closeDetailsOutside(el: HTMLDetailsElement | null, event: MouseEvent) {
  if (!el?.open) return;
  if (event.target instanceof Node && el.contains(event.target)) return;
  el.open = false;
}

/**
 * 点说明或「更多」外面时收起
 */
function onDocClick(event: MouseEvent) {
  closeDetailsOutside(tipRef.value, event);
  closeDetailsOutside(moreRef.value, event);
}

/**
 * 选完一项后收起窄屏里的「更多」
 */
function onMoreClick(event: MouseEvent) {
  const target = event.target;
  if (!(target instanceof Element) || !target.closest('button, label')) return;
  if (moreRef.value) moreRef.value.open = false;
}

/**
 * 读本地备注，并接上跨标签页同步
 */
onMounted(() => {
  marks.value = loadMarks();
  marksReady.value = true;
  const query = new URLSearchParams(location.search);
  const queryStart = query.get('start');
  const queryEnd = query.get('end');
  if (queryStart && queryEnd) applyRange(queryStart, queryEnd);
  window.addEventListener('storage', onStorage);
  document.addEventListener('click', onDocClick);
});

/**
 * 离开页面时卸掉跨标签页同步
 */
onUnmounted(() => {
  window.removeEventListener('storage', onStorage);
  document.removeEventListener('click', onDocClick);
});
</script>

<template>
  <div class="page">
    <header class="top">
      <h1>
        上二休三 · 休息日历
        <details ref="tipRef" class="tip">
          <summary aria-label="排班说明">
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <circle cx="12" cy="12" r="9" />
              <path d="M12 11v6" />
              <circle cx="12" cy="7.5" r="0.8" fill="currentColor" stroke="none" />
            </svg>
          </summary>
          <!-- prettier-ignore -->
          <p class="sub">
            排班规则：每 5 天循环「上班 2 天 → 休息 3 天」。休息日若落在周六 / 周日
            <b style="color: #ef4444">标红</b>， 并额外标注<b style="color: #b45309">法定节假日</b>与<b>调休上班</b>日。 每一天显示农历。
            <b>点日期后再点「标注」</b>可写备注，并用开关标注见面、加班或请假。电脑上也可以双击或右键日期。这三个标记只加角标，不盖住休息日原来的颜色。记录保存在这台浏览器里。
          </p>
        </details>
      </h1>
    </header>

    <div class="panel">
      <label class="field">
        起始
        <input v-model="start" type="date" @change="applyRange(start, end)" />
      </label>
      <label class="field">
        截止
        <input v-model="end" type="date" @change="applyRange(start, end)" />
      </label>
      <button class="btn desk" type="button" @click="applyRange(DEFAULT_START, DEFAULT_END)">
        重置
      </button>
      <button
        class="btn desk"
        type="button"
        title="截止到 2027-02-06（春节当天）"
        @click="applyRange(DEFAULT_START, '2027-02-06')"
      >
        只到春节
      </button>
      <button
        class="btn desk"
        type="button"
        title="只看 2027-01-01 ~ 2027-12-31"
        @click="
          applyRange('2027-01-01', '2027-12-31');
          jump(2027, 1);
        "
      >
        2027全年
      </button>
      <button class="btn" type="button" @click="goToday">回到今天</button>
      <div class="spacer"></div>
      <button class="btn desk" type="button" @click="exportJson">导出备注</button>
      <label class="btn file-btn desk">
        导入备注
        <input type="file" accept="application/json,.json" @change="importJson" />
      </label>
      <button class="btn primary desk" type="button" @click="exportIcs">导出 .ics</button>
      <details ref="moreRef" class="more">
        <summary class="btn more__summary">更多</summary>
        <div class="more__list" @click="onMoreClick">
          <button class="btn" type="button" @click="applyRange(DEFAULT_START, DEFAULT_END)">
            重置
          </button>
          <button
            class="btn"
            type="button"
            title="截止到 2027-02-06（春节当天）"
            @click="applyRange(DEFAULT_START, '2027-02-06')"
          >
            只到春节
          </button>
          <button
            class="btn"
            type="button"
            title="只看 2027-01-01 ~ 2027-12-31"
            @click="
              applyRange('2027-01-01', '2027-12-31');
              jump(2027, 1);
            "
          >
            2027全年
          </button>
          <button class="btn" type="button" @click="exportJson">导出备注</button>
          <label class="btn file-btn">
            导入备注
            <input type="file" accept="application/json,.json" @change="importJson" />
          </label>
          <button class="btn primary" type="button" @click="exportIcs">导出 .ics</button>
        </div>
      </details>
    </div>
    <p v-if="notice" class="notice" :class="{ error: noticeError }">
      {{ notice }}
    </p>

    <RestCalendar
      ref="calendarRef"
      :start="start"
      :end="end"
      :cycle-start="CYCLE_START"
      :marks="marks"
      @select="selectDay"
      @save="onSave"
      @clear="onClear"
    />

    <DayDetail :day="selected" :today="today" @edit="calendarRef?.openDialog($event)" />

    <ScheduleBoards
      :red-rows="redRows"
      :today="today"
      :periods="periods"
      :makeups="makeups"
      @jump="jump"
    />

    <RangeStats :items="stats" />

    <BirthdayList :rows="birthdayRows" :notes="datedNotes" @jump="jump" />

    <section class="share">
      <img class="qr" :src="`${baseUrl}qrcode.png`" alt="扫码打开上二休三休息日历" />
      <div>
        <h2>手机 / 微信扫码打开</h2>
        <p>
          主地址：
          <a href="https://rest-calendar.netlify.app/">rest-calendar.netlify.app</a>
        </p>
        <p>
          备用：
          <a href="https://wangyanweiie.github.io/rest-calendar/">
            wangyanweiie.github.io/rest-calendar
          </a>
        </p>
        <p class="share-hint">
          微信里点右上角「···」→「在 Safari 中打开」，导出 .ics、翻页更完整；
          <br />
          Safari 中「分享 → 添加到主屏幕」，以后像 App 一样点开。
        </p>
      </div>
    </section>

    <footer>
      <button
        class="footnote"
        :class="{ 'footnote--open': footnoteOpen }"
        type="button"
        :aria-expanded="footnoteOpen"
        @click="footnoteOpen = !footnoteOpen"
      >
        节假日依据：国务院办公厅《关于 2026 年部分节假日安排的通知》（国办发明电〔2025〕7
        号）与《关于 2027 年部分节假日安排的通知》（2026-11-05）—— 2026 国庆 10/1–10/7（10/10
        上班）；2027 元旦 1/1–1/3；春节 2/5–2/13（9 天，1/31、2/14 上班）；清明 4/3–4/5；劳动节
        5/1–5/5（5/8 上班）；端午 6/9；中秋 9/15；国庆 10/1–10/7（9/26、10/9
        上班）。法定节假日全年共 13 天。
      </button>
    </footer>
  </div>
</template>
