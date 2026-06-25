<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
      <p>{{ t('restocking.subtitle') }}</p>
    </div>

    <!-- Budget Control Card -->
    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.budgetTitle') }}</h3>
        <span class="budget-pct-badge" :class="budgetPctClass">
          {{ t('restocking.budgetUsed', { pct: budgetUsedPct }) }}
        </span>
      </div>

      <div class="budget-slider-section">
        <!-- Value label floats above the thumb -->
        <div class="slider-value-track" aria-hidden="true">
          <span
            class="slider-thumb-label"
            :style="{ left: sliderLabelLeft }"
          >
            {{ currencySymbol }}{{ budget.toLocaleString() }}
          </span>
        </div>
        <input
          type="range"
          min="0"
          max="50000"
          step="500"
          v-model.number="budget"
          class="budget-slider"
          :aria-label="t('restocking.budgetLabel')"
        />
        <div class="slider-bounds">
          <span>{{ currencySymbol }}0</span>
          <span>{{ currencySymbol }}50,000</span>
        </div>
      </div>

      <div class="budget-stats-row">
        <div class="stat-card info">
          <div class="stat-label">{{ t('restocking.totalBudget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ budget.toLocaleString() }}</div>
        </div>
        <div class="stat-card success">
          <div class="stat-label">{{ t('restocking.selectedCost') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ totalBudgetUsed.toLocaleString() }}</div>
        </div>
        <div class="stat-card" :class="remainingBudget < 0 ? 'danger' : 'warning'">
          <div class="stat-label">{{ t('restocking.remainingBudget') }}</div>
          <div class="stat-value">{{ currencySymbol }}{{ remainingBudget.toLocaleString() }}</div>
        </div>
      </div>

      <div class="get-recommendations-row">
        <button
          class="btn-primary"
          @click="fetchRecommendations"
          :disabled="budget <= 0 || loadingRecs"
        >
          <svg v-if="!loadingRecs" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="btn-icon">
            <path fill-rule="evenodd" d="M3 4a1 1 0 000 2h.586l3.707 3.707a1 1 0 001.414 0L11.414 7H13a3 3 0 000-6h-2a1 1 0 00-.707.293L8 3.586 5.293.879A1 1 0 004.586.586H3a1 1 0 000 2h1.172l2 2-2 2H3zm9-2a1 1 0 100 2 1 1 0 000-2z" clip-rule="evenodd" />
            <path d="M3 14a1 1 0 000 2h.172l2-2-2-2H3a1 1 0 000 2zm4.293-4.293a1 1 0 011.414 0L11 11.086V10a1 1 0 112 0v3a1 1 0 01-1 1H9a1 1 0 110-2h.086l-1.793-1.793a1 1 0 010-1.414z" />
          </svg>
          <span v-if="loadingRecs" class="spinner" aria-hidden="true"></span>
          {{ loadingRecs ? t('restocking.loadingRecommendations') : t('restocking.getBudget') }}
        </button>
      </div>
    </div>

    <!-- Error state -->
    <div v-if="fetchError" class="error">{{ fetchError }}</div>

    <!-- Recommendations Table + Expandable Cards -->
    <div class="card" v-if="hasLoadedOnce">
      <div class="card-header">
        <h3 class="card-title">
          {{ t('restocking.recommendationsTitle') }}
          <span class="rec-count-badge">{{ recommendations.length }}</span>
        </h3>
        <span v-if="totalItems > 0" class="items-selected-label">
          {{ t('restocking.itemsSelected', { count: totalItems }) }}
        </span>
      </div>

      <!-- Loading overlay inside card -->
      <div v-if="loadingRecs" class="loading">{{ t('restocking.loadingRecommendations') }}</div>

      <!-- Empty state -->
      <div v-else-if="recommendations.length === 0" class="empty-state">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" class="empty-icon">
          <path stroke-linecap="round" stroke-linejoin="round" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0H4" />
        </svg>
        <p>{{ t('restocking.noRecommendations') }}</p>
      </div>

      <!-- Hybrid table / expandable layout -->
      <div v-else class="table-container rec-table-wrap">
        <table class="rec-table">
          <thead>
            <tr>
              <th class="col-check">{{ t('restocking.selectItems') }}</th>
              <th>SKU</th>
              <th>{{ t('inventory.table.itemName') }}</th>
              <th class="align-right">{{ t('demand.table.forecastedDemand') }}</th>
              <th class="align-right">{{ t('inventory.table.unitCost') }}</th>
              <th class="align-right">{{ t('inventory.table.totalValue') }}</th>
              <th class="col-expand"></th>
            </tr>
          </thead>
          <tbody>
            <template v-for="item in recommendations" :key="item.item_sku">
              <!-- Main row -->
              <tr
                class="rec-row"
                :class="{
                  'row-selected': selectedItems.has(item.item_sku),
                  'row-over-budget': item.skip_reason === 'over_budget',
                  'row-expanded': expandedRows.has(item.item_sku)
                }"
                @click="toggleExpand(item.item_sku)"
              >
                <td class="col-check" @click.stop>
                  <label class="checkbox-wrap" :title="item.skip_reason === 'over_budget' ? 'Over budget' : ''">
                    <input
                      type="checkbox"
                      :checked="selectedItems.has(item.item_sku)"
                      :disabled="item.skip_reason === 'over_budget' && !selectedItems.has(item.item_sku)"
                      @change="toggleItem(item)"
                      class="item-checkbox"
                    />
                    <span class="checkbox-custom"></span>
                  </label>
                </td>
                <td><strong class="sku-text">{{ item.item_sku }}</strong></td>
                <td class="name-cell">
                  {{ item.item_name }}
                  <span v-if="item.trend" :class="['badge', 'trend-badge', item.trend]">
                    {{ item.trend }}
                  </span>
                </td>
                <td class="align-right">{{ item.forecasted_demand }}</td>
                <td class="align-right">
                  {{ item.unit_cost !== null ? (currencySymbol + item.unit_cost.toFixed(2)) : '—' }}
                </td>
                <td class="align-right cost-cell">
                  {{ item.total_cost !== null ? (currencySymbol + item.total_cost.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 })) : '—' }}
                </td>
                <td class="col-expand">
                  <button class="expand-btn" :aria-label="expandedRows.has(item.item_sku) ? t('restocking.collapseRow') : t('restocking.expandRow')">
                    <svg
                      xmlns="http://www.w3.org/2000/svg"
                      viewBox="0 0 20 20"
                      fill="currentColor"
                      class="expand-icon"
                      :class="{ rotated: expandedRows.has(item.item_sku) }"
                    >
                      <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd" />
                    </svg>
                  </button>
                </td>
              </tr>

              <!-- Expandable detail row -->
              <tr
                v-if="expandedRows.has(item.item_sku)"
                :key="item.item_sku + '-detail'"
                class="detail-row"
              >
                <td colspan="7" class="detail-cell">
                  <div class="detail-card">
                    <div class="detail-grid">
                      <!-- Left: item info -->
                      <div class="detail-section">
                        <div class="detail-field">
                          <span class="detail-label">{{ t('restocking.category') }}</span>
                          <span class="detail-value">{{ item.category || '—' }}</span>
                        </div>
                        <div class="detail-field">
                          <span class="detail-label">{{ t('restocking.currentStock') }}</span>
                          <span class="detail-value">{{ item.current_stock !== undefined ? item.current_stock : '—' }}</span>
                        </div>
                        <div class="detail-field">
                          <span class="detail-label">{{ t('restocking.reorderPoint') }}</span>
                          <span class="detail-value">{{ item.reorder_point !== undefined ? item.reorder_point : '—' }}</span>
                        </div>
                        <div class="detail-field">
                          <span class="detail-label">{{ t('demand.table.forecastedDemand') }}</span>
                          <span class="detail-value"><strong>{{ item.forecasted_demand }}</strong> units</span>
                        </div>
                      </div>

                      <!-- Right: stock visualization -->
                      <div class="detail-section stock-viz-section">
                        <div class="detail-label">{{ t('restocking.stockLevel') }}</div>
                        <div class="stock-viz" v-if="item.current_stock !== undefined && item.reorder_point !== undefined">
                          <div class="stock-bar-wrap">
                            <div
                              class="stock-bar-fill"
                              :class="stockBarClass(item)"
                              :style="{ width: stockBarWidth(item) }"
                            ></div>
                            <!-- Reorder point marker -->
                            <div
                              class="reorder-marker"
                              :style="{ left: reorderMarkerLeft(item) }"
                              :title="'Reorder point: ' + item.reorder_point"
                            ></div>
                          </div>
                          <div class="stock-bar-labels">
                            <span>0</span>
                            <span class="reorder-label">ROP: {{ item.reorder_point }}</span>
                            <span>{{ stockBarMax(item) }}</span>
                          </div>
                        </div>
                        <div v-else class="no-stock-data">Stock data unavailable</div>
                      </div>

                      <!-- Toggle include/exclude -->
                      <div class="detail-section detail-action-section">
                        <button
                          class="toggle-order-btn"
                          :class="selectedItems.has(item.item_sku) ? 'btn-remove' : 'btn-add'"
                          :disabled="item.skip_reason === 'over_budget' && !selectedItems.has(item.item_sku)"
                          @click="toggleItem(item)"
                        >
                          <svg v-if="selectedItems.has(item.item_sku)" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="action-icon">
                            <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd" />
                          </svg>
                          <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20" fill="currentColor" class="action-icon">
                            <path fill-rule="evenodd" d="M10 5a1 1 0 011 1v3h3a1 1 0 110 2h-3v3a1 1 0 11-2 0v-3H6a1 1 0 110-2h3V6a1 1 0 011-1z" clip-rule="evenodd" />
                          </svg>
                          {{ selectedItems.has(item.item_sku) ? 'Remove from order' : t('restocking.addToOrder') }}
                        </button>
                        <div v-if="item.skip_reason === 'over_budget'" class="over-budget-note">
                          <span class="badge danger">Over Budget</span>
                        </div>
                      </div>
                    </div>
                  </div>
                </td>
              </tr>
            </template>
          </tbody>
        </table>
      </div>
    </div>

    <!-- Order Configuration + Summary -->
    <div class="order-config-grid" v-if="hasLoadedOnce && recommendations.length > 0">
      <!-- Lead Time Config -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.orderConfig') }}</h3>
        </div>
        <div class="config-body">
          <div class="lead-time-field">
            <label class="field-label" for="lead-time-select">{{ t('restocking.leadTimeLabel') }}</label>
            <select
              id="lead-time-select"
              v-model.number="leadTimeDays"
              class="filter-select lead-time-select"
            >
              <option :value="0">{{ t('restocking.leadTimeOption0') }}</option>
              <option :value="1">{{ t('restocking.leadTimeOption1') }}</option>
              <option :value="7">{{ t('restocking.leadTimeOption7') }}</option>
              <option :value="28">{{ t('restocking.leadTimeOption28') }}</option>
            </select>
          </div>

          <div class="delivery-date-row">
            <span class="field-label">{{ t('restocking.estimatedDelivery') }}</span>
            <span class="delivery-date-value">{{ deliveryDateDisplay }}</span>
          </div>
        </div>
      </div>

      <!-- Order Summary + Place Order -->
      <div class="card order-summary-card">
        <div class="card-header">
          <h3 class="card-title">{{ t('restocking.orderSummary') }}</h3>
        </div>
        <div class="config-body">
          <div class="summary-row">
            <span class="summary-label">{{ t('restocking.itemsSelected', { count: totalItems }) }}</span>
          </div>
          <div class="summary-row">
            <span class="summary-label">{{ t('restocking.totalCost') }}</span>
            <span class="summary-value">{{ currencySymbol }}{{ totalBudgetUsed.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 }) }}</span>
          </div>
          <div class="summary-row">
            <span class="summary-label">{{ t('restocking.deliveryDate') }}</span>
            <span class="summary-value">{{ deliveryDateDisplay }}</span>
          </div>

          <div v-if="orderSuccess" class="order-success-banner">
            {{ t('restocking.orderSuccess', { orderNumber: orderSuccess }) }}
          </div>
          <div v-if="placeOrderError" class="error place-order-error">{{ placeOrderError }}</div>

          <button
            class="btn-primary place-order-btn"
            @click="placeOrder"
            :disabled="placing || totalItems === 0"
          >
            <span v-if="placing" class="spinner" aria-hidden="true"></span>
            {{ placing ? t('restocking.placing') : t('restocking.placeOrder') }}
            <span v-if="!placing && totalItems > 0" class="order-count-badge">{{ totalItems }}</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'
import { useI18n } from '../composables/useI18n'
import { api } from '../api'

// Lead time day values to their week equivalents for the API
const LEAD_TIME_DAYS_TO_WEEKS = {
  0: 0,
  1: 0,
  7: 1,
  28: 4
}

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    // --- State ---
    const budget = ref(10000)
    const leadTimeDays = ref(7)
    const recommendations = ref([])
    const loadingRecs = ref(false)
    const fetchError = ref(null)
    const hasLoadedOnce = ref(false)

    // selectedItems: Set of SKUs the user has toggled into the order
    // We track manually so user changes survive recommendation refreshes
    const selectedItems = ref(new Set())

    // Expandable rows: Set of SKUs currently expanded
    const expandedRows = ref(new Set())

    // Order placement state
    const placing = ref(false)
    const placeOrderError = ref(null)
    const orderSuccess = ref(null)

    // --- Computed ---

    // Slider label position (0–100% mapped to thumb position accounting for thumb width)
    const sliderLabelLeft = computed(() => {
      const pct = budget.value / 50000
      // Compensate thumb offset so label tracks the thumb visually
      const offset = 16 - pct * 32
      return `calc(${pct * 100}% + ${offset}px)`
    })

    // Aggregate cost of currently selected items
    const totalBudgetUsed = computed(() => {
      return recommendations.value
        .filter(item => selectedItems.value.has(item.item_sku) && item.total_cost !== null)
        .reduce((sum, item) => sum + item.total_cost, 0)
    })

    const remainingBudget = computed(() => budget.value - totalBudgetUsed.value)

    const budgetUsedPct = computed(() => {
      if (budget.value <= 0) return 0
      return Math.min(100, Math.round((totalBudgetUsed.value / budget.value) * 100))
    })

    const budgetPctClass = computed(() => {
      if (budgetUsedPct.value >= 90) return 'pct-danger'
      if (budgetUsedPct.value >= 60) return 'pct-warning'
      return 'pct-ok'
    })

    const totalItems = computed(() => selectedItems.value.size)

    // Delivery date: today + leadTimeDays
    const deliveryDate = computed(() => {
      // Using a fixed reference date consistent with the app's mock data context
      const base = new Date()
      base.setDate(base.getDate() + leadTimeDays.value)
      return base
    })

    const deliveryDateDisplay = computed(() => {
      return deliveryDate.value.toLocaleDateString('en-US', {
        weekday: 'short',
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      })
    })

    // --- Methods ---

    const fetchRecommendations = async () => {
      if (budget.value <= 0) return
      loadingRecs.value = true
      fetchError.value = null
      orderSuccess.value = null
      hasLoadedOnce.value = true

      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data.recommendations || []

        // Auto-select items the API marked as selected, preserving existing user choices
        const newSkus = new Set(recommendations.value.map(r => r.item_sku))

        // Remove stale selections for items no longer in recommendations
        for (const sku of selectedItems.value) {
          if (!newSkus.has(sku)) {
            selectedItems.value.delete(sku)
          }
        }

        // Auto-select API-recommended selected items (greedy result) only on first load
        // or for items not yet in the selection set
        for (const item of recommendations.value) {
          if (item.selected === true && !selectedItems.value.has(item.item_sku)) {
            selectedItems.value.add(item.item_sku)
          }
        }

        // Trigger reactivity — Set mutations don't auto-trigger Vue reactivity
        selectedItems.value = new Set(selectedItems.value)
      } catch (err) {
        fetchError.value = t('restocking.errorFetching')
        console.error('Restocking fetch error:', err)
      } finally {
        loadingRecs.value = false
      }
    }

    const toggleItem = (item) => {
      const updated = new Set(selectedItems.value)
      if (updated.has(item.item_sku)) {
        updated.delete(item.item_sku)
      } else {
        updated.add(item.item_sku)
      }
      selectedItems.value = updated
    }

    const toggleExpand = (sku) => {
      const updated = new Set(expandedRows.value)
      if (updated.has(sku)) {
        updated.delete(sku)
      } else {
        updated.add(sku)
      }
      expandedRows.value = updated
    }

    // Stock bar helpers — cap visualization at 2× reorder point or current stock
    const stockBarMax = (item) => {
      return Math.max(item.current_stock, item.reorder_point * 2, 1)
    }

    const stockBarWidth = (item) => {
      const max = stockBarMax(item)
      const pct = Math.min(100, (item.current_stock / max) * 100)
      return pct + '%'
    }

    const reorderMarkerLeft = (item) => {
      const max = stockBarMax(item)
      const pct = Math.min(100, (item.reorder_point / max) * 100)
      return pct + '%'
    }

    const stockBarClass = (item) => {
      if (item.current_stock <= item.reorder_point) return 'bar-danger'
      if (item.current_stock <= item.reorder_point * 1.5) return 'bar-warning'
      return 'bar-ok'
    }

    const placeOrder = async () => {
      if (placing.value || totalItems.value === 0) return
      placing.value = true
      placeOrderError.value = null
      orderSuccess.value = null

      try {
        const itemsPayload = recommendations.value
          .filter(i => selectedItems.value.has(i.item_sku))
          .map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.forecasted_demand,
            unit_price: i.unit_cost
          }))

        const result = await api.createOrder({
          items: itemsPayload,
          lead_time_weeks: LEAD_TIME_DAYS_TO_WEEKS[leadTimeDays.value] ?? 1,
          total_value: totalBudgetUsed.value
        })

        orderSuccess.value = result.order_number || result.id || 'N/A'

        // Clear form after successful submission
        selectedItems.value = new Set()
        expandedRows.value = new Set()
        recommendations.value = []
        hasLoadedOnce.value = false
      } catch (err) {
        placeOrderError.value = 'Failed to place order. Please try again.'
        console.error('Place order error:', err)
      } finally {
        placing.value = false
      }
    }

    // Clear success message if user changes budget
    watch(budget, () => {
      orderSuccess.value = null
      placeOrderError.value = null
    })

    return {
      t,
      currencySymbol,
      budget,
      leadTimeDays,
      recommendations,
      loadingRecs,
      fetchError,
      hasLoadedOnce,
      selectedItems,
      expandedRows,
      placing,
      placeOrderError,
      orderSuccess,
      sliderLabelLeft,
      totalBudgetUsed,
      remainingBudget,
      budgetUsedPct,
      budgetPctClass,
      totalItems,
      deliveryDateDisplay,
      fetchRecommendations,
      toggleItem,
      toggleExpand,
      stockBarMax,
      stockBarWidth,
      reorderMarkerLeft,
      stockBarClass,
      placeOrder
    }
  }
}
</script>

<style scoped>
/* ------------------------------------------------------------------ */
/* Page header                                                          */
/* ------------------------------------------------------------------ */
.page-header {
  margin-bottom: 1.5rem;
}

.page-header h2 {
  margin-bottom: 0.25rem;
}

.page-header p {
  color: #64748b;
  font-size: 0.875rem;
}

/* ------------------------------------------------------------------ */
/* Budget card                                                          */
/* ------------------------------------------------------------------ */
.budget-card .card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.budget-pct-badge {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 0.25rem 0.625rem;
  border-radius: 999px;
}

.pct-ok    { background: #d1fae5; color: #065f46; }
.pct-warning { background: #fed7aa; color: #92400e; }
.pct-danger  { background: #fecaca; color: #991b1b; }

/* Slider section */
.budget-slider-section {
  padding: 2.25rem 1rem 0.5rem;
  position: relative;
}

.slider-value-track {
  position: relative;
  height: 1.75rem;
  margin-bottom: 0.25rem;
  pointer-events: none;
}

.slider-thumb-label {
  position: absolute;
  transform: translateX(-50%);
  background: var(--color-primary, #2563eb);
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  white-space: nowrap;
  transition: left 0.05s linear;
}

.slider-thumb-label::after {
  content: '';
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  border: 4px solid transparent;
  border-top-color: var(--color-primary, #2563eb);
}

/* Custom range slider */
.budget-slider {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 6px;
  border-radius: 3px;
  background: linear-gradient(
    to right,
    var(--color-primary, #2563eb) 0%,
    var(--color-primary, #2563eb) var(--fill-pct, 20%),
    #e2e8f0 var(--fill-pct, 20%),
    #e2e8f0 100%
  );
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--color-primary, #2563eb);
  border: 3px solid #fff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.35);
  cursor: pointer;
  transition: transform 0.15s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--color-primary, #2563eb);
  border: 3px solid #fff;
  box-shadow: 0 1px 4px rgba(37, 99, 235, 0.35);
  cursor: pointer;
}

.slider-bounds {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-top: 0.375rem;
}

/* Budget stats row */
.budget-stats-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 1.25rem;
}

/* Get recommendations button row */
.get-recommendations-row {
  margin-top: 1.25rem;
  display: flex;
  justify-content: flex-end;
}

/* ------------------------------------------------------------------ */
/* Buttons                                                              */
/* ------------------------------------------------------------------ */
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: var(--color-primary, #2563eb);
  color: #fff;
  padding: 0.625rem 1.25rem;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s ease, box-shadow 0.2s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
  box-shadow: 0 2px 8px rgba(37, 99, 235, 0.3);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-icon {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

/* Spinner */
.spinner {
  display: inline-block;
  width: 14px;
  height: 14px;
  border: 2px solid rgba(255, 255, 255, 0.4);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
  flex-shrink: 0;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* ------------------------------------------------------------------ */
/* Recommendations table                                               */
/* ------------------------------------------------------------------ */
.rec-count-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: #e0e7ff;
  color: #3730a3;
  font-size: 0.75rem;
  font-weight: 700;
  min-width: 22px;
  height: 22px;
  padding: 0 6px;
  border-radius: 999px;
  margin-left: 0.5rem;
  vertical-align: middle;
}

.items-selected-label {
  font-size: 0.813rem;
  font-weight: 600;
  color: #059669;
}

.rec-table-wrap {
  overflow-x: auto;
}

.rec-table {
  width: 100%;
  border-collapse: collapse;
}

.col-check {
  width: 56px;
  text-align: center;
}

.col-expand {
  width: 44px;
  text-align: center;
}

.align-right {
  text-align: right;
}

/* Row states */
.rec-row {
  cursor: pointer;
  transition: background-color 0.15s ease;
}

.rec-row:hover {
  background: #f8fafc;
}

.rec-row.row-selected {
  background: #eff6ff;
}

.rec-row.row-selected:hover {
  background: #dbeafe;
}

.rec-row.row-over-budget:not(.row-selected) {
  opacity: 0.55;
}

.rec-row.row-expanded {
  background: #f8fafc;
}

/* SKU text */
.sku-text {
  font-family: 'Roboto Mono', monospace, monospace;
  font-size: 0.8125rem;
  color: #1e40af;
}

/* Name cell — trend badge sits inline */
.name-cell {
  max-width: 220px;
}

.trend-badge {
  font-size: 0.688rem;
  margin-left: 0.5rem;
  vertical-align: middle;
  text-transform: capitalize;
}

/* Cost cell highlights high-cost items */
.cost-cell {
  font-weight: 600;
  color: #0f172a;
}

/* Expand button */
.expand-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  cursor: pointer;
  color: #94a3b8;
  padding: 0.25rem;
  border-radius: 4px;
  transition: background 0.15s, color 0.15s;
}

.expand-btn:hover {
  background: #e2e8f0;
  color: #475569;
}

.expand-icon {
  width: 18px;
  height: 18px;
  transition: transform 0.2s ease;
}

.expand-icon.rotated {
  transform: rotate(180deg);
}

/* ------------------------------------------------------------------ */
/* Checkbox                                                             */
/* ------------------------------------------------------------------ */
.checkbox-wrap {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  position: relative;
}

.item-checkbox {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.checkbox-custom {
  width: 18px;
  height: 18px;
  border: 2px solid #cbd5e1;
  border-radius: 4px;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.15s, background 0.15s;
  flex-shrink: 0;
}

.item-checkbox:checked + .checkbox-custom {
  background: var(--color-primary, #2563eb);
  border-color: var(--color-primary, #2563eb);
}

.item-checkbox:checked + .checkbox-custom::after {
  content: '';
  display: block;
  width: 5px;
  height: 9px;
  border: 2px solid #fff;
  border-top: none;
  border-left: none;
  transform: rotate(45deg) translateY(-1px);
}

.item-checkbox:disabled + .checkbox-custom {
  opacity: 0.4;
  cursor: not-allowed;
}

/* ------------------------------------------------------------------ */
/* Expandable detail row                                               */
/* ------------------------------------------------------------------ */
.detail-row {
  /* No hover highlight on detail rows */
}

.detail-cell {
  padding: 0 !important;
  border-top: none !important;
}

.detail-card {
  background: #f8fafc;
  border-top: 1px dashed #e2e8f0;
  border-bottom: 1px solid #e2e8f0;
  padding: 1.25rem 1.5rem;
  animation: slideDown 0.18s ease;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-6px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1.5fr auto;
  gap: 1.5rem;
  align-items: start;
}

.detail-section {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
}

.detail-field {
  display: flex;
  gap: 0.625rem;
  align-items: baseline;
}

.detail-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.04em;
  white-space: nowrap;
  min-width: 100px;
}

.detail-value {
  font-size: 0.875rem;
  color: #0f172a;
}

/* Stock visualization */
.stock-viz-section .detail-label {
  min-width: unset;
  margin-bottom: 0.375rem;
}

.stock-bar-wrap {
  position: relative;
  height: 10px;
  background: #e2e8f0;
  border-radius: 5px;
  overflow: visible;
  margin-bottom: 0.375rem;
}

.stock-bar-fill {
  height: 100%;
  border-radius: 5px;
  transition: width 0.4s ease;
}

.bar-ok      { background: #10b981; }
.bar-warning { background: #f59e0b; }
.bar-danger  { background: #ef4444; }

/* Reorder point marker line */
.reorder-marker {
  position: absolute;
  top: -3px;
  width: 2px;
  height: 16px;
  background: #64748b;
  border-radius: 1px;
  transform: translateX(-50%);
}

.stock-bar-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.7rem;
  color: #94a3b8;
}

.reorder-label {
  font-weight: 600;
  color: #64748b;
}

.no-stock-data {
  font-size: 0.8rem;
  color: #94a3b8;
  font-style: italic;
}

/* Detail action */
.detail-action-section {
  align-items: flex-start;
  justify-content: flex-start;
}

.toggle-order-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.375rem;
  padding: 0.5rem 1rem;
  border-radius: 6px;
  font-weight: 600;
  font-size: 0.813rem;
  border: 1px solid transparent;
  cursor: pointer;
  transition: background 0.15s, color 0.15s;
  white-space: nowrap;
}

.toggle-order-btn.btn-add {
  background: #eff6ff;
  color: #1d4ed8;
  border-color: #bfdbfe;
}

.toggle-order-btn.btn-add:hover:not(:disabled) {
  background: #dbeafe;
}

.toggle-order-btn.btn-remove {
  background: #fef2f2;
  color: #dc2626;
  border-color: #fecaca;
}

.toggle-order-btn.btn-remove:hover {
  background: #fee2e2;
}

.toggle-order-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.action-icon {
  width: 14px;
  height: 14px;
  flex-shrink: 0;
}

.over-budget-note {
  margin-top: 0.5rem;
}

/* ------------------------------------------------------------------ */
/* Empty state                                                          */
/* ------------------------------------------------------------------ */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3rem 2rem;
  gap: 0.75rem;
  color: #94a3b8;
}

.empty-icon {
  width: 48px;
  height: 48px;
  stroke: #cbd5e1;
}

.empty-state p {
  font-size: 0.938rem;
  color: #64748b;
  text-align: center;
  max-width: 320px;
}

/* ------------------------------------------------------------------ */
/* Order configuration + summary (bottom grid)                         */
/* ------------------------------------------------------------------ */
.order-config-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.25rem;
}

.config-body {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 0.25rem 0;
}

.lead-time-field {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.field-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: #475569;
  white-space: nowrap;
}

.lead-time-select {
  padding: 0.4rem 0.75rem;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.813rem;
  color: #0f172a;
  background: white;
  cursor: pointer;
  transition: all 0.2s;
  font-weight: 500;
  min-width: 140px;
}

.lead-time-select:hover {
  border-color: #94a3b8;
}

.lead-time-select:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.delivery-date-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0.875rem;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
}

.delivery-date-value {
  font-size: 0.875rem;
  font-weight: 600;
  color: #0f172a;
}

/* Order summary card */
.order-summary-card .config-body {
  gap: 0.75rem;
}

.summary-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.5rem 0;
  border-bottom: 1px solid #f1f5f9;
}

.summary-row:last-of-type {
  border-bottom: none;
}

.summary-label {
  font-size: 0.875rem;
  color: #475569;
  font-weight: 500;
}

.summary-value {
  font-size: 0.875rem;
  font-weight: 700;
  color: #0f172a;
}

.place-order-btn {
  width: 100%;
  justify-content: center;
  padding: 0.75rem 1.25rem;
  font-size: 0.938rem;
  margin-top: 0.25rem;
}

.order-count-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.25);
  min-width: 20px;
  height: 20px;
  padding: 0 5px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 700;
}

/* Success banner */
.order-success-banner {
  background: #f0fdf4;
  border: 1px solid #bbf7d0;
  border-left: 4px solid #10b981;
  color: #065f46;
  padding: 0.75rem 1rem;
  border-radius: 6px;
  font-weight: 500;
  font-size: 0.875rem;
}

.place-order-error {
  margin: 0;
}

/* ------------------------------------------------------------------ */
/* Responsive: stack on smaller screens                                */
/* ------------------------------------------------------------------ */
@media (max-width: 900px) {
  .order-config-grid {
    grid-template-columns: 1fr;
  }

  .budget-stats-row {
    grid-template-columns: 1fr;
  }

  .detail-grid {
    grid-template-columns: 1fr;
  }

  /* On mobile, hide unit cost / total cost columns and rely on detail card */
  .rec-table th.align-right:nth-child(5),
  .rec-table td.align-right:nth-child(5) {
    display: none;
  }
}

@media (max-width: 640px) {
  /* Stack name + trend on mobile */
  .name-cell {
    max-width: unset;
  }

  /* Hide forecasted demand column on very small screens */
  .rec-table th.align-right:nth-child(4),
  .rec-table td.align-right:nth-child(4) {
    display: none;
  }
}
</style>
