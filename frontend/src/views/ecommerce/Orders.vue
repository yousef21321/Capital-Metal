<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import api from '@/api'
import { useAuthStore } from '@/stores/auth'
import { useToastStore } from '@/stores/toast'
import { thumbImageUrl } from '@/utils/image'
import OrderInvoice from '@/components/OrderInvoice.vue'

const router = useRouter()
const auth = useAuthStore()
const toast = useToastStore()
const orders = ref([])
const loading = ref(true)
const paying = ref(null)
const downloading = ref(null)
const invoiceOrder = ref(null)
const invoiceVisible = ref(false)
const invoiceLoading = ref(null)
const invoiceRef = ref(null)

async function openInvoice(order) {
  invoiceLoading.value = order.id
  try {
    const { data } = await api.get(`/api/orders/${order.id}`)
    invoiceOrder.value = data
    invoiceVisible.value = true
  } catch (e) {
    toast.error(e.response?.data?.message || 'تعذر تحميل الفاتورة.')
  } finally {
    invoiceLoading.value = null
  }
}

async function exportInvoice(type) {
  if (!invoiceRef.value) return
  if (type === 'print') invoiceRef.value.printInvoice()
  if (type === 'pdf') await invoiceRef.value.downloadPdf()
  if (type === 'png') await invoiceRef.value.downloadPng()
  if (type === 'whatsapp') {
    try {
      const shared = await invoiceRef.value.sharePdf()
      if (!shared) toast.info('تم تنزيل الفاتورة. شارك ملف PDF على واتساب وأضف العميل ورقمي فريق المتابعة إلى المجموعة.')
    } catch (e) {
      if (e.name !== 'AbortError') toast.error('تعذرت مشاركة الفاتورة. يمكنك تنزيل PDF ومشاركته يدويًا.')
    }
  }
}

async function downloadFile(order, item) {
  downloading.value = item.id
  try {
    const res = await api.get(`/api/orders/${order.id}/items/${item.id}/download`, {
      responseType: 'blob',
    })
    const contentType = res.headers['content-type']
    const isZip = contentType?.includes('zip')
    const ext = isZip ? '.zip' : ''
    const url = window.URL.createObjectURL(res.data)
    const a = document.createElement('a')
    a.href = url
    a.download = (item.product?.name || 'design-file') + ext
    document.body.appendChild(a)
    a.click()
    a.remove()
    window.URL.revokeObjectURL(url)
  } catch (e) {
    toast.error(e.response?.data?.message || 'Download failed')
  } finally {
    downloading.value = null
  }
}

async function fetchOrders() {
  loading.value = true
  try {
    const { data } = await api.get('/api/orders/my')
    orders.value = data.data || []
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
}

async function payNow(order) {
  paying.value = order.id
  try {
    const { data } = await api.post('/api/paymob/intent', { order_id: order.id })
    if (data?.payment_url) {
      window.location.href = data.payment_url
    } else {
      toast.error('Payment could not be started. Please try again.')
    }
  } catch (e) {
    toast.error(e.response?.data?.message || 'Payment could not be started.')
  } finally {
    paying.value = null
  }
}

const paymentColor = (status) => {
  const colors = { paid: 'success', pending: 'warning', failed: 'danger', refunded: 'info' }
  return colors[status] || 'secondary'
}

const statusColor = (status) => {
  const colors = {
    pending: 'warning',
    under_review: 'info',
    confirmed: 'primary',
    processing: 'info',
    shipped: 'secondary',
    delivered: 'success',
    cancelled: 'danger',
  }
  return colors[status] || 'light'
}

onMounted(fetchOrders)
</script>

<template>
  <div>
    <h3 class="mb-4">{{ $t('orders.title') }}</h3>

    <div v-if="loading" class="text-center py-5">
      <CSpinner />
    </div>

    <div v-else-if="!orders.length" class="text-center py-5 text-body-secondary">
      <h4 v-if="auth.isAuthenticated">{{ $t('orders.empty') }}</h4>
      <h4 v-else>{{ $t('orders.login_title') }}</h4>
      <p v-if="auth.isAuthenticated">{{ $t('orders.empty_desc') }}</p>
      <p v-else>{{ $t('orders.login_desc') }}</p>
      <CButton v-if="!auth.isAuthenticated" color="primary" class="me-2" @click="router.push('/pages/login')">
        <CIcon icon="cil-account-login" class="me-1" /> {{ $t('orders.login_btn') }}
      </CButton>
      <RouterLink to="/products" class="btn btn-primary">
        <CIcon icon="cil-grid" class="me-1" /> {{ $t('orders.browse') }}
      </RouterLink>
    </div>

    <div v-else>
      <div class="d-flex justify-content-end mb-3">
        <RouterLink to="/products" class="btn btn-outline-primary btn-sm">
          <CIcon icon="cil-grid" class="me-1" />{{ $t('orders.browse') }}
        </RouterLink>
      </div>
      <CCard v-for="order in orders" :key="order.id" class="mb-3">
        <CCardBody>
          <div class="d-flex justify-content-between align-items-start">
            <div>
              <h4 class="mb-1 fs-5">Order #{{ order.order_number }}</h4>
              <small class="text-body-secondary">{{ new Date(order.created_at).toLocaleDateString() }}</small>
            </div>
            <div class="text-end">
              <CBadge :color="statusColor(order.order_status)" class="text-uppercase">
                {{ order.order_status }}
              </CBadge>
              <div class="mt-1">
                <CBadge :color="paymentColor(order.payment_status)" class="text-uppercase">
                  {{ order.payment_status }}
                </CBadge>
              </div>
              <div class="mt-1">{{ order.total_amount }} {{ order.currency }}</div>
              <CButton
                color="secondary"
                size="sm"
                class="mt-2 me-1"
                :disabled="invoiceLoading === order.id"
                @click="openInvoice(order)"
              >
                <CSpinner v-if="invoiceLoading === order.id" size="sm" class="me-1" />
                <CIcon v-else icon="cil-description" class="me-1" />
                الفاتورة
              </CButton>
              <CButton
                v-if="order.payment_status !== 'paid'"
                color="primary"
                size="sm"
                class="mt-2"
                :disabled="paying === order.id"
                @click="payNow(order)"
              >
                <CSpinner v-if="paying === order.id" size="sm" class="me-1" />
                {{ $t('orders.pay') }}
              </CButton>
            </div>
          </div>
          <hr />
          <h5 class="fw-semibold mb-3 fs-6">Products</h5>
          <div v-if="order.items?.length">
            <div v-for="item in order.items" :key="item.id" class="d-flex align-items-center gap-3 mb-3">
              <div v-if="item.variant?.images?.length || item.product?.images?.length" style="width: 60px; height: 60px; flex-shrink: 0;">
                <img :src="thumbImageUrl(item.variant?.images?.[0] || item.product?.images?.[0])" class="rounded w-100 h-100" style="object-fit: cover;" loading="lazy" width="60" height="60" />
              </div>
              <div class="flex-grow-1 min-w-0">
                <RouterLink :to="`/products/${item.product?.slug}`" class="fw-semibold text-decoration-none">
                  {{ item.product?.name || 'Product #' + item.product_id }}
                </RouterLink>
                <CBadge v-if="item.variant" color="warning" size="sm" class="ms-1">{{ item.variant.name }}</CBadge>
                <div class="text-body-secondary small">Qty: {{ item.quantity }}</div>
              </div>
              <div class="text-end flex-shrink-0">
                <div class="fw-semibold">{{ item.price }} {{ order.currency }}</div>
                <div v-if="item.quantity > 1" class="text-body-secondary small">{{ item.price }} each</div>
                  <CButton
                    v-if="order.payment_status === 'paid' && (item.product?.design_file_path || item.product?.digital_files?.length)"
                    color="success"
                    size="sm"
                    class="mt-1"
                    :disabled="downloading === item.id"
                    @click="downloadFile(order, item)"
                  >
                    <CSpinner v-if="downloading === item.id" size="sm" class="me-1" />
                    <CIcon icon="cil-cloud-download" class="me-1" />
                    Download {{ item.product?.digital_files?.length > 1 ? '(' + item.product.digital_files.length + ' files)' : '' }}
                  </CButton>
              </div>
            </div>
          </div>
          <div v-else class="text-body-secondary small">No products found in this order.</div>
        </CCardBody>
      </CCard>
    </div>

    <CModal :visible="invoiceVisible" size="xl" scrollable @close="invoiceVisible = false">
      <CModalHeader><CModalTitle>فاتورة الطلب #{{ invoiceOrder?.order_number }}</CModalTitle></CModalHeader>
      <CModalBody>
        <div class="d-flex flex-wrap justify-content-end gap-2 mb-3">
          <CButton color="success" size="sm" :disabled="invoiceRef?.busy" @click="exportInvoice('whatsapp')"><CIcon icon="cil-chat-bubble" class="me-1" />متابعة في جروب الواتساب</CButton>
          <CButton color="secondary" size="sm" @click="exportInvoice('print')"><CIcon icon="cil-print" class="me-1" />طباعة</CButton>
          <CButton color="danger" size="sm" :disabled="invoiceRef?.busy" @click="exportInvoice('pdf')"><CIcon icon="cil-cloud-download" class="me-1" />تحميل PDF</CButton>
          <CButton color="success" size="sm" :disabled="invoiceRef?.busy" @click="exportInvoice('png')"><CIcon icon="cil-image" class="me-1" />تحميل PNG</CButton>
        </div>
        <p class="small text-body-secondary text-end">أنشئ المجموعة في واتساب وأضف العميل والرقمين 01018025973 و01131109666، ثم اختر المجموعة عند مشاركة ملف الفاتورة.</p>
        <OrderInvoice v-if="invoiceOrder" ref="invoiceRef" :order="invoiceOrder" />
      </CModalBody>
    </CModal>
  </div>
</template>
