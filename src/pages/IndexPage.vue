<template>
  <q-page class="dashboard-page">
    <!-- ═══ Hero Header ═══ -->
    <div class="hero-header">
      <div class="hero-decor hero-decor--1"></div>
      <div class="hero-decor hero-decor--2"></div>
      <div class="hero-decor hero-decor--3"></div>
      <div class="hero-inner">
        <div class="hero-text">
          <div class="hero-eyebrow">
            <span class="hero-dot"></span>ระบบรายงานผู้ป่วย EMS
          </div>
          <div class="hero-title">Dashboard</div>
          <div class="hero-subtitle">
            สรุปรายงานยอดผู้ป่วย EMS · ปีงบประมาณ พ.ศ. {{ fiscalYear ?? "—" }}
          </div>
        </div>
      </div>

      <div class="card-row" :style="{ '--cols': summaryCards.length }">
        <div
          v-for="(card, ci) in summaryCards"
          :key="card.key"
          class="stat-card"
          :class="{ 'stat-card--counting': card.animating }"
          :style="{ '--delay': ci * 0.12 + 's' }"
        >
          <div class="stat-card__shine"></div>
          <div
            class="stat-card__icon"
            :style="{ background: card.iconBg }"
            :class="{ 'stat-card__icon--pulse': card.animating }"
          >
            <q-icon :name="card.icon" size="24px" :style="{ color: card.color }" />
          </div>
          <div class="stat-card__body">
            <span class="stat-card__label">{{ card.label }}</span>
            <div class="stat-card__row">
              <span
                class="stat-card__value"
                :class="{ 'stat-card__value--counting': card.animating }"
                :style="{ color: card.color }"
              >
                <template v-if="!yearSummary">—</template>
                <template v-else>{{ card.display }}</template>
              </span>
              <span class="stat-card__unit">{{ card.unit }}</span>
            </div>
            <span v-if="card.hint" class="stat-card__hint">{{ card.hint }}</span>
          </div>
        </div>
      </div>
    </div>

    <!-- ═══ Content ═══ -->
    <div class="content-area">
      <!-- Filter -->
      <div class="filter-bar">
        <div class="filter-bar__label">
          <q-icon name="tune" size="18px" color="grey-7" />
          <span>ตัวกรอง</span>
        </div>
        <div class="filter-bar__fields">
          <q-select
            v-model="fiscalYear"
            :options="filteredFiscalYearOptions"
            label="ปีงบประมาณ"
            outlined
            dense
            emit-value
            map-options
            use-input
            hide-selected
            fill-input
            input-debounce="0"
            :loading="loadingYears"
            class="filter-field fiscal-field"
            popup-content-class="filter-popup"
            @filter="filterFiscalYear"
          >
            <template #prepend>
              <q-icon name="search" size="18px" color="grey-6" />
            </template>
            <template #no-option>
              <q-item>
                <q-item-section class="text-grey">ไม่พบปีงบประมาณ</q-item-section>
              </q-item>
            </template>
          </q-select>

          <q-select
            v-model="selectedMonth"
            :options="filteredMonthOptions"
            label="เดือน (ไม่เลือก = ทั้งปีงบ)"
            outlined
            dense
            emit-value
            map-options
            use-input
            hide-selected
            fill-input
            input-debounce="0"
            clearable
            class="filter-field month-field"
            popup-content-class="filter-popup"
            @filter="filterMonth"
          >
            <template #prepend>
              <q-icon name="search" size="18px" color="grey-6" />
            </template>
            <template #no-option>
              <q-item>
                <q-item-section class="text-grey">ไม่พบเดือน</q-item-section>
              </q-item>
            </template>
          </q-select>

          <q-btn
            class="filter-refresh"
            unelevated
            no-caps
            color="indigo-6"
            icon="sync"
            label="ดึงข้อมูลใหม่"
            :loading="refreshing"
            @click="hardRefresh"
          />
        </div>
      </div>

      <!-- Error -->
      <transition name="fade">
        <div v-if="errorMsg" class="alert alert--error">
          <q-icon name="error_outline" size="20px" />
          <span class="alert__text">{{ errorMsg }}</span>
          <q-btn flat dense no-caps label="ลองใหม่" @click="fetchAll" />
        </div>
      </transition>
      <transition name="fade">
        <div
          v-if="!errorMsg && monthly && !monthsWithData.length"
          class="alert alert--info"
        >
          <q-icon name="info" size="20px" />
          <span class="alert__text">
            ปีงบ {{ monthly.fiscalYear }} ยังไม่มีจำนวนผู้ป่วยในชีต
          </span>
        </div>
      </transition>

      <!-- ═══ Monthly Chart + Pie ═══ -->
      <div class="panel">
        <div class="panel__head">
          <div>
            <div class="panel__title">
              <q-icon name="show_chart" size="20px" color="indigo-5" class="q-mr-xs" />
              แนวโน้มรายเดือน
            </div>
            <div class="panel__sub">
              {{ selectedMetric.label }} ({{ selectedMetric.unit }}) · ต.ค. {{ (fiscalYear ?? 0) - 1 }} – ก.ย. {{ fiscalYear ?? "" }}
            </div>
          </div>
          <div class="legend-inline">
            <span class="legend-inline__dot" :style="{ background: selectedMetric.color }"></span>
            <span class="legend-inline__text">{{ selectedMetric.short }}</span>
            <span
              v-if="selectedMonth"
              class="legend-inline__dot legend-inline__dot--band"
              :style="{ marginLeft: '12px' }"
            ></span>
            <span v-if="selectedMonth" class="legend-inline__text">เดือนที่เลือก</span>
          </div>
        </div>

        <div class="tab-row">
          <button
            v-for="mt in METRICS"
            :key="mt.key"
            type="button"
            class="tab-chip"
            :class="{ 'tab-chip--on': selectedKey === mt.key }"
            @click="selectedKey = mt.key"
          >
            <q-icon :name="mt.icon" size="14px" class="q-mr-xs" />{{ mt.short }}
          </button>
        </div>

        <div class="chart-combo">
          <div class="chart-combo__bar">
            <div class="panel__canvas panel__canvas--monthly">
              <canvas ref="monthlyChartRef"></canvas>
            </div>

            <!-- ── สรุปตัวชี้วัดที่เลือก ── -->
            <div
              v-if="indSum"
              :key="'sum-' + selectedKey + '-' + kpiAnimKey"
              class="ind-sum anim-fade-in"
              :style="{ '--accent': selectedMetric.color }"
            >
              <div class="ind-sum__head">
                <q-icon name="summarize" size="18px" color="indigo-5" />
                สรุป{{ selectedMetric.label }}
              </div>

              <div v-if="indSum.empty" class="hbar__empty">
                ยังไม่มีข้อมูลรายเดือนของรายการนี้
              </div>

              <template v-else>
                <div class="ind-sum__grid">
                  <div class="ind-sum__tile ind-sum__tile--main">
                    <span class="ind-sum__label">{{ selectedMetric.kind === "count" ? "รวมทั้งปีงบ" : "ค่าทั้งปีงบ" }}</span>
                    <span class="ind-sum__big"
                      >{{ fmtMetric(selectedMetric, indSum.yearValue) }}<small>{{ unitSuffix(selectedMetric) }}</small></span
                    >
                    <span class="ind-sum__sub">{{ indSum.yearNote }}</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label">เฉลี่ยต่อเดือน</span>
                    <span class="ind-sum__val"
                      >{{ fmtMetric(selectedMetric, indSum.avg) }}<small>{{ unitSuffix(selectedMetric) }}</small></span
                    >
                    <span class="ind-sum__sub">จาก {{ indSum.dataMonths }} เดือนที่มีข้อมูล</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label">เดือนที่มีข้อมูล</span>
                    <span class="ind-sum__val"
                      >{{ indSum.dataMonths }}<small> / 12 เดือน</small></span
                    >
                    <div class="ind-sum__dots">
                      <span
                        v-for="p in indSum.points"
                        :key="p.month"
                        class="ind-sum__dot"
                        :class="p.value === null ? 'ind-sum__dot--none' : 'ind-sum__dot--neutral'"
                      >
                        <q-tooltip
                          >{{ THAI_MONTHS_FULL[p.month] }}:
                          {{ p.value === null ? "ไม่มีข้อมูล" : fmtMetric(selectedMetric, p.value) + " " + selectedMetric.unit }}</q-tooltip
                        >
                      </span>
                    </div>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      ><q-icon name="arrow_upward" size="12px" /> {{ indSum.bestLabel }}</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtMetric(selectedMetric, indSum.best!.value) }}<small>{{ unitSuffix(selectedMetric) }}</small></span
                    >
                    <span class="ind-sum__sub">{{ THAI_MONTHS_FULL[indSum.best!.month] }}</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      ><q-icon name="arrow_downward" size="12px" /> {{ indSum.worstLabel }}</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtMetric(selectedMetric, indSum.worst!.value) }}<small>{{ unitSuffix(selectedMetric) }}</small></span
                    >
                    <span class="ind-sum__sub">{{ THAI_MONTHS_FULL[indSum.worst!.month] }}</span>
                  </div>

                  <div class="ind-sum__tile">
                    <span class="ind-sum__label"
                      >เดือนล่าสุด · {{ THAI_MONTHS_SHORT[indSum.last!.month] }}</span
                    >
                    <span class="ind-sum__val"
                      >{{ fmtMetric(selectedMetric, indSum.last!.value) }}<small>{{ unitSuffix(selectedMetric) }}</small></span
                    >
                    <span
                      v-if="indSum.change !== null"
                      class="ind-sum__sub"
                      :class="indSum.changeGood === null ? '' : indSum.changeGood ? 'txt-pass' : 'txt-fail'"
                    >
                      <q-icon
                        :name="indSum.change > 0 ? 'north_east' : indSum.change < 0 ? 'south_east' : 'east'"
                        size="12px"
                      />
                      {{ indSum.change > 0 ? "+" : "" }}{{ fmtMetric(selectedMetric, indSum.change) }} จากเดือนก่อน
                    </span>
                  </div>
                </div>

                <div class="ind-sum__insight">
                  <q-icon name="lightbulb" size="18px" />
                  <span>{{ indSum.insight }}</span>
                </div>
              </template>
            </div>
          </div>

          <div class="chart-combo__pie">
            <div class="pie-heading">สัดส่วนผู้ป่วยรายเดือน</div>
            <div class="pie-body">
              <div v-show="monthlyPieLegend.length" class="panel__canvas panel__canvas--doughnut">
                <canvas ref="monthlyPieRef"></canvas>
              </div>
              <div v-if="!monthlyPieLegend.length" class="hbar__empty">
                ยังไม่มีจำนวนผู้ป่วยรายเดือนในปีงบนี้
              </div>
              <div :key="'ml-' + animKey" class="html-legend">
                <div
                  v-for="(item, i) in monthlyPieLegend"
                  :key="i"
                  class="html-legend__row anim-fade-in"
                  :class="{
                    'html-legend__row--active': highlightedPieIndex === i,
                    'html-legend__row--dimmed': highlightedPieIndex != null && highlightedPieIndex !== i
                  }"
                  :style="{ '--delay': i * 0.04 + 's' }"
                  @mouseenter="highlightPieSegment(i)"
                  @mouseleave="unhighlightPieSegment()"
                >
                  <span class="html-legend__dot" :style="{ background: item.color }"></span>
                  <span class="html-legend__name">{{ item.label }}</span>
                  <span class="html-legend__pct">{{ item.value }} ราย · {{ item.pct }}%</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ═══ ผลตามเกณฑ์ + แยกตามเวร ═══ -->
      <div class="twin-grid">
        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon name="flag" size="20px" color="teal-5" class="q-mr-xs" />
                ผลตามเกณฑ์เวลา
              </div>
              <div class="panel__sub">{{ periodSubLabel }}</div>
            </div>
            <span class="tag tag--teal">% ผ่านเกณฑ์</span>
          </div>

          <div :key="'kpi-' + kpiAnimKey" class="hbar">
            <div
              v-for="(k, i) in criteriaBars"
              :key="k.code"
              class="hbar__row anim-slide-up"
              :style="{ '--delay': i * 0.06 + 's' }"
            >
              <div class="hbar__rank">#{{ k.code }}</div>
              <div class="hbar__info">
                <div class="hbar__label-row">
                  <div class="hbar__label">{{ k.name }}</div>
                  <span v-if="k.sourceLabel" class="status-pill status-pill--no-target">
                    <q-icon :name="k.sourceIcon" size="13px" />
                    {{ k.sourceLabel }}
                  </span>
                </div>
                <div class="hbar__track">
                  <div
                    :class="['hbar__fill', k.fill, 'anim-bar-grow']"
                    :style="{ width: clamp(k.value ?? 0) + '%', '--delay': i * 0.06 + 0.15 + 's' }"
                  >
                    <span v-if="(k.value ?? 0) > 22" class="hbar__val-inside">{{ fmtPct(k.value) }}%</span>
                  </div>
                  <span v-if="(k.value ?? 0) <= 22" class="hbar__val-outside">{{ fmtPct(k.value) }}%</span>
                </div>
                <div class="hbar__meta">
                  <span>{{ k.metaLeft }}</span>
                  <span>{{ k.metaRight }}</span>
                </div>
              </div>
            </div>
            <div v-if="!criteriaBars.length" class="hbar__empty">ไม่มีข้อมูล</div>
          </div>
        </div>

        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon name="schedule" size="20px" color="deep-orange-4" class="q-mr-xs" />
                จำนวนผู้ป่วยตามเวร
              </div>
              <div class="panel__sub">{{ periodSubLabel }}</div>
            </div>
            <span class="tag tag--coral">ราย</span>
          </div>

          <div :key="'cnt-' + kpiAnimKey" class="hbar">
            <div
              v-for="(item, i) in shiftBars"
              :key="item.shift"
              class="hbar__row anim-slide-up"
              :class="{
                'hbar__row--active': shiftHighlight === i,
                'hbar__row--dimmed': shiftHighlight != null && shiftHighlight !== i
              }"
              :style="{ '--delay': i * 0.05 + 's' }"
              @mouseenter="shiftHighlight = i"
              @mouseleave="shiftHighlight = null"
            >
              <div class="hbar__rank"><q-icon :name="item.icon" size="18px" /></div>
              <div class="hbar__info">
                <div class="hbar__label">เวร{{ item.shift }}</div>
                <div class="hbar__track">
                  <div
                    class="hbar__fill hbar__fill--coral anim-bar-grow"
                    :style="{ width: item.pct + '%', '--delay': i * 0.05 + 0.15 + 's' }"
                  >
                    <span v-if="item.pct > 18" class="hbar__val-inside">{{ fmtNum(item.total) }}</span>
                  </div>
                  <span v-if="item.pct <= 18" class="hbar__val-outside">{{ fmtNum(item.total) }}</span>
                </div>
                <div class="hbar__meta">
                  <span>ALS {{ fmtNum(item.als) }} · BLS {{ fmtNum(item.bls) }} · {{ item.share }}%</span>
                  <span>เวลาเฉลี่ย {{ item.avgMinutes == null ? "–" : item.avgMinutes.toFixed(2) + " นาที" }}</span>
                </div>
              </div>
            </div>
            <div v-if="!shiftBars.length" class="hbar__empty">ไม่มีข้อมูล</div>
          </div>
        </div>
      </div>

      <!-- ═══ การกระจายของเวลา + รายวัน ═══ -->
      <div class="twin-grid q-mt-lg">
        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon name="timer" size="20px" color="indigo-5" class="q-mr-xs" />
                การกระจายของเวลา (ALS)
              </div>
              <div class="panel__sub">
                {{ periodSubLabel }}
                <template v-if="responseTime?.cases">
                  · เฉลี่ย {{ fmtPct(responseTime.avgMinutes) }} นาที ({{ responseTime.minMinutes }}–{{ responseTime.maxMinutes }})
                </template>
              </div>
            </div>
            <span v-if="responseTime" class="tag tag--teal">≤ {{ responseTime.passMaxMinutes }} นาที = ผ่าน</span>
          </div>

          <div :key="'rt-' + kpiAnimKey" class="hbar">
            <div
              v-for="(d, i) in timeBars"
              :key="d.minutes"
              class="hbar__row anim-slide-up"
              :style="{ '--delay': i * 0.04 + 's' }"
            >
              <div class="hbar__rank">{{ d.minutes }}′</div>
              <div class="hbar__info">
                <div class="hbar__track">
                  <div
                    :class="['hbar__fill', d.pass ? 'hbar__fill--pass' : 'hbar__fill--fail', 'anim-bar-grow']"
                    :style="{ width: d.pct + '%', '--delay': i * 0.04 + 0.15 + 's' }"
                  >
                    <span v-if="d.pct > 18" class="hbar__val-inside">{{ d.count }} เคส</span>
                  </div>
                  <span v-if="d.pct <= 18" class="hbar__val-outside">{{ d.count }} เคส</span>
                </div>
              </div>
              <q-tooltip class="hbar-tooltip" anchor="top middle" self="bottom middle" :offset="[0, 8]">
                <div class="hbar-tooltip__name">{{ d.minutes }} นาที</div>
                <div class="hbar-tooltip__val">{{ d.count }} เคส · {{ d.share }}%</div>
                <div class="hbar-tooltip__pct">{{ d.pass ? "ผ่านเกณฑ์" : "ไม่ผ่านเกณฑ์" }}</div>
              </q-tooltip>
            </div>
            <div v-if="!timeBars.length" class="hbar__empty">ยังไม่มีข้อมูลเวลา</div>
          </div>
        </div>

        <div class="panel">
          <div class="panel__head">
            <div>
              <div class="panel__title">
                <q-icon name="calendar_month" size="20px" color="indigo-5" class="q-mr-xs" />
                รายวัน
              </div>
              <div class="panel__sub">
                <template v-if="daily">
                  {{ THAI_MONTHS_FULL[daily.month] }}
                  <template v-if="!selectedMonth"> · เดือนล่าสุดที่มีข้อมูล</template>
                </template>
                <template v-else>—</template>
              </div>
            </div>
            <div class="legend-inline">
              <span class="legend-inline__dot" :style="{ background: COLOR.als }"></span>
              <span class="legend-inline__text">ALS</span>
              <span class="legend-inline__dot" :style="{ background: COLOR.bls, marginLeft: '12px' }"></span>
              <span class="legend-inline__text">BLS</span>
            </div>
          </div>
          <div v-show="daily" class="daily-scroll">
            <div class="panel__canvas panel__canvas--daily">
              <canvas ref="dailyChartRef"></canvas>
            </div>
          </div>
          <div v-if="!daily" class="hbar__empty">ไม่มีข้อมูลรายวัน</div>
        </div>
      </div>

      <!-- ═══ ข้อมูลรายเดือน ═══ -->
      <div class="panel q-mt-lg">
        <div class="panel__head">
          <div>
            <div class="panel__title">
              <q-icon
                :name="monthlyView === 'info' ? 'insights' : 'table_chart'"
                size="20px"
                color="indigo-5"
                class="q-mr-xs"
              />
              ข้อมูลรายเดือน
            </div>
            <div class="panel__sub">ปีงบประมาณ พ.ศ. {{ fiscalYear ?? "—" }}</div>
          </div>
          <div class="seg-group">
            <div class="seg">
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': monthlyView === 'info' }"
                @click="monthlyView = 'info'"
              >
                <q-icon name="grid_view" size="14px" /> อินโฟกราฟิก
              </button>
              <button
                type="button"
                class="seg__btn"
                :class="{ 'seg__btn--on': monthlyView === 'table' }"
                @click="monthlyView = 'table'"
              >
                <q-icon name="table_rows" size="14px" /> ตาราง
              </button>
            </div>
          </div>
        </div>

        <!-- ── Infographic ── -->
        <div v-if="monthlyView === 'info'" :key="'ic-' + kpiAnimKey" class="info-grid">
          <div
            v-for="(r, i) in metricInfo"
            :key="r.key"
            class="info-card info-card--click anim-slide-up"
            :class="{ 'info-card--active': selectedKey === r.key }"
            :style="{ '--delay': i * 0.04 + 's', '--accent': r.color }"
            @click="selectedKey = r.key"
          >
            <div class="info-card__top">
              <span class="info-card__code"><q-icon :name="r.icon" size="14px" /></span>
              <div class="info-card__name">{{ r.label }}</div>
            </div>
            <div class="info-card__figure">
              <span class="info-card__big">{{ fmtMetric(r.def, r.yearValue) }}</span>
              <span class="info-card__unit">{{ r.unit }}</span>
              <span v-if="r.share !== null" class="info-card__share">{{ r.share }}% ของผู้ป่วยทั้งหมด</span>
            </div>
            <div class="mini-bars">
              <div class="mini-bars__plot">
                <div
                  v-for="m in r.months"
                  :key="m.month"
                  class="mini-bars__col"
                  :class="{
                    'mini-bars__col--on': m.month === selectedMonth,
                    'mini-bars__col--peak': m.peak,
                    'mini-bars__col--none': m.value === null
                  }"
                >
                  <div class="mini-bars__bar" :style="{ height: m.h + '%' }"></div>
                  <q-tooltip
                    >{{ THAI_MONTHS_FULL[m.month] }}:
                    {{ m.value === null ? "ไม่มีข้อมูล" : fmtMetric(r.def, m.value) + " " + r.unit }}</q-tooltip
                  >
                </div>
              </div>
              <div class="mini-bars__labels">
                <span
                  v-for="m in r.months"
                  :key="m.month"
                  :class="{ 'mini-bars__lbl--on': m.month === selectedMonth }"
                >
                  {{ THAI_MONTHS_SHORT[m.month] }}
                </span>
              </div>
            </div>
            <div class="info-card__foot">
              <template v-if="r.peakMonth">
                <q-icon name="trending_up" size="14px" /> สูงสุด
                {{ THAI_MONTHS_FULL[r.peakMonth] }} · {{ fmtMetric(r.def, r.peakVal) }} {{ r.unit }}
              </template>
              <template v-else>ยังไม่มีข้อมูลในปีงบนี้</template>
            </div>
          </div>
        </div>

        <!-- ── Table ── -->
        <div v-else class="table-wrap">
          <table class="data-table">
            <thead>
              <tr>
                <th class="data-table__sticky">รายการ</th>
                <th
                  v-for="m in FISCAL_MONTH_ORDER"
                  :key="m"
                  :class="{ 'data-table__on': m === selectedMonth }"
                >
                  {{ THAI_MONTHS_SHORT[m] }}
                </th>
                <th>ทั้งปี</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="r in metricInfo" :key="r.key">
                <td class="data-table__sticky">
                  <span class="data-table__unit">{{ r.unit }}</span>{{ r.label }}
                </td>
                <td
                  v-for="m in r.months"
                  :key="m.month"
                  :class="{
                    'data-table__on': m.month === selectedMonth,
                    'data-table__null': m.value === null
                  }"
                >
                  {{ m.value === null ? "–" : fmtMetric(r.def, m.value) }}
                </td>
                <td class="data-table__total">{{ fmtMetric(r.def, r.yearValue) }}</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- รายการตามวัน / เวร -->
      <q-expansion-item
        v-if="records.length"
        class="panel panel--flat"
        icon="list_alt"
        :label="`รายการตามวัน / เวร · ${recordsMonthLabel} (${records.length} รายการ)`"
      >
        <div class="table-wrap table-wrap--flat">
          <table class="data-table data-table--records">
            <thead>
              <tr>
                <th class="data-table__left">วันที่</th>
                <th class="data-table__left">เวร</th>
                <th>ALS</th>
                <th>BLS</th>
                <th class="data-table__left">เวลา (นาที)</th>
                <th class="data-table__left">ผล 10km/10min</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="r in visibleRecords" :key="`${r.day}-${r.shift}`">
                <td class="data-table__left rec-date">{{ r.day }} {{ THAI_MONTHS_SHORT[r.month] }}</td>
                <td class="data-table__left rec-shift">เวร{{ r.shift }}</td>
                <td class="rec-als" data-label="ALS">{{ r.als || "–" }}</td>
                <td class="rec-bls" data-label="BLS">{{ r.bls || "–" }}</td>
                <td class="data-table__left rec-times">
                  <span
                    v-for="(t, ti) in r.alsTimes"
                    :key="ti"
                    class="time-chip"
                    :class="t <= passMaxMinutes ? 'time-chip--pass' : 'time-chip--fail'"
                    >{{ t }}</span
                  >
                </td>
                <td class="data-table__left rec-result">
                  <span v-if="r.pass" class="status-pill status-pill--pass">ผ่าน {{ r.pass }}</span>
                  <span v-if="r.fail" class="status-pill status-pill--fail q-ml-xs">ไม่ผ่าน {{ r.fail }}</span>
                </td>
              </tr>
            </tbody>
          </table>
          <div v-if="records.length > RECORDS_PAGE" class="rec-more">
            <span class="rec-more__info">แสดง {{ visibleRecords.length }} จาก {{ records.length }} รายการ</span>
            <q-btn
              v-if="visibleRecords.length < records.length"
              flat
              dense
              no-caps
              color="indigo-6"
              icon="expand_more"
              :label="`แสดงเพิ่ม ${Math.min(RECORDS_PAGE, records.length - visibleRecords.length)} รายการ`"
              @click="recordsLimit += RECORDS_PAGE"
            />
            <q-btn
              v-if="visibleRecords.length < records.length"
              flat
              dense
              no-caps
              color="grey-7"
              label="แสดงทั้งหมด"
              @click="recordsLimit = records.length"
            />
            <q-btn
              v-else
              flat
              dense
              no-caps
              color="grey-7"
              icon="expand_less"
              label="ย่อ"
              @click="recordsLimit = RECORDS_PAGE"
            />
          </div>
        </div>
      </q-expansion-item>
    </div>

    <div class="dash-footer">
      <q-icon name="update" size="14px" />
      อัปเดตล่าสุด {{ lastUpdated || "—" }} · ข้อมูลจาก Google Sheets รายงาน EMS
    </div>
  </q-page>
</template>

<script setup lang="ts">
import {
  ref,
  computed,
  onMounted,
  onUnmounted,
  nextTick,
  watch,
  type Ref
} from "vue";
import {
  Chart,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
  Title,
  DoughnutController,
  ArcElement,
  LineController,
  LineElement,
  PointElement,
  Filler,
  BarController,
  BarElement
} from "chart.js";

Chart.register(
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
  Title,
  DoughnutController,
  ArcElement,
  LineController,
  LineElement,
  PointElement,
  Filler,
  BarController,
  BarElement
);

/* ════════════════════════════════════════════════
   API
   - API_BASE = '/api/v1' → ผ่าน proxy ใน quasar.config ไปที่ backend
   - ENDPOINT ต้องตรงกับ @Controller(...) ฝั่ง backend
   ════════════════════════════════════════════════ */

const API_BASE = "/api/v1";
const ENDPOINT = "/dashboard";

async function apiRequest<T>(
  path: string,
  params: Record<string, number | null | undefined> = {},
  method: "GET" | "POST" = "GET"
): Promise<T> {
  const qs = new URLSearchParams();
  Object.entries(params).forEach(([k, v]) => v != null && qs.set(k, String(v)));
  const url = `${API_BASE}${ENDPOINT}/${path}${qs.toString() ? `?${qs}` : ""}`;
  let res: Response;
  try {
    res = await fetch(url, { method });
  } catch {
    throw new Error(
      `เชื่อมต่อ ${url} ไม่ได้ — ตรวจว่า backend รันอยู่ และ proxy ใน quasar.config ถูกต้อง`
    );
  }
  // ได้ HTML แทน JSON = request ไม่ถึง backend (proxy/rewrites ผิด หรือ backend ไม่ได้รัน)
  const ct = res.headers.get("content-type") ?? "";
  if (!ct.includes("application/json")) {
    throw new Error(
      `${url} ไม่ได้ตอบเป็น JSON (ได้ ${ct || "ไม่ระบุชนิด"}) — request ไม่ถึง backend: ` +
        `ตอน dev ตรวจ proxy ใน quasar.config / ตอน deploy ตรวจ rewrites ใน frontend/vercel.json`
    );
  }
  if (!res.ok) {
    const body = await res.json().catch(() => ({}));
    const msg = Array.isArray(body.message) ? body.message.join(", ") : body.message;
    if (res.status === 404 && !msg)
      throw new Error(`ไม่พบ ${url} (404) — ตรวจว่า ENDPOINT ตรงกับ @Controller(...) ของ backend`);
    throw new Error(msg || `เรียก API ไม่สำเร็จ (${res.status})`);
  }
  return res.json() as Promise<T>;
}

const apiGet = <T,>(path: string, params: Record<string, number | null | undefined> = {}) =>
  apiRequest<T>(path, params, "GET");

/* ════════════════════════════════════════════════
   Types (ตรงกับ response ของ backend /api/v1/dashboard/*)
   ════════════════════════════════════════════════ */

type Source = "sheet" | "computed" | "mixed" | "none";
type Shift = "ดึก" | "เช้า" | "บ่าย";

interface PassFail {
  pass: number;
  fail: number;
  total: number;
  passRate: number | null;
  source: Source;
}

interface TimeStats {
  cases: number;
  totalMinutes: number;
  avgMinutes: number | null;
  minMinutes: number | null;
  maxMinutes: number | null;
}

interface Counts {
  als: number;
  bls: number;
  total: number;
}

interface SheetsRes {
  currentFiscalYear: number;
  fiscalYears: number[];
  sheets: { title: string; month: number; yearBE: number; fiscalYear: number }[];
}

interface SummaryRes extends Counts {
  fiscalYear: number;
  month: number | null;
  monthsFound: string[];
  km10min10: PassFail;
  leaveBase10min: PassFail & { passMaxMinutes: number };
  time: TimeStats;
}

interface MonthlyItem extends Counts {
  month: number;
  monthName: string;
  monthShort: string;
  yearBE: number;
  sheet: string | null;
  totalMinutes: number;
  avgMinutes: number | null;
  km10min10: PassFail;
  leaveBase10min: PassFail;
}

interface MonthlyRes {
  fiscalYear: number;
  months: MonthlyItem[];
}

interface DailyRes {
  fiscalYear: number;
  month: number;
  monthName: string;
  yearBE: number;
  sheet: string;
  days: (Counts & { day: number; shifts: Record<Shift, Counts> })[];
}

interface ByShiftRes {
  fiscalYear: number;
  month: number | null;
  shifts: (Counts & { shift: Shift; avgMinutes: number | null })[];
}

interface ResponseTimeRes extends TimeStats {
  fiscalYear: number;
  month: number | null;
  passMaxMinutes: number;
  distribution: { minutes: number; count: number; pass: boolean }[];
}

interface RecordItem {
  month: number;
  yearBE: number;
  day: number;
  shift: Shift;
  als: number;
  bls: number;
  alsTimes: number[];
  remark: string;
  pass: number;
  fail: number;
}

interface RecordsRes {
  records: RecordItem[];
}

interface LegendItem {
  label: string;
  color: string;
  pct: string;
  value: number;
}

/* ════════════════════════════════════════════════
   Constants
   ════════════════════════════════════════════════ */

const THAI_MONTHS_SHORT = [
  "", "ม.ค.", "ก.พ.", "มี.ค.", "เม.ย.", "พ.ค.", "มิ.ย.",
  "ก.ค.", "ส.ค.", "ก.ย.", "ต.ค.", "พ.ย.", "ธ.ค."
] as const;
const THAI_MONTHS_FULL = [
  "", "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน", "พฤษภาคม", "มิถุนายน",
  "กรกฎาคม", "สิงหาคม", "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
] as const;
const FISCAL_MONTH_ORDER = [10, 11, 12, 1, 2, 3, 4, 5, 6, 7, 8, 9] as const;

const PALETTE_TEAL = [
  "#0D9488", "#14B8A6", "#2DD4BF", "#5EEAD4", "#99F6E4", "#0F766E",
  "#115E59", "#0EA5A0", "#3BC9C0", "#7EE0D8", "#134E4A", "#A7F3E8"
] as const;

const CHART_FONT = { family: "'Sarabun','Inter',sans-serif", size: 12 } as const;
const GRID_COLOR = "rgba(0,0,0,0.04)";
const TICK_COLOR = "rgba(0,0,0,0.5)";
const TOOLTIP_BG = "rgba(27,37,89,0.95)";

const COLOR = {
  pass: "#10B981",
  fail: "#EF4444",
  none: "#4361EE",
  als: "#E11D48",
  bls: "#4361EE"
} as const;

/* ── รายการ (metric) ที่แสดงในกราฟ/อินโฟกราฟิก ── */

type MetricKey = "total" | "als" | "bls" | "km10" | "leave" | "avg";

interface MetricDef {
  key: MetricKey;
  label: string;
  short: string;
  unit: string;
  kind: "count" | "percent" | "time";
  color: string;
  icon: string;
}

const METRICS: MetricDef[] = [
  { key: "total", label: "ผู้ป่วยทั้งหมด", short: "ผู้ป่วยทั้งหมด", unit: "ราย", kind: "count", color: "#4361EE", icon: "groups" },
  { key: "als", label: "ผู้ป่วย ALS", short: "ALS", unit: "ราย", kind: "count", color: "#E11D48", icon: "emergency" },
  { key: "bls", label: "ผู้ป่วย BLS", short: "BLS", unit: "ราย", kind: "count", color: "#0EA5E9", icon: "medical_services" },
  { key: "km10", label: "ผ่านเกณฑ์ 10km / 10min", short: "10km/10min", unit: "%", kind: "percent", color: "#0D9488", icon: "route" },
  { key: "leave", label: "ออกจากฐานทันเวลา", short: "ออกจากฐาน", unit: "%", kind: "percent", color: "#7B2FF7", icon: "local_shipping" },
  { key: "avg", label: "เวลาเฉลี่ย (ALS)", short: "เวลาเฉลี่ย", unit: "นาที", kind: "time", color: "#E86D3A", icon: "timer" }
];

/* ════════════════════════════════════════════════
   Formatting helpers
   ════════════════════════════════════════════════ */

const fmtNum = (v: number | null | undefined) =>
  v == null ? "–" : Math.round(v).toLocaleString("th-TH");
const fmtPct = (v: number | null | undefined) => (v == null ? "–" : v.toFixed(2));
const clamp = (v: number) => Math.max(0, Math.min(100, v));

function fmtMetric(def: MetricDef, v: number | null | undefined): string {
  if (v == null) return "–";
  return def.kind === "count" ? fmtNum(v) : v.toFixed(2);
}
/** หน่วยท้ายตัวเลขใหญ่ (แสดงเฉพาะ % ติดกับตัวเลข) */
function unitSuffix(def: MetricDef): string {
  return def.kind === "percent" ? "%" : ` ${def.unit}`;
}

function hexA(hex: string, a: number): string {
  const n = parseInt(hex.slice(1), 16);
  return `rgba(${(n >> 16) & 255}, ${(n >> 8) & 255}, ${n & 255}, ${a})`;
}

function isMobile(): boolean {
  return typeof window !== "undefined" && window.innerWidth <= 599;
}

function sourceLabel(s: Source): string {
  return { sheet: "จากชีต", computed: "คำนวณ", mixed: "ผสม", none: "" }[s];
}
function sourceIcon(s: Source): string {
  return { sheet: "table_view", computed: "calculate", mixed: "join_inner", none: "remove" }[s];
}

/** ค่าของ metric ในเดือนหนึ่ง (null = เดือนนั้นไม่มีผู้ป่วยในชีต) */
function monthValue(def: MetricDef, m: MonthlyItem | undefined): number | null {
  if (!m || m.total === 0) return null;
  switch (def.key) {
    case "total":
      return m.total;
    case "als":
      return m.als;
    case "bls":
      return m.bls;
    case "km10":
      return m.km10min10.passRate;
    case "leave":
      return m.leaveBase10min.passRate;
    case "avg":
      return m.avgMinutes;
  }
}

/** ค่าทั้งปีงบ ของ metric */
function yearValueOf(def: MetricDef, s: SummaryRes | null): number | null {
  if (!s || s.total === 0) return null;
  switch (def.key) {
    case "total":
      return s.total;
    case "als":
      return s.als;
    case "bls":
      return s.bls;
    case "km10":
      return s.km10min10.passRate;
    case "leave":
      return s.leaveBase10min.passRate;
    case "avg":
      return s.time.avgMinutes;
  }
}

function buildLegendItems(labels: string[], values: number[], palette: readonly string[]): LegendItem[] {
  const total = values.reduce((a, b) => a + b, 0);
  return labels.map((label, i) => ({
    label,
    color: palette[i % palette.length] ?? "#999999",
    pct: total > 0 ? Math.round(((values[i] ?? 0) / total) * 100).toString() : "0",
    value: Math.round(values[i] ?? 0)
  }));
}

function updateTimestamp(): void {
  lastUpdated.value = new Date().toLocaleString("th-TH", {
    hour: "2-digit",
    minute: "2-digit",
    day: "2-digit",
    month: "short",
    year: "numeric"
  });
}

/* ════════════════════════════════════════════════
   Reactive state
   ════════════════════════════════════════════════ */

const loading = ref(false);
const loadingYears = ref(false);
const refreshing = ref(false);
const errorMsg = ref<string | null>(null);
const lastUpdated = ref("");

const fiscalYears = ref<number[]>([]);
/** ปีงบ พ.ศ. */
const fiscalYear = ref<number | null>(null);
const selectedMonth = ref<number | null>(null);

/** สรุปทั้งปีงบ (การ์ดด้านบน + ค่าทั้งปีในตาราง ไม่ขึ้นกับเดือนที่เลือก) */
const yearSummary = ref<SummaryRes | null>(null);
/** สรุปตามช่วงที่เลือก (ทั้งปี หรือ เดือนที่เลือก) */
const periodSummary = ref<SummaryRes | null>(null);
const monthly = ref<MonthlyRes | null>(null);
const daily = ref<DailyRes | null>(null);
const byShift = ref<ByShiftRes | null>(null);
const responseTime = ref<ResponseTimeRes | null>(null);
const records = ref<RecordItem[]>([]);
/** ตารางรายการตามวัน/เวร แสดงทีละ 15 แถว */
const RECORDS_PAGE = 15;
const recordsLimit = ref(RECORDS_PAGE);
const visibleRecords = computed(() => records.value.slice(0, recordsLimit.value));
watch(records, () => (recordsLimit.value = RECORDS_PAGE));

const selectedKey = ref<MetricKey>("total");
const monthlyView = ref<"info" | "table">("info");

const animKey = ref(0);
const kpiAnimKey = ref(0);
const highlightedPieIndex = ref<number | null>(null);
const shiftHighlight = ref<number | null>(null);

const monthlyChartRef = ref<HTMLCanvasElement | null>(null);
const monthlyPieRef = ref<HTMLCanvasElement | null>(null);
const dailyChartRef = ref<HTMLCanvasElement | null>(null);
const monthlyPieLegend = ref<LegendItem[]>([]);

/* ════════════════════════════════════════════════
   Animated count-up
   ════════════════════════════════════════════════ */

function useCountUp(source: Ref<number>, opts: { duration?: number; decimals?: number } = {}) {
  const { duration = 1200, decimals = 0 } = opts;
  const display = ref(0);
  const isAnimating = ref(false);
  let raf = 0;

  const easeOutExpo = (t: number) => (t >= 1 ? 1 : 1 - Math.pow(2, -10 * t));

  watch(
    source,
    (to, from) => {
      const start = from ?? 0;
      const delta = to - start;
      if (delta === 0) {
        display.value = to;
        return;
      }
      cancelAnimationFrame(raf);
      isAnimating.value = true;
      const t0 = performance.now();
      function tick(now: number) {
        const progress = Math.min((now - t0) / duration, 1);
        display.value = start + delta * easeOutExpo(progress);
        if (progress < 1) raf = requestAnimationFrame(tick);
        else {
          display.value = to;
          isAnimating.value = false;
        }
      }
      raf = requestAnimationFrame(tick);
    },
    { immediate: true }
  );

  onUnmounted(() => cancelAnimationFrame(raf));
  const formatted = computed(() =>
    display.value.toLocaleString("th-TH", {
      minimumFractionDigits: decimals,
      maximumFractionDigits: decimals
    })
  );
  return { formatted, isAnimating };
}

/* ════════════════════════════════════════════════
   Derived
   ════════════════════════════════════════════════ */

const selectedMetric = computed(() => METRICS.find(m => m.key === selectedKey.value) ?? METRICS[0]!);

const monthsWithData = computed(
  () => monthly.value?.months.filter(m => m.total > 0).map(m => m.month) ?? []
);

/** เดือนที่ใช้แสดงกราฟรายวัน: เดือนที่เลือก หรือ เดือนล่าสุดที่มีข้อมูล */
const dailyMonth = computed<number | null>(() => {
  if (selectedMonth.value) return selectedMonth.value;
  const list = monthsWithData.value;
  return list.length ? list[list.length - 1]! : null;
});

const passMaxMinutes = computed(() => responseTime.value?.passMaxMinutes ?? 3);

const periodSubLabel = computed(() =>
  selectedMonth.value
    ? `${THAI_MONTHS_FULL[selectedMonth.value]} · ปีงบ ${fiscalYear.value ?? ""}`
    : `ทุกเดือน · ปีงบ ${fiscalYear.value ?? ""}`
);

const recordsMonthLabel = computed(() => {
  const r = records.value[0];
  return r ? THAI_MONTHS_FULL[r.month] : "";
});

/* ── ผลตามเกณฑ์ ── */
const criteriaBars = computed(() => {
  const s = periodSummary.value;
  if (!s || s.total === 0) return [];
  const alsPct = s.total ? (s.als / s.total) * 100 : null;
  return [
    {
      code: "1",
      name: "ผ่านเกณฑ์ 10km / 10min",
      value: s.km10min10.passRate,
      fill: "hbar__fill--teal",
      sourceLabel: sourceLabel(s.km10min10.source),
      sourceIcon: sourceIcon(s.km10min10.source),
      metaLeft: `ผ่าน ${fmtNum(s.km10min10.pass)} / ${fmtNum(s.km10min10.total)} ราย`,
      metaRight: `ไม่ผ่าน ${fmtNum(s.km10min10.fail)} ราย`
    },
    {
      code: "2",
      name: `ออกจากฐานภายใน ${s.leaveBase10min.passMaxMinutes} นาที`,
      value: s.leaveBase10min.passRate,
      fill: "hbar__fill--purple",
      sourceLabel: sourceLabel(s.leaveBase10min.source),
      sourceIcon: sourceIcon(s.leaveBase10min.source),
      metaLeft: `ผ่าน ${fmtNum(s.leaveBase10min.pass)} / ${fmtNum(s.leaveBase10min.total)} เคส`,
      metaRight: `ไม่ผ่าน ${fmtNum(s.leaveBase10min.fail)} เคส`
    },
    {
      code: "3",
      name: "สัดส่วนผู้ป่วย ALS",
      value: alsPct,
      fill: "hbar__fill--rose",
      sourceLabel: "",
      sourceIcon: "",
      metaLeft: `ALS ${fmtNum(s.als)} / ${fmtNum(s.total)} ราย`,
      metaRight: `BLS ${fmtNum(s.bls)} ราย`
    }
  ];
});

/* ── แยกตามเวร ── */
const SHIFT_ICON: Record<Shift, string> = { ดึก: "bedtime", เช้า: "wb_sunny", บ่าย: "wb_twilight" };
const shiftBars = computed(() => {
  const shifts = byShift.value?.shifts ?? [];
  const sum = shifts.reduce((a, s) => a + s.total, 0);
  if (!sum) return [];
  const max = Math.max(1, ...shifts.map(s => s.total));
  return shifts.map(s => ({
    ...s,
    icon: SHIFT_ICON[s.shift],
    pct: (s.total / max) * 100,
    share: Math.round((s.total / sum) * 100)
  }));
});

/* ── การกระจายของเวลา ── */
const timeBars = computed(() => {
  const dist = responseTime.value?.distribution ?? [];
  const max = Math.max(1, ...dist.map(d => d.count));
  const total = dist.reduce((a, d) => a + d.count, 0) || 1;
  return dist.map(d => ({
    ...d,
    pct: (d.count / max) * 100,
    share: Math.round((d.count / total) * 100)
  }));
});

/* ── Infographic / ตาราง: ทุก metric × 12 เดือน ── */
const metricInfo = computed(() => {
  const m = monthly.value;
  const ys = yearSummary.value;
  return METRICS.map(def => {
    const months = FISCAL_MONTH_ORDER.map(mm => ({
      month: mm as number,
      value: monthValue(def, m?.months.find(x => x.month === mm))
    }));
    const vals = months.map(x => x.value ?? 0);
    const peakVal = Math.max(0, ...vals);
    const scaleMax = def.kind === "percent" ? 100 : Math.max(1, peakVal);
    const peakIdx = peakVal > 0 ? vals.indexOf(peakVal) : -1;
    const yearValue = yearValueOf(def, ys);
    const share =
      (def.key === "als" || def.key === "bls") && ys?.total && yearValue != null
        ? Math.round((yearValue / ys.total) * 100)
        : null;
    return {
      key: def.key,
      def,
      label: def.label,
      unit: def.unit,
      icon: def.icon,
      color: def.color,
      yearValue,
      share,
      peakVal,
      peakMonth: peakIdx >= 0 ? months[peakIdx]!.month : null,
      months: months.map((x, idx) => ({
        ...x,
        h: x.value == null ? 0 : clamp((x.value / scaleMax) * 100),
        peak: idx === peakIdx
      }))
    };
  });
});

/* ── สรุป metric ที่เลือก (ใต้กราฟ) ── */
const indSum = computed(() => {
  const def = selectedMetric.value;
  const m = monthly.value;
  if (!m) return null;

  const points = FISCAL_MONTH_ORDER.map(mm => ({
    month: mm as number,
    value: monthValue(def, m.months.find(x => x.month === mm))
  }));
  const data = points.filter((p): p is { month: number; value: number } => p.value != null);
  const yearValue = yearValueOf(def, yearSummary.value);
  const ys = yearSummary.value;
  const yearNote =
    def.key === "km10"
      ? `ผ่าน ${fmtNum(ys?.km10min10.pass)} / ${fmtNum(ys?.km10min10.total)} ราย`
      : def.key === "leave"
        ? `ผ่าน ${fmtNum(ys?.leaveBase10min.pass)} / ${fmtNum(ys?.leaveBase10min.total)} เคส`
        : def.key === "avg"
          ? `${fmtNum(ys?.time.cases)} เคส · รวม ${fmtNum(ys?.time.totalMinutes)} นาที`
          : `ปีงบ ${fiscalYear.value ?? ""}`;

  if (!data.length) {
    return {
      empty: true, points, yearValue, yearNote, avg: null, dataMonths: 0,
      best: null, worst: null, last: null, change: null, changeGood: null,
      bestLabel: "", worstLabel: "", insight: ""
    };
  }

  // เวลา: ยิ่งน้อยยิ่งดี / จำนวนราย: ไม่ตัดสินดี-แย่ ใช้ มาก-น้อย
  const lowerBetter = def.kind === "time";
  const better = (a: number, b: number) => (lowerBetter ? a < b : a > b);
  const best = data.reduce((a, b) => (better(b.value, a.value) ? b : a));
  const worst = data.reduce((a, b) => (better(a.value, b.value) ? b : a));
  const last = data[data.length - 1]!;
  const prev = data.length > 1 ? data[data.length - 2]! : null;
  const change = prev ? last.value - prev.value : null;
  const changeGood =
    change === null || change === 0 || def.kind === "count"
      ? null
      : lowerBetter
        ? change < 0
        : change > 0;
  const avg = data.reduce((s, p) => s + p.value, 0) / data.length;

  const bestLabel = def.kind === "count" ? "มากที่สุด" : def.kind === "time" ? "เร็วที่สุด" : "ดีที่สุด";
  const worstLabel = def.kind === "count" ? "น้อยที่สุด" : def.kind === "time" ? "ช้าที่สุด" : "แย่ที่สุด";

  // แนวโน้ม: ค่าเฉลี่ย 3 เดือนหลัง เทียบ 3 เดือนแรก
  const k = Math.min(3, Math.floor(data.length / 2));
  const mean = (arr: { value: number }[]) => arr.reduce((s, p) => s + p.value, 0) / arr.length;
  const diff = k > 0 ? mean(data.slice(-k)) - mean(data.slice(0, k)) : 0;
  const threshold = def.kind === "percent" ? 5 : def.kind === "time" ? 0.3 : Math.max(1, avg * 0.1);
  const trend = k === 0 || Math.abs(diff) < threshold ? "ค่อนข้างคงที่" : diff > 0 ? "เพิ่มขึ้น" : "ลดลง";

  const v = (x: number) => `${fmtMetric(def, x)}${unitSuffix(def)}`;
  const mName = (p: { month: number }) => THAI_MONTHS_FULL[p.month];
  const parts: string[] = [];
  if (yearValue != null) parts.push(`ทั้งปีงบ${def.kind === "count" ? "รวม" : "ได้"} ${v(yearValue)}`);
  parts.push(`มีข้อมูล ${data.length} เดือน เฉลี่ยเดือนละ ${v(avg)}`);
  if (data.length > 1) {
    parts.push(`${bestLabel}${mName(best)} ${v(best.value)} · ${worstLabel}${mName(worst)} ${v(worst.value)}`);
    if (k > 0) parts.push(`ช่วงหลังแนวโน้ม${trend}เมื่อเทียบกับช่วงต้นปีงบ`);
  }

  return {
    empty: false, points, yearValue, yearNote, avg, dataMonths: data.length,
    best, worst, last, change, changeGood, bestLabel, worstLabel,
    insight: parts.join(" · ")
  };
});

/* ── การ์ดด้านบน (ทั้งปีงบ ไม่ขึ้นกับเดือน) ── */
const totalPatients = ref(0);
const alsNum = ref(0);
const blsNum = ref(0);
const avgNum = ref(0);
const animPatients = useCountUp(totalPatients, { duration: 1400 });
const animAls = useCountUp(alsNum, { duration: 1200 });
const animBls = useCountUp(blsNum, { duration: 1200 });
const animAvg = useCountUp(avgNum, { duration: 1000, decimals: 2 });

watch(yearSummary, s => {
  totalPatients.value = s?.total ?? 0;
  alsNum.value = s?.als ?? 0;
  blsNum.value = s?.bls ?? 0;
  avgNum.value = s?.time.avgMinutes ?? 0;
});

const summaryCards = computed(() => {
  const s = yearSummary.value;
  const pct = (n: number) => (s?.total ? `${Math.round((n / s.total) * 100)}% ของผู้ป่วยทั้งหมด` : "");
  return [
    {
      key: "patients",
      icon: "groups",
      label: "ผู้ป่วยทั้งหมด",
      display: animPatients.formatted.value,
      unit: "ราย",
      hint: `ปีงบ ${fiscalYear.value ?? ""} · ${monthsWithData.value.length} เดือนที่มีข้อมูล`,
      color: "#4361EE",
      iconBg: "rgba(67,97,238,0.12)",
      animating: animPatients.isAnimating.value
    },
    {
      key: "als",
      icon: "emergency",
      label: "ALS",
      display: animAls.formatted.value,
      unit: "ราย",
      hint: pct(s?.als ?? 0),
      color: "#E11D48",
      iconBg: "rgba(225,29,72,0.12)",
      animating: animAls.isAnimating.value
    },
    {
      key: "bls",
      icon: "medical_services",
      label: "BLS",
      display: animBls.formatted.value,
      unit: "ราย",
      hint: pct(s?.bls ?? 0),
      color: "#0EA5E9",
      iconBg: "rgba(14,165,233,0.12)",
      animating: animBls.isAnimating.value
    },
    {
      key: "avg",
      icon: "timer",
      label: "เวลาเฉลี่ย (ALS)",
      display: s?.time.avgMinutes == null ? "–" : animAvg.formatted.value,
      unit: "นาที",
      hint: s ? `${fmtNum(s.time.cases)} เคส · ${fmtNum(s.time.minMinutes)}–${fmtNum(s.time.maxMinutes)} นาที` : "",
      color: "#E86D3A",
      iconBg: "rgba(232,109,58,0.12)",
      animating: animAvg.isAnimating.value
    }
  ];
});

/* ════════════════════════════════════════════════
   Filter options (จาก API — ไม่ hard code ปี)
   ════════════════════════════════════════════════ */

const fiscalYearOptions = computed(() =>
  [...fiscalYears.value].reverse().map(y => ({
    label: `พ.ศ. ${y} (ต.ค. ${String(y - 1).slice(-2)} – ก.ย. ${String(y).slice(-2)})`,
    value: y
  }))
);

const monthOptions = computed(() =>
  FISCAL_MONTH_ORDER.map(m => ({
    label: THAI_MONTHS_FULL[m],
    value: m
  }))
);

/* ════════════════════════════════════════════════
   พิมพ์ค้นหาในตัวกรอง
   - ปีงบ: พิมพ์ 2570, 70, 2027 หรือ ต.ค. 2569 ก็ได้
   - เดือน: พิมพ์ มกรา, ม.ค., มค, 1 หรือ jan ก็ได้
   ════════════════════════════════════════════════ */

const EN_MONTHS = ["", "jan", "feb", "mar", "apr", "may", "jun", "jul", "aug", "sep", "oct", "nov", "dec"];

/** ตัดจุด/ช่องว่าง และทำเป็นตัวพิมพ์เล็ก เพื่อให้ "ม.ค." กับ "มค" ค้นเจอเหมือนกัน */
const normalizeSearch = (s: string) => s.replace(/[.\s]/g, "").toLowerCase();

const fiscalYearSearch = ref("");
const monthSearch = ref("");

const filteredFiscalYearOptions = computed(() => {
  const needle = normalizeSearch(fiscalYearSearch.value);
  if (!needle) return fiscalYearOptions.value;
  return fiscalYearOptions.value.filter(o =>
    normalizeSearch(`${o.label} ${o.value} ${o.value - 543}`).includes(needle)
  );
});

const filteredMonthOptions = computed(() => {
  const needle = normalizeSearch(monthSearch.value);
  if (!needle) return monthOptions.value;
  return monthOptions.value.filter(o => {
    const m = o.value;
    const keys = [THAI_MONTHS_FULL[m], THAI_MONTHS_SHORT[m], EN_MONTHS[m]].map(k => normalizeSearch(k ?? ""));
    return keys.some(k => k.includes(needle)) || String(m) === needle;
  });
});

function filterFiscalYear(val: string, update: (fn: () => void) => void): void {
  update(() => (fiscalYearSearch.value = val ?? ""));
}

function filterMonth(val: string, update: (fn: () => void) => void): void {
  update(() => (monthSearch.value = val ?? ""));
}

/* ════════════════════════════════════════════════
   API calls
   ════════════════════════════════════════════════ */

async function fetchYears(): Promise<void> {
  loadingYears.value = true;
  try {
    const res = await apiGet<SheetsRes>("sheets");
    const ys = res.fiscalYears.length ? [...res.fiscalYears] : [res.currentFiscalYear];
    fiscalYears.value = ys.sort((a, b) => a - b);
    if (fiscalYear.value == null) {
      // ค่าเริ่มต้น = ปีงบปัจจุบัน ถ้ามีชีต ไม่งั้นปีงบล่าสุด
      fiscalYear.value = fiscalYears.value.includes(res.currentFiscalYear)
        ? res.currentFiscalYear
        : (fiscalYears.value[fiscalYears.value.length - 1] ?? null);
    }
  } finally {
    loadingYears.value = false;
  }
}

/** ข้อมูลที่ขึ้นกับเดือนที่เลือก */
async function fetchPeriod(): Promise<void> {
  const fy = fiscalYear.value;
  if (fy == null) return;
  const p = { financialYear: fy, month: selectedMonth.value };
  const dm = dailyMonth.value;

  const [s, sh, rt, d, rec] = await Promise.all([
    selectedMonth.value ? apiGet<SummaryRes>("summary", p) : Promise.resolve(yearSummary.value),
    apiGet<ByShiftRes>("byShift", p),
    apiGet<ResponseTimeRes>("responseTime", p),
    dm ? apiGet<DailyRes>("daily", { financialYear: fy, month: dm }).catch(() => null) : Promise.resolve(null),
    dm ? apiGet<RecordsRes>("records", { financialYear: fy, month: dm }) : Promise.resolve(null)
  ]);
  periodSummary.value = s;
  byShift.value = sh;
  responseTime.value = rt;
  daily.value = d;
  records.value = rec?.records ?? [];
}

async function fetchAll(): Promise<void> {
  if (loading.value) return;
  loading.value = true;
  errorMsg.value = null;
  try {
    if (!fiscalYears.value.length) await fetchYears();
    if (fiscalYear.value == null) return;

    const params = { financialYear: fiscalYear.value };
    const [ys, mo] = await Promise.all([
      apiGet<SummaryRes>("summary", params),
      apiGet<MonthlyRes>("monthly", params)
    ]);
    yearSummary.value = ys;
    monthly.value = mo;
    await fetchPeriod();

    updateTimestamp();
    animKey.value++;
    kpiAnimKey.value++;
    await nextTick();
    renderMonthlyChart();
    renderMonthlyPie();
    renderDailyChart();
  } catch (e) {
    errorMsg.value = (e as Error).message;
    console.error("[EmsDashboard] fetchAll:", e);
  } finally {
    loading.value = false;
  }
}

/** เปลี่ยนเดือน → โหลดเฉพาะส่วนที่ขึ้นกับเดือน (กราฟรายเดือนเหมือนเดิม แค่ไฮไลต์เดือน) */
async function fetchMonthOnly(): Promise<void> {
  try {
    errorMsg.value = null;
    await fetchPeriod();
    updateTimestamp();
    kpiAnimKey.value++;
    await nextTick();
    renderMonthlyChart(false);
    renderDailyChart();
  } catch (e) {
    errorMsg.value = (e as Error).message;
  }
}

/** ล้าง cache ฝั่ง backend แล้วโหลดใหม่ทั้งหมด */
async function hardRefresh(): Promise<void> {
  refreshing.value = true;
  try {
    await apiRequest("refresh", {}, "POST");
    fiscalYears.value = [];
    await fetchAll();
  } catch (e) {
    errorMsg.value = (e as Error).message;
  } finally {
    refreshing.value = false;
  }
}

/* ════════════════════════════════════════════════
   Chart instance registry
   ════════════════════════════════════════════════ */

const charts = new Map<string, Chart>();

function destroyChart(key: string): void {
  charts.get(key)?.destroy();
  charts.delete(key);
}

function destroyAllCharts(): void {
  for (const chart of charts.values()) chart.destroy();
  charts.clear();
}

function resizeAllCharts(): void {
  for (const chart of charts.values()) chart.resize();
}

/* ── Cross highlight: legend ↔ doughnut ── */
function highlightPieSegment(index: number): void {
  highlightedPieIndex.value = index;
  const chart = charts.get("monthlyPie");
  if (!chart) return;
  chart.setActiveElements([{ datasetIndex: 0, index }]);
  chart.tooltip?.setActiveElements([{ datasetIndex: 0, index }], { x: 0, y: 0 });
  chart.update("none");
}

function unhighlightPieSegment(): void {
  highlightedPieIndex.value = null;
  const chart = charts.get("monthlyPie");
  if (!chart) return;
  chart.setActiveElements([]);
  chart.tooltip?.setActiveElements([], { x: 0, y: 0 });
  chart.update("none");
}

/* ════════════════════════════════════════════════
   Chart.js plugins: line reveal + crosshair, doughnut reveal, month band
   ════════════════════════════════════════════════ */

const lineRevealPlugin = {
  id: "lineReveal",
  beforeDraw(chart: Chart) {
    const meta = (chart as any).__reveal;
    if (!meta || meta.progress >= 1) return;
    const { ctx, chartArea } = chart;
    const revealX = chartArea.left + (chartArea.right - chartArea.left) * meta.progress;
    ctx.save();
    ctx.beginPath();
    ctx.rect(chartArea.left, 0, revealX - chartArea.left, chart.height);
    ctx.clip();
  },
  afterDraw(chart: Chart) {
    const meta = (chart as any).__reveal;
    if (!meta || meta.progress >= 1) return;
    chart.ctx.restore();
  },
  afterRender(chart: Chart) {
    const active = chart.getActiveElements();
    if (!active.length) return;
    const { ctx, chartArea } = chart;
    const x = active[0]!.element.x;
    ctx.save();
    ctx.beginPath();
    ctx.setLineDash([4, 4]);
    ctx.strokeStyle = "rgba(100, 116, 139, 0.3)";
    ctx.lineWidth = 1;
    ctx.moveTo(x, chartArea.top);
    ctx.lineTo(x, chartArea.bottom);
    ctx.stroke();
    ctx.restore();
  }
};

function startReveal(
  chart: Chart,
  prop: "__reveal" | "__doughnutReveal",
  duration: number,
  ease: (t: number) => number
): void {
  const meta = { progress: 0 };
  (chart as any)[prop] = meta;
  const t0 = performance.now();
  function tick(now: number) {
    if (!(chart as any).ctx || !chart.canvas) return; // กราฟถูก destroy ระหว่าง animation
    const raw = Math.min((now - t0) / duration, 1);
    meta.progress = ease(raw);
    chart.draw();
    if (raw < 1) requestAnimationFrame(tick);
    else {
      meta.progress = 1;
      chart.draw();
    }
  }
  requestAnimationFrame(tick);
}

const doughnutRevealPlugin = {
  id: "doughnutReveal",
  beforeDraw(chart: Chart) {
    const meta = (chart as any).__doughnutReveal;
    if (!meta || meta.progress >= 1) return;
    const { ctx, chartArea } = chart;
    const cx = (chartArea.left + chartArea.right) / 2;
    const cy = (chartArea.top + chartArea.bottom) / 2;
    const r = Math.max(chart.width, chart.height);
    const start = -Math.PI / 2;
    ctx.save();
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.arc(cx, cy, r, start, start + Math.PI * 2 * meta.progress);
    ctx.closePath();
    ctx.clip();
  },
  afterDraw(chart: Chart) {
    const meta = (chart as any).__doughnutReveal;
    if (!meta || meta.progress >= 1) return;
    chart.ctx.restore();
  }
};

/** แถบไฮไลต์เดือนที่เลือก */
const monthBandPlugin = {
  id: "monthBand",
  beforeDatasetsDraw(chart: Chart) {
    if (!selectedMonth.value) return;
    const idx = FISCAL_MONTH_ORDER.indexOf(selectedMonth.value as (typeof FISCAL_MONTH_ORDER)[number]);
    const xScale = chart.scales["x"];
    if (idx < 0 || !xScale) return;
    const x = xScale.getPixelForValue(idx);
    const w = (chart.chartArea.right - chart.chartArea.left) / FISCAL_MONTH_ORDER.length;
    const { ctx, chartArea } = chart;
    ctx.save();
    ctx.fillStyle = "rgba(67, 97, 238, 0.07)";
    ctx.fillRect(x - w / 2, chartArea.top, w, chartArea.bottom - chartArea.top);
    ctx.restore();
  }
};

function baseTooltipStyle(): Record<string, unknown> {
  return {
    backgroundColor: TOOLTIP_BG,
    titleColor: "#fff",
    bodyColor: "rgba(255,255,255,0.9)",
    titleFont: { ...CHART_FONT, weight: "bold" as const, size: 14 },
    bodyFont: { ...CHART_FONT, size: 13 },
    padding: { top: 12, bottom: 12, left: 16, right: 16 },
    cornerRadius: 14,
    titleMarginBottom: 8
  };
}

/* ════════════════════════════════════════════════
   Chart rendering
   ════════════════════════════════════════════════ */

function renderMonthlyChart(animate = true): void {
  destroyChart("monthly");
  const def = selectedMetric.value;
  if (!monthlyChartRef.value || !monthly.value) return;

  const mobile = isMobile();
  const months = FISCAL_MONTH_ORDER.map(mm => monthly.value!.months.find(x => x.month === mm));
  const labels = FISCAL_MONTH_ORDER.map(mm => THAI_MONTHS_SHORT[mm] ?? String(mm));
  const values = months.map(m => monthValue(def, m));
  const maxVal = Math.max(0, ...values.map(v => v ?? 0));

  const chart = new Chart(monthlyChartRef.value, {
    type: "line",
    data: {
      labels,
      datasets: [
        {
          label: def.label,
          data: values,
          spanGaps: false,
          borderColor: def.color,
          borderWidth: 3,
          backgroundColor: hexA(def.color, 0.14),
          fill: true,
          tension: 0.4,
          pointBackgroundColor: "#fff",
          pointBorderColor: def.color,
          pointBorderWidth: 2.5,
          pointRadius: mobile ? 4 : 6,
          pointHoverRadius: mobile ? 8 : 11,
          pointHoverBackgroundColor: def.color,
          pointHoverBorderColor: "#fff",
          pointHoverBorderWidth: 3.5
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: "index", intersect: false },
      animation: false as any,
      plugins: {
        legend: { display: false },
        tooltip: {
          ...baseTooltipStyle(),
          displayColors: false,
          caretSize: 7,
          caretPadding: 8,
          callbacks: {
            title(items) {
              const mm = FISCAL_MONTH_ORDER[items[0]?.dataIndex ?? 0]!;
              const yearBE = (fiscalYear.value ?? 0) - (mm >= 10 ? 1 : 0);
              return `${THAI_MONTHS_FULL[mm]} พ.ศ. ${yearBE}`;
            },
            label(ctx) {
              const v = ctx.parsed.y;
              if (v == null) return "ไม่มีข้อมูล";
              const m = months[ctx.dataIndex];
              const lines = [`${def.short}: ${fmtMetric(def, v)} ${def.unit}`];
              if (m && def.key === "total") lines.push(`ALS ${m.als} · BLS ${m.bls}`);
              if (m && def.key === "km10") lines.push(`ผ่าน ${m.km10min10.pass} / ${m.km10min10.total} ราย`);
              if (m && def.key === "leave")
                lines.push(`ผ่าน ${m.leaveBase10min.pass} / ${m.leaveBase10min.total} เคส`);
              if (m && def.key === "avg") lines.push(`รวม ${m.totalMinutes} นาที`);
              return lines;
            }
          }
        }
      },
      scales: {
        x: {
          grid: { display: false },
          border: { display: false },
          ticks: {
            color: TICK_COLOR,
            font: { ...CHART_FONT, size: mobile ? 9 : 12 },
            maxRotation: 0,
            autoSkip: false
          }
        },
        y: {
          beginAtZero: true,
          suggestedMax:
            def.kind === "percent" ? 100 : def.kind === "time" ? Math.ceil(maxVal + 1) : Math.ceil(maxVal * 1.15) || 10,
          max: def.kind === "percent" ? 100 : undefined,
          grid: { color: GRID_COLOR, drawTicks: false },
          border: { display: false },
          ticks: {
            color: TICK_COLOR,
            font: { ...CHART_FONT, size: mobile ? 10 : 12 },
            padding: 8,
            precision: def.kind === "count" ? 0 : undefined,
            callback: v => (def.kind === "percent" ? `${v}%` : def.kind === "time" ? `${v} น.` : `${v}`)
          }
        }
      }
    },
    plugins: [lineRevealPlugin, monthBandPlugin]
  });

  charts.set("monthly", chart);
  if (animate) startReveal(chart, "__reveal", mobile ? 1200 : 1600, t => 1 - Math.pow(1 - t, 3));
}

function renderMonthlyPie(animate = true): void {
  destroyChart("monthlyPie");
  const canvas = monthlyPieRef.value;
  const months = FISCAL_MONTH_ORDER.map(mm => monthly.value?.months.find(x => x.month === mm)).filter(
    (m): m is MonthlyItem => !!m && m.total > 0
  );
  const labels = months.map(m => THAI_MONTHS_SHORT[m.month] ?? String(m.month));
  const values = months.map(m => m.total);
  monthlyPieLegend.value = buildLegendItems(labels, values, PALETTE_TEAL);
  if (!canvas || !values.length) return;

  const mobile = isMobile();
  const total = values.reduce((a, b) => a + b, 0);
  const colors = values.map((_, i) => PALETTE_TEAL[i % PALETTE_TEAL.length]!);

  const chart = new Chart<"doughnut">(canvas, {
    type: "doughnut",
    data: {
      labels,
      datasets: [
        {
          data: values,
          backgroundColor: colors,
          hoverBackgroundColor: colors.map(c => c + "DD"),
          borderWidth: 2,
          borderColor: "#fff",
          hoverBorderColor: "#fff",
          hoverOffset: 10
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      cutout: "52%",
      animation: false as any,
      layout: { padding: mobile ? 4 : 12 },
      onHover(_e, elements) {
        highlightedPieIndex.value = elements.length ? elements[0]!.index : null;
      },
      plugins: {
        legend: { display: false },
        tooltip: {
          ...baseTooltipStyle(),
          displayColors: true,
          callbacks: {
            title: items => labels[items[0]?.dataIndex ?? 0] ?? "",
            label(ctx) {
              const val = Math.round(ctx.parsed ?? 0);
              const pct = total > 0 ? Math.round((val / total) * 100) : 0;
              return ` ${val.toLocaleString("th-TH")} ราย (${pct}%)`;
            }
          }
        }
      }
    },
    plugins: [doughnutRevealPlugin]
  });

  charts.set("monthlyPie", chart);
  if (animate) startReveal(chart, "__doughnutReveal", mobile ? 1000 : 1400, t => 1 - Math.pow(1 - t, 4));
}

function renderDailyChart(): void {
  destroyChart("daily");
  const d = daily.value;
  if (!dailyChartRef.value || !d) return;

  const mobile = isMobile();
  const labels = d.days.map(x => String(x.day));

  const chart = new Chart(dailyChartRef.value, {
    type: "bar",
    data: {
      labels,
      datasets: [
        {
          label: "ALS",
          data: d.days.map(x => x.als),
          backgroundColor: hexA(COLOR.als, 0.85),
          hoverBackgroundColor: COLOR.als,
          borderRadius: 4,
          stack: "s",
          maxBarThickness: 22
        },
        {
          label: "BLS",
          data: d.days.map(x => x.bls),
          backgroundColor: hexA(COLOR.bls, 0.85),
          hoverBackgroundColor: COLOR.bls,
          borderRadius: 4,
          stack: "s",
          maxBarThickness: 22
        }
      ]
    },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: "index", intersect: false },
      animation: { duration: 700, easing: "easeOutQuart" },
      plugins: {
        legend: { display: false },
        tooltip: {
          ...baseTooltipStyle(),
          callbacks: {
            title: items => {
              const day = d.days[items[0]?.dataIndex ?? 0];
              return day ? `${day.day} ${THAI_MONTHS_FULL[d.month]} ${d.yearBE}` : "";
            },
            label: ctx => ` ${ctx.dataset.label}: ${ctx.parsed.y} ราย`,
            footer: items => {
              const day = d.days[items[0]?.dataIndex ?? 0];
              if (!day) return "";
              return `ดึก ${day.shifts["ดึก"].total} · เช้า ${day.shifts["เช้า"].total} · บ่าย ${day.shifts["บ่าย"].total}`;
            }
          }
        }
      },
      scales: {
        x: {
          stacked: true,
          grid: { display: false },
          border: { display: false },
          ticks: {
            color: TICK_COLOR,
            font: { ...CHART_FONT, size: mobile ? 8 : 11 },
            maxRotation: 0,
            autoSkip: mobile
          }
        },
        y: {
          stacked: true,
          beginAtZero: true,
          grid: { color: GRID_COLOR, drawTicks: false },
          border: { display: false },
          ticks: { color: TICK_COLOR, font: { ...CHART_FONT, size: mobile ? 10 : 12 }, padding: 8, precision: 0 }
        }
      }
    }
  });

  charts.set("daily", chart);
}

/* ════════════════════════════════════════════════
   Resize (debounced)
   ════════════════════════════════════════════════ */

let resizeTimer: ReturnType<typeof setTimeout> | null = null;
let lastMobile = isMobile();

function handleResize(): void {
  if (resizeTimer) clearTimeout(resizeTimer);
  resizeTimer = setTimeout(() => {
    const mobile = isMobile();
    if (mobile !== lastMobile) {
      lastMobile = mobile;
      renderMonthlyChart(false);
      renderMonthlyPie(false);
      renderDailyChart();
    } else {
      resizeAllCharts();
    }
  }, 200);
}

/* ════════════════════════════════════════════════
   Lifecycle
   ════════════════════════════════════════════════ */

onMounted(() => {
  window.addEventListener("resize", handleResize);
  void fetchAll();
});

watch(fiscalYear, (val, old) => {
  if (old != null && val !== old) {
    selectedMonth.value = null;
    void fetchAll();
  }
});

watch(selectedMonth, () => {
  if (!loading.value) void fetchMonthOnly();
});

watch(selectedKey, () => {
  renderMonthlyChart();
});

onUnmounted(() => {
  window.removeEventListener("resize", handleResize);
  if (resizeTimer) clearTimeout(resizeTimer);
  destroyAllCharts();
});
</script>

<style scoped>
.dashboard-page {
  --bg: #eeeef4;
  --card: #ffffff;
  --hero-from: #161b40;
  --hero-to: #2b3580;
  --text-1: #1b2559;
  --text-2: #6b7a99;
  --text-3: #a0aec0;
  --border: rgba(27, 37, 89, 0.06);
  --shadow-sm: 0 1px 4px rgba(27, 37, 89, 0.05);
  --shadow-md: 0 6px 24px rgba(27, 37, 89, 0.07);
  --shadow-lg: 0 12px 40px rgba(27, 37, 89, 0.1);
  --pass: #10b981;
  --pass-text: #047857;
  --fail: #ef4444;
  --fail-text: #b91c1c;
  --indigo: #4361ee;
  --r: 18px;
  --r-sm: 14px;

  background: var(--bg);
  font-family: "Sarabun", "Inter", sans-serif;
  padding-bottom: 16px;
}

.fade-enter-active,
.fade-leave-active {
  transition:
    opacity 0.3s ease,
    transform 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}

@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
@keyframes barGrow {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
@keyframes cardPop {
  0% {
    opacity: 0;
    transform: translateY(20px) scale(0.95);
  }
  60% {
    transform: translateY(-3px) scale(1.01);
  }
  100% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.anim-slide-up {
  animation: fadeSlideUp 0.5s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}
.anim-bar-grow {
  transform-origin: left center;
  animation: barGrow 0.7s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}
.anim-fade-in {
  animation: fadeIn 0.4s ease both;
  animation-delay: var(--delay, 0s);
}
.stat-card {
  animation: cardPop 0.6s cubic-bezier(0.22, 1, 0.36, 1) both;
  animation-delay: var(--delay, 0s);
}

@media (prefers-reduced-motion: reduce) {
  .anim-slide-up,
  .anim-bar-grow,
  .anim-fade-in,
  .stat-card {
    animation: none !important;
  }
}

/* ── Hero ── */
.hero-header {
  position: relative;
  background: linear-gradient(145deg, var(--hero-from), var(--hero-to));
  padding: 36px 32px 80px;
  border-radius: 0 0 32px 32px;
  overflow: hidden;
  margin-bottom: -44px;
  z-index: 1;
}
.hero-decor {
  position: absolute;
  border-radius: 50%;
  pointer-events: none;
  opacity: 0.07;
  background: #fff;
}
.hero-decor--1 {
  width: 280px;
  height: 280px;
  top: -80px;
  right: -60px;
}
.hero-decor--2 {
  width: 140px;
  height: 140px;
  bottom: 30px;
  left: -40px;
  opacity: 0.05;
}
.hero-decor--3 {
  width: 60px;
  height: 60px;
  top: 40px;
  right: 35%;
  opacity: 0.09;
}
.hero-inner {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  max-width: 1280px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}
.hero-eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  font-weight: 600;
  color: rgba(255, 255, 255, 0.5);
  letter-spacing: 1.2px;
  text-transform: uppercase;
  margin-bottom: 8px;
}
.hero-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.5);
  animation: pulse-dot 2.5s ease-in-out infinite;
}
@keyframes pulse-dot {
  0%,
  100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.5;
    transform: scale(0.8);
  }
}
.hero-title {
  font-size: 32px;
  font-weight: 800;
  color: #fff;
  font-family: "Inter", "Sarabun", sans-serif;
  letter-spacing: -0.8px;
  line-height: 1.1;
}
.hero-subtitle {
  font-size: 14px;
  color: rgba(255, 255, 255, 0.5);
  margin-top: 6px;
}

/* ── Stat cards ── */
.card-row {
  display: grid;
  grid-template-columns: repeat(var(--cols, 4), 1fr);
  gap: 16px;
  max-width: 1280px;
  margin: 28px auto 0;
  position: relative;
  z-index: 3;
}
.stat-card {
  position: relative;
  display: flex;
  align-items: center;
  gap: 16px;
  background: var(--card);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: var(--r);
  padding: 22px 20px;
  box-shadow: var(--shadow-md);
  overflow: hidden;
  transition:
    transform 0.3s cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 0.3s;
}
.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}
.stat-card__shine {
  position: absolute;
  top: 0;
  left: -100%;
  width: 60%;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(255, 255, 255, 0.06),
    transparent
  );
  transition: left 0.6s;
  pointer-events: none;
}
.stat-card:hover .stat-card__shine {
  left: 120%;
}
.stat-card__icon {
  width: 52px;
  height: 52px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}
.stat-card__body {
  display: flex;
  flex-direction: column;
  min-width: 0;
}
.stat-card__label {
  font-size: 11px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  margin-bottom: 6px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.stat-card__row {
  display: flex;
  align-items: baseline;
  gap: 6px;
}
.stat-card__value {
  font-size: 30px;
  font-weight: 800;
  line-height: 1;
  font-family: "Inter", "Sarabun", sans-serif;
  letter-spacing: -0.8px;
}
.stat-card__unit {
  font-size: 13px;
  color: var(--text-3);
  font-weight: 500;
}
.stat-card__hint {
  font-size: 11px;
  color: var(--text-3);
  margin-top: 6px;
}
.stat-card--counting {
  border-color: rgba(255, 255, 255, 0.25);
}
.stat-card__value--counting {
  font-variant-numeric: tabular-nums;
}
.stat-card__icon--pulse {
  animation: icon-pulse 0.8s ease-in-out infinite alternate;
}
@keyframes icon-pulse {
  0% {
    transform: scale(1);
    opacity: 0.85;
  }
  100% {
    transform: scale(1.08);
    opacity: 1;
  }
}

/* ── Content ── */
.content-area {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 24px;
  position: relative;
  z-index: 2;
}
.filter-bar {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--r);
  padding: 16px 20px;
  box-shadow: var(--shadow-sm);
  margin: 20px 0;
}
.filter-bar__label {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  margin-bottom: 12px;
}
.filter-bar__fields {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}
.filter-field {
  flex: 0 1 auto;
}
.filter-field :deep(.q-field__control) {
  border-radius: 12px !important;
}
.filter-field :deep(.q-field__native),
.filter-field :deep(.q-field__label) {
  font-size: 13px;
}
.fiscal-field {
  width: 340px;
  max-width: 100%;
}
.month-field {
  width: 260px;
  max-width: 100%;
}

.alert {
  display: flex;
  align-items: center;
  gap: 10px;
  border-radius: var(--r-sm);
  padding: 12px 16px;
  margin-bottom: 20px;
  font-size: 13px;
  border: 1px solid var(--border);
}
.alert__text {
  flex: 1;
}
.alert--error {
  background: rgba(239, 68, 68, 0.08);
  color: var(--fail-text);
}
.alert--info {
  background: var(--card);
  color: var(--text-2);
}

/* ── Panel ── */
.panel {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: var(--r);
  padding: 24px;
  box-shadow: var(--shadow-sm);
  margin-bottom: 20px;
  overflow: hidden;
  transition: box-shadow 0.3s;
}
.panel:hover {
  box-shadow: var(--shadow-md);
}
.panel--flat {
  padding: 4px 8px;
}
.panel__head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
  flex-wrap: wrap;
  gap: 8px;
}
.panel__title {
  display: flex;
  align-items: center;
  font-size: 16px;
  font-weight: 700;
  color: var(--text-1);
}
.panel__sub {
  font-size: 13px;
  color: var(--text-2);
  margin-top: 3px;
  max-width: 640px;
}
.panel__canvas {
  position: relative;
  width: 100%;
  box-sizing: border-box;
}
.panel__canvas canvas {
  display: block;
  width: 100% !important;
  height: 100% !important;
}
.panel__canvas--monthly {
  height: 380px;
}
.panel__canvas--doughnut {
  height: 300px;
}

.tab-row {
  display: flex;
  gap: 8px;
  overflow-x: auto;
  margin-bottom: 16px;
  scrollbar-width: none;
}
.tab-chip {
  flex: none;
  border: 1px solid var(--border);
  background: rgba(27, 37, 89, 0.04);
  color: var(--text-2);
  font:
    600 12px "Sarabun",
    sans-serif;
  padding: 6px 14px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.2s;
}
.tab-chip:hover {
  background: rgba(67, 97, 238, 0.08);
  color: var(--indigo);
}
.tab-chip--on {
  background: var(--indigo);
  border-color: var(--indigo);
  color: #fff;
  box-shadow: 0 4px 12px rgba(67, 97, 238, 0.3);
}
.tab-chip--on:hover {
  background: var(--indigo);
  color: #fff;
}

.chart-combo {
  display: flex;
  gap: 24px;
  align-items: flex-start;
}
.chart-combo__bar {
  flex: 3;
  min-width: 0;
}
.chart-combo__pie {
  flex: 2;
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* ── HTML bar ── */
.hbar {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.hbar__row {
  display: flex;
  align-items: center;
  gap: 10px;
  position: relative;
  cursor: pointer;
  padding: 6px 8px;
  border-radius: 10px;
  margin: -4px -6px;
  transition:
    opacity 0.3s ease,
    background 0.3s ease,
    transform 0.2s ease;
}
.hbar__row--active {
  background: rgba(67, 97, 238, 0.06);
  transform: scale(1.01);
}
.hbar__row--dimmed {
  opacity: 0.35;
}
.hbar__row:hover {
  background: rgba(0, 0, 0, 0.025);
}
.hbar__rank {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-3);
  min-width: 28px;
  text-align: center;
  flex-shrink: 0;
}
.hbar__info {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 5px;
}
.hbar__label-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 8px;
}
.hbar__label {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-1);
  line-height: 1.35;
  word-break: break-word;
}
.hbar__track {
  display: flex;
  align-items: center;
  gap: 8px;
  height: 28px;
  background: rgba(0, 0, 0, 0.03);
  border-radius: 8px;
  position: relative;
}
.hbar__fill {
  height: 100%;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding: 0 10px;
  min-width: 4px;
  transition: filter 0.2s;
}
.hbar__fill--pass {
  background: linear-gradient(
    90deg,
    rgba(16, 185, 129, 0.55),
    rgba(5, 150, 105, 0.95)
  );
}
.hbar__fill--fail {
  background: linear-gradient(
    90deg,
    rgba(239, 68, 68, 0.5),
    rgba(220, 38, 38, 0.95)
  );
}
.hbar__fill--indigo {
  background: linear-gradient(
    90deg,
    rgba(67, 97, 238, 0.5),
    rgba(67, 97, 238, 0.95)
  );
}
.hbar__fill--coral {
  background: linear-gradient(
    90deg,
    rgba(232, 109, 58, 0.55),
    rgba(220, 80, 40, 0.95)
  );
}
.hbar__target {
  position: absolute;
  top: -4px;
  bottom: -4px;
  width: 2px;
  border-radius: 1px;
  background: var(--text-1);
  transform: translateX(-1px);
}
.hbar__val-inside {
  font-size: 11px;
  font-weight: 700;
  color: #fff;
  white-space: nowrap;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}
.hbar__val-outside {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-2);
  white-space: nowrap;
  flex-shrink: 0;
}
.hbar__meta {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 4px 10px;
  font-size: 12px;
  color: var(--text-2);
  font-variant-numeric: tabular-nums;
}
.hbar__empty {
  text-align: center;
  padding: 32px;
  color: var(--text-3);
  font-size: 13px;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  flex-shrink: 0;
  font-size: 11px;
  font-weight: 700;
  padding: 2px 8px;
  border-radius: 20px;
  white-space: nowrap;
}
.status-pill--pass {
  background: rgba(16, 185, 129, 0.1);
  color: var(--pass-text);
}
.status-pill--fail {
  background: rgba(239, 68, 68, 0.09);
  color: var(--fail-text);
}
.status-pill--no-target,
.status-pill--no-data {
  background: rgba(27, 37, 89, 0.06);
  color: var(--text-2);
}
.txt-pass {
  color: var(--pass-text);
}
.txt-fail {
  color: var(--fail-text);
}

/* ── Pie + legend ── */
.pie-heading {
  font-size: 14px;
  font-weight: 700;
  color: var(--text-2);
  margin-bottom: 12px;
}
.legend-inline {
  display: flex;
  align-items: center;
  gap: 7px;
}
.legend-inline__dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}
.legend-inline__text {
  font-size: 12px;
  color: var(--text-2);
}
.html-legend {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 4px 20px;
  margin-top: 16px;
}
.html-legend__row {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 6px;
  min-width: 0;
  border-radius: 8px;
  cursor: pointer;
  transition:
    background 0.2s ease,
    opacity 0.3s ease,
    transform 0.2s ease;
}
.html-legend__row:hover {
  background: rgba(0, 0, 0, 0.03);
}
.html-legend__row--active {
  background: rgba(0, 0, 0, 0.04);
  transform: scale(1.02);
}
.html-legend__row--dimmed {
  opacity: 0.3;
}
.html-legend__dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  flex-shrink: 0;
  transition: transform 0.2s ease;
}
.html-legend__row:hover .html-legend__dot,
.html-legend__row--active .html-legend__dot {
  transform: scale(1.3);
}
.html-legend__name {
  font-size: 13px;
  color: var(--text-1);
  font-weight: 500;
  flex: 1;
  min-width: 0;
}
.html-legend__pct {
  font-size: 12px;
  color: var(--text-2);
  font-weight: 600;
  flex-shrink: 0;
}

.tag {
  display: inline-flex;
  align-items: center;
  font-size: 11px;
  font-weight: 700;
  padding: 5px 14px;
  border-radius: 20px;
}
.tag--teal {
  background: rgba(14, 165, 160, 0.09);
  color: #0d9488;
}
.tag--coral {
  background: rgba(242, 132, 92, 0.09);
  color: #e86d3a;
}

/* ── Segmented ── */
.seg {
  display: inline-flex;
  background: rgba(27, 37, 89, 0.05);
  border-radius: 12px;
  padding: 3px;
}
.seg__btn {
  border: 0;
  background: transparent;
  color: var(--text-2);
  font:
    600 12px "Sarabun",
    sans-serif;
  padding: 6px 14px;
  border-radius: 9px;
  cursor: pointer;
  transition: all 0.2s;
}
.seg__btn--on {
  background: var(--card);
  color: var(--text-1);
  box-shadow: var(--shadow-sm);
}
.seg__btn {
  display: inline-flex;
  align-items: center;
  gap: 4px;
}
.seg-group {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

/* ── Infographic ── */
.info-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(290px, 100%), 1fr));
  gap: 16px;
}
.info-card {
  --accent: var(--indigo);
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 18px 18px 14px;
  border-radius: var(--r-sm);
  background: linear-gradient(
    180deg,
    color-mix(in srgb, var(--accent) 6%, #fff),
    #fff 55%
  );
  border: 1px solid var(--border);
  overflow: hidden;
  transition:
    transform 0.25s cubic-bezier(0.22, 1, 0.36, 1),
    box-shadow 0.25s,
    border-color 0.25s;
}
.info-card::before {
  content: "";
  position: absolute;
  inset: 0 0 auto 0;
  height: 4px;
  background: var(--accent);
}
.info-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}
.info-card--active {
  border-color: color-mix(in srgb, var(--accent) 45%, transparent);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--accent) 14%, transparent);
}
.info-card--click {
  cursor: pointer;
}
.info-card__top {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  min-height: 40px;
}
.info-card__code {
  flex-shrink: 0;
  font-size: 11px;
  font-weight: 800;
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 12%, transparent);
  padding: 3px 8px;
  border-radius: 8px;
}
.info-card__name {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-1);
  line-height: 1.4;
}
.info-card__figure {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 4px 6px;
}
.info-card__big {
  font:
    800 36px/1 "Inter",
    "Sarabun",
    sans-serif;
  letter-spacing: -1px;
  color: var(--accent);
  font-variant-numeric: tabular-nums;
}
.info-card__unit {
  font-size: 13px;
  font-weight: 600;
  color: var(--text-3);
}
.info-card__share {
  margin-left: auto;
  font-size: 11px;
  font-weight: 700;
  color: var(--accent);
  background: color-mix(in srgb, var(--accent) 10%, transparent);
  padding: 3px 9px;
  border-radius: 20px;
}
.info-card__foot {
  display: flex;
  align-items: center;
  gap: 4px;
  font-size: 12px;
  color: var(--text-2);
  border-top: 1px dashed var(--border);
  padding-top: 10px;
}

/* mini bar chart 12 เดือน */
.mini-bars__plot {
  position: relative;
  display: flex;
  align-items: flex-end;
  gap: 4px;
  height: 64px;
  padding-bottom: 1px;
  border-bottom: 1px solid rgba(27, 37, 89, 0.08);
}
.mini-bars__col {
  flex: 1;
  height: 100%;
  display: flex;
  align-items: flex-end;
  border-radius: 4px;
  cursor: default;
}
.mini-bars__col--on {
  background: rgba(67, 97, 238, 0.08);
}
.mini-bars__bar {
  width: 100%;
  min-height: 2px;
  border-radius: 4px 4px 2px 2px;
  background: color-mix(in srgb, var(--accent) 45%, transparent);
  transform-origin: bottom;
  animation: barRise 0.6s cubic-bezier(0.22, 1, 0.36, 1) both;
  transition: filter 0.2s;
}
.mini-bars__col:hover .mini-bars__bar {
  filter: brightness(0.9);
}
.mini-bars__col--peak .mini-bars__bar {
  background: var(--accent);
}
.mini-bars__col--pass .mini-bars__bar {
  background: var(--pass);
}
.mini-bars__col--fail .mini-bars__bar {
  background: var(--fail);
}
.mini-bars__col--neutral .mini-bars__bar {
  background: var(--indigo);
}
.mini-bars__col--none .mini-bars__bar {
  background: rgba(27, 37, 89, 0.1);
}
.mini-bars__target {
  position: absolute;
  left: 0;
  right: 0;
  border-top: 1.5px dashed rgba(27, 37, 89, 0.45);
  pointer-events: none;
  z-index: 1;
}
.mini-bars__labels {
  display: flex;
  gap: 4px;
  margin-top: 4px;
}
.mini-bars__labels span {
  flex: 1;
  text-align: center;
  font-size: 9px;
  color: var(--text-3);
  white-space: nowrap;
  overflow: hidden;
}
.mini-bars__labels .mini-bars__lbl--on {
  color: var(--indigo);
  font-weight: 700;
}
@keyframes barRise {
  from {
    transform: scaleY(0);
  }
  to {
    transform: scaleY(1);
  }
}

/* วงแหวนค่าทั้งปี */
.info-ring-row {
  display: flex;
  align-items: center;
  gap: 16px;
}
.info-ring {
  --p: 0;
  flex-shrink: 0;
  width: 96px;
  height: 96px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: conic-gradient(
    var(--accent) calc(var(--p) * 1%),
    rgba(27, 37, 89, 0.07) 0
  );
}
.info-ring__inner {
  width: 74px;
  height: 74px;
  border-radius: 50%;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
}
.info-ring__val {
  font:
    800 20px/1 "Inter",
    "Sarabun",
    sans-serif;
  color: var(--accent);
  letter-spacing: -0.5px;
}
.info-ring__pct {
  font-size: 11px;
  font-weight: 700;
  color: var(--text-3);
  margin-left: 1px;
}
.info-ring-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 6px;
  min-width: 0;
}
.info-ring-meta__line {
  font-size: 12px;
  color: var(--text-2);
}

@media (prefers-reduced-motion: reduce) {
  .mini-bars__bar {
    animation: none !important;
  }
}

/* ── สรุปตัวชี้วัด (ใต้กราฟเส้น) ── */
.ind-sum {
  --accent: var(--indigo);
  margin-top: 20px;
  padding-top: 18px;
  border-top: 1px dashed rgba(27, 37, 89, 0.1);
}
.ind-sum__head {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  font-weight: 700;
  color: var(--text-1);
  margin-bottom: 12px;
}
.ind-sum__grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
.ind-sum__tile {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(27, 37, 89, 0.03);
  border: 1px solid var(--border);
  min-width: 0;
}
.ind-sum__tile--main {
  background: color-mix(in srgb, var(--accent) 8%, #fff);
  border-color: color-mix(in srgb, var(--accent) 25%, transparent);
}
.ind-sum__label {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  font-size: 11px;
  font-weight: 600;
  color: var(--text-2);
  text-transform: uppercase;
  letter-spacing: 0.4px;
}
.ind-sum__big {
  font:
    800 34px/1.05 "Inter",
    "Sarabun",
    sans-serif;
  letter-spacing: -1px;
  color: var(--accent);
}
.ind-sum__big small,
.ind-sum__val small {
  font-size: 0.5em;
  font-weight: 600;
  color: var(--text-3);
  letter-spacing: 0;
}
.ind-sum__val {
  font:
    800 20px/1.15 "Inter",
    "Sarabun",
    sans-serif;
  color: var(--text-1);
  letter-spacing: -0.4px;
}
.ind-sum__sub {
  display: inline-flex;
  align-items: center;
  gap: 3px;
  font-size: 12px;
  color: var(--text-2);
  font-variant-numeric: tabular-nums;
}
.ind-sum__dots {
  display: flex;
  gap: 3px;
  margin-top: 2px;
}
.ind-sum__dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  cursor: default;
}
.ind-sum__dot--pass {
  background: var(--pass);
}
.ind-sum__dot--fail {
  background: var(--fail);
}
.ind-sum__dot--neutral {
  background: var(--indigo);
}
.ind-sum__dot--none {
  background: rgba(27, 37, 89, 0.12);
}
.ind-sum__insight {
  display: flex;
  align-items: flex-start;
  gap: 8px;
  margin-top: 12px;
  padding: 12px 14px;
  border-radius: 12px;
  background: rgba(245, 158, 11, 0.08);
  color: #92400e;
  font-size: 13px;
  line-height: 1.6;
}
.ind-sum__insight .q-icon {
  color: #f59e0b;
  flex-shrink: 0;
  margin-top: 2px;
}

@media (max-width: 599px) {
  .ind-sum__grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }
  .ind-sum__tile--main {
    grid-column: span 2;
  }
  .ind-sum__big {
    font-size: 28px;
  }
  .ind-sum__val {
    font-size: 17px;
  }
}

/* ── Table ── */
.table-wrap {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  margin: 0 -24px -24px;
}
.data-table {
  width: 100%;
  border-collapse: separate;
  border-spacing: 0;
  font-size: 13px;
  font-variant-numeric: tabular-nums;
}
.data-table th,
.data-table td {
  padding: 11px 10px;
  text-align: right;
  border-top: 1px solid var(--border);
  white-space: nowrap;
  color: var(--text-1);
}
.data-table th {
  font-size: 12px;
  font-weight: 700;
  color: var(--text-2);
  background: #f8f8fc;
}
.data-table tbody tr:hover td {
  background: rgba(67, 97, 238, 0.04);
}
.data-table__sticky {
  position: sticky;
  left: 0;
  z-index: 1;
  text-align: left !important;
  background: var(--card);
  white-space: normal !important;
  min-width: 240px;
  max-width: 380px;
  padding-left: 24px !important;
  box-shadow: 1px 0 0 var(--border);
}
th.data-table__sticky {
  background: #f8f8fc;
}
.data-table__code {
  display: inline-block;
  min-width: 30px;
  margin-right: 6px;
  font-weight: 700;
  color: var(--text-3);
}
.data-table__on {
  background: rgba(67, 97, 238, 0.07);
  color: var(--indigo) !important;
  font-weight: 700;
}
.data-table__null {
  color: var(--text-3) !important;
}
.data-table__total {
  font-weight: 800;
  padding-right: 24px !important;
}
.data-table td.txt-pass {
  color: var(--pass-text);
}
.data-table td.txt-fail {
  color: var(--fail-text);
}

.warn-list {
  margin: 0 0 12px;
  padding-left: 34px;
  color: var(--text-2);
  font-size: 13px;
  line-height: 1.8;
}

.twin-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}
.twin-grid .panel {
  margin-bottom: 0;
}
.dash-footer {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 4px;
  text-align: center;
  padding: 20px 16px 8px;
  font-size: 12px;
  color: var(--text-3);
}

/* ── Responsive ── */
.pie-body {
  display: flex;
  flex-direction: column;
}
.tab-row::-webkit-scrollbar {
  display: none;
}
.tab-row {
  scroll-snap-type: x proximity;
  -webkit-overflow-scrolling: touch;
}
.tab-chip {
  scroll-snap-align: start;
}
.hbar__label-row {
  flex-wrap: wrap;
}

/* จอใหญ่ (≥1600px): ขยายพื้นที่ให้กว้างขึ้น */
@media (min-width: 1600px) {
  .hero-inner,
  .card-row,
  .content-area {
    max-width: 1480px;
  }
  .panel__canvas--monthly {
    height: 420px;
  }
}

/* Tablet (600–1024px): โดนัทกับ legend วางคู่กัน ไม่ต้องเลื่อนยาว */
@media (min-width: 600px) and (max-width: 1024px) {
  .chart-combo__pie {
    width: 100%;
  }
  .pie-body {
    display: grid;
    grid-template-columns: minmax(220px, 280px) 1fr;
    align-items: center;
    gap: 24px;
  }
  .pie-body .html-legend {
    margin-top: 0;
  }
  .ind-sum__grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
@media (max-width: 1024px) {
  .twin-grid {
    grid-template-columns: 1fr;
  }
  /* แนวตั้งต้อง stretch ไม่งั้นกราฟหดตามเนื้อหา */
  .chart-combo {
    flex-direction: column;
    align-items: stretch;
  }
  .card-row {
    grid-template-columns: repeat(2, 1fr);
  }
}
@media (max-width: 768px) {
  .hero-header {
    padding: 28px 20px 72px;
    border-radius: 0 0 26px 26px;
  }
  .hero-title {
    font-size: 26px;
  }
  .content-area {
    padding: 0 16px;
  }
  .card-row {
    gap: 12px;
  }
  .stat-card {
    padding: 18px 16px;
    gap: 12px;
  }
  .stat-card__icon {
    width: 46px;
    height: 46px;
    border-radius: 12px;
  }
  .stat-card__value {
    font-size: 26px;
  }
  .panel {
    padding: 20px;
    border-radius: var(--r-sm);
  }
  .panel__canvas--monthly {
    height: 320px;
  }
  .panel__canvas--doughnut {
    height: 260px;
  }
  .fiscal-field {
    width: 280px;
  }
  .filter-bar {
    border-radius: var(--r-sm);
    padding: 14px 16px;
  }
  .chart-combo {
    flex-direction: column;
    gap: 16px;
  }
  .table-wrap {
    margin: 0 -20px -20px;
  }
}
@media (max-width: 599px) {
  .hero-header {
    padding: 24px 16px 68px;
    border-radius: 0 0 24px 24px;
    margin-bottom: -40px;
  }
  .hero-decor--1 {
    width: 180px;
    height: 180px;
    top: -50px;
    right: -40px;
  }
  .hero-decor--3 {
    display: none;
  }
  .hero-eyebrow {
    font-size: 10px;
  }
  .hero-title {
    font-size: 24px;
  }
  .hero-subtitle {
    font-size: 12px;
  }
  .card-row {
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-top: 20px;
  }
  .stat-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
    padding: 14px;
    border-radius: var(--r-sm);
  }
  .stat-card:hover {
    transform: none;
    box-shadow: var(--shadow-md);
  }
  .stat-card__icon {
    width: 40px;
    height: 40px;
    border-radius: 11px;
  }
  .stat-card__icon :deep(.q-icon) {
    font-size: 20px !important;
  }
  .stat-card__label {
    font-size: 10px;
    white-space: normal;
  }
  .stat-card__value {
    font-size: 22px;
  }
  .stat-card__unit {
    font-size: 11px;
  }
  .content-area {
    padding: 0 12px;
  }
  .filter-bar {
    padding: 12px;
    margin: 16px 0;
    border-radius: var(--r-sm);
  }
  .filter-bar__fields {
    flex-direction: column;
    align-items: stretch;
    gap: 8px;
  }
  .fiscal-field,
  .month-field {
    width: 100% !important;
  }
  .panel {
    padding: 14px;
    margin-bottom: 14px;
    border-radius: var(--r-sm);
  }
  .panel__head {
    margin-bottom: 12px;
  }
  .panel__title {
    font-size: 14px;
  }
  .panel__sub {
    font-size: 12px;
  }
  .panel__canvas--monthly {
    height: 260px;
  }
  .panel__canvas--doughnut {
    height: 220px;
  }
  .twin-grid {
    gap: 14px;
  }
  .tag {
    font-size: 10px;
    padding: 3px 10px;
  }
  .pie-heading {
    font-size: 12px;
    margin-bottom: 8px;
  }
  .html-legend {
    grid-template-columns: 1fr 1fr;
    gap: 2px 10px;
    margin-top: 12px;
  }
  .html-legend__name {
    font-size: 12px;
  }
  .html-legend__pct {
    font-size: 11px;
  }
  .hbar {
    gap: 10px;
  }
  .hbar__label {
    font-size: 12px;
  }
  .hbar__track {
    height: 24px;
    border-radius: 6px;
  }
  .hbar__fill {
    border-radius: 6px;
    padding: 0 6px;
  }
  .hbar__val-inside,
  .hbar__val-outside {
    font-size: 10px;
  }
  .hbar__rank {
    font-size: 10px;
    min-width: 22px;
  }
  .table-wrap {
    margin: 0 -14px -14px;
  }
  .data-table__sticky {
    min-width: 170px;
    max-width: 200px;
    font-size: 12px;
    padding-left: 14px !important;
  }
}
@media (max-width: 599px) {
  /* หัว panel: ปุ่มสลับมุมมองเต็มความกว้าง กดง่าย */
  .panel__head {
    flex-direction: column;
    align-items: stretch;
  }
  .legend-inline {
    align-self: flex-start;
  }
  .seg-group {
    width: 100%;
  }
  .seg-group .seg {
    flex: 1;
  }
  .seg__btn {
    flex: 1;
    justify-content: center;
    padding: 8px 10px;
  }
  .tag {
    align-self: flex-start;
  }
  .chart-combo {
    gap: 20px;
  }
  .ind-sum {
    margin-top: 14px;
    padding-top: 14px;
  }
  .ind-sum__insight {
    font-size: 12px;
    padding: 10px 12px;
  }
  .info-grid {
    gap: 12px;
  }
  .info-card {
    padding: 16px 14px 12px;
    gap: 12px;
  }
  .info-card__big {
    font-size: 30px;
  }
  .info-ring {
    width: 84px;
    height: 84px;
  }
  .info-ring__inner {
    width: 64px;
    height: 64px;
  }
  .info-ring__val {
    font-size: 17px;
  }
  .mini-bars__labels span {
    font-size: 8px;
  }
  .dash-footer {
    font-size: 11px;
    padding: 16px 12px 4px;
  }
}
@media (max-width: 380px) {
  .hero-header {
    padding: 20px 12px 60px;
    margin-bottom: -36px;
  }
  .hero-title {
    font-size: 22px;
  }
  .content-area {
    padding: 0 10px;
  }
  .card-row {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  .stat-card {
    flex-direction: row;
    align-items: center;
    gap: 12px;
    padding: 14px;
  }
  .panel__canvas--monthly {
    height: 220px;
  }
  .panel {
    padding: 12px;
  }
}
@media (hover: none) and (pointer: coarse) {
  /* จอสัมผัส: ปิด hover ที่ทำให้การ์ดค้างลอย และขยายพื้นที่กด */
  .info-card:hover,
  .panel:hover {
    transform: none;
    box-shadow: var(--shadow-sm);
  }
  .hbar__row:hover {
    background: transparent;
  }
  .tab-chip {
    min-height: 36px;
  }
  .seg__btn {
    min-height: 36px;
  }
  .html-legend__row {
    min-height: 32px;
  }
  .stat-card:hover {
    transform: none;
    box-shadow: var(--shadow-md);
  }
  .stat-card__shine {
    display: none;
  }
  .filter-field :deep(.q-field__control) {
    min-height: 44px;
  }
}

/* ════════ EMS: ส่วนเพิ่มเติม ════════ */
.legend-inline__dot--band {
  background: rgba(67, 97, 238, 0.25);
  border-radius: 3px;
}
.panel__canvas--daily {
  height: 300px;
}
.hbar__fill--teal {
  background: linear-gradient(90deg, rgba(13, 148, 136, 0.5), rgba(13, 148, 136, 0.95));
}
.hbar__fill--purple {
  background: linear-gradient(90deg, rgba(123, 47, 247, 0.45), rgba(123, 47, 247, 0.9));
}
.hbar__fill--rose {
  background: linear-gradient(90deg, rgba(225, 29, 72, 0.45), rgba(225, 29, 72, 0.9));
}
.filter-refresh {
  margin-left: auto;
  border-radius: 12px;
  min-height: 40px;
  font-weight: 600;
}
.data-table__unit {
  display: inline-block;
  min-width: 38px;
  margin-right: 6px;
  font-size: 11px;
  font-weight: 700;
  color: var(--text-3);
}
.data-table__left {
  text-align: left !important;
}
.table-wrap--flat {
  margin: 0 0 12px !important;
}
.data-table--records th:first-child,
.data-table--records td:first-child {
  padding-left: 20px;
}
.time-chip {
  display: inline-block;
  min-width: 22px;
  padding: 1px 6px;
  margin-right: 4px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 700;
  text-align: center;
}
.time-chip--pass {
  background: rgba(16, 185, 129, 0.12);
  color: var(--pass-text);
}
.time-chip--fail {
  background: rgba(239, 68, 68, 0.1);
  color: var(--fail-text);
}
@media (max-width: 599px) {
  .filter-refresh {
    margin-left: 0;
    width: 100%;
  }
  .panel__canvas--daily {
    height: 240px;
  }
}

/* ════════ Responsive: แท็บเล็ต + มือถือ ════════ */

/* กราฟรายวัน: บนจอแคบให้เลื่อนแนวนอนแทนการบีบแท่ง */
.daily-scroll {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

/* ปุ่มแสดงเพิ่มในตารางรายการ */
.rec-more {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 4px 12px;
  padding: 10px 12px 4px;
  border-top: 1px solid var(--border);
}
.rec-more__info {
  font-size: 12px;
  color: var(--text-3);
}

/* แท็บเล็ตแนวนอน / โน้ตบุ๊กเล็ก: การ์ด 4 ใบเรียงแถวเดียว */
@media (min-width: 900px) and (max-width: 1024px) {
  .card-row {
    grid-template-columns: repeat(4, 1fr);
    gap: 12px;
  }
  .stat-card {
    padding: 18px 14px;
    gap: 12px;
  }
  .stat-card__icon {
    width: 44px;
    height: 44px;
  }
  .stat-card__value {
    font-size: 26px;
  }
}

/* แท็บเล็ต: ตัวกรองยืดเต็มแถว ปุ่มอยู่บรรทัดเดียวกัน */
@media (min-width: 600px) and (max-width: 1024px) {
  .fiscal-field,
  .month-field {
    flex: 1 1 220px;
    width: auto;
  }
  .filter-refresh {
    flex: 0 0 auto;
  }
  /* legend ของโดนัท: เรียงคอลัมน์เดียว ไม่ห่างกันเกินไป */
  .pie-body .html-legend {
    grid-template-columns: 1fr;
    max-width: 360px;
  }
  .panel__canvas--doughnut {
    height: 240px;
  }
}

@media (max-width: 599px) {
  /* แท็บตัวชี้วัด: 3 คอลัมน์ เห็นครบทุกปุ่ม ไม่ต้องเลื่อน */
  .tab-row {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    overflow: visible;
  }
  .tab-chip {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 7px 6px;
    font-size: 11px;
    white-space: nowrap;
    min-width: 0;
  }

  /* สรุปตัวชี้วัด: ช่องสุดท้ายไม่ลอยครึ่งแถว */
  .ind-sum__tile:last-child {
    grid-column: span 2;
  }

  /* กราฟรายวัน: กว้างขั้นต่ำ 560px แล้วเลื่อนดู */
  .daily-scroll .panel__canvas--daily {
    min-width: 560px;
  }

  /* legend โดนัท: คอลัมน์เดียว อ่านง่าย */
  .html-legend {
    grid-template-columns: 1fr;
  }

  /* ตารางรายการตามวัน/เวร → การ์ด */
  .table-wrap--flat {
    overflow: visible;
    margin: 0 0 8px !important;
  }
  .data-table--records thead {
    display: none;
  }
  .data-table--records,
  .data-table--records tbody {
    display: block;
  }
  .data-table--records tr {
    display: grid;
    grid-template-columns: auto auto 1fr auto auto;
    align-items: center;
    column-gap: 10px;
    row-gap: 6px;
    padding: 10px 12px;
    border-top: 1px solid var(--border);
  }
  .data-table--records td {
    border: 0;
    padding: 0 !important;
    white-space: nowrap;
  }
  .data-table--records .rec-date {
    grid-column: 1;
    grid-row: 1;
    font-weight: 700;
  }
  .data-table--records .rec-shift {
    grid-column: 2;
    grid-row: 1;
    color: var(--text-2);
    font-size: 12px;
  }
  .data-table--records .rec-als {
    grid-column: 4;
    grid-row: 1;
  }
  .data-table--records .rec-bls {
    grid-column: 5;
    grid-row: 1;
  }
  .data-table--records .rec-als::before,
  .data-table--records .rec-bls::before {
    content: attr(data-label) " ";
    font-size: 10px;
    font-weight: 700;
    color: var(--text-3);
  }
  .data-table--records .rec-times {
    grid-column: 1 / 4;
    grid-row: 2;
    white-space: normal;
  }
  .data-table--records .rec-result {
    grid-column: 4 / 6;
    grid-row: 2;
    justify-self: end;
  }
  .data-table--records .rec-times:empty,
  .data-table--records .rec-result:empty {
    display: none;
  }
}

/* จอเล็กมาก (≤380px): การ์ดด้านบนยังคง 2 คอลัมน์ ไม่ยาวเกินไป */
@media (max-width: 380px) {
  .card-row {
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }
  .stat-card {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
    padding: 12px;
  }
  .stat-card__value {
    font-size: 20px;
  }
  .stat-card__hint {
    font-size: 10px;
  }
  .tab-chip {
    font-size: 10px;
    padding: 7px 4px;
  }
  .tab-chip .q-icon {
    display: none;
  }
}
</style>

<!-- Global tooltip style (unscoped) -->
<style>
.hbar-tooltip {
  background: rgba(27, 37, 89, 0.95) !important;
  border-radius: 14px !important;
  padding: 12px 16px !important;
  font-family: "Sarabun", "Inter", sans-serif;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.2);
  max-width: 320px;
}
.hbar-tooltip__name {
  font-size: 13px;
  font-weight: 700;
  color: #fff;
  margin-bottom: 6px;
  line-height: 1.35;
}
.hbar-tooltip__val {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 2px;
}
.hbar-tooltip__pct {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
}
</style>