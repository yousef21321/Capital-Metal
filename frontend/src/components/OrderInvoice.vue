<script setup>
import { computed, ref } from 'vue'
import html2canvas from 'html2canvas'
import { jsPDF } from 'jspdf'
import { imageUrl } from '@/utils/image'
import logo from '@/assets/images/cairo-metal-logo-light.svg'

const props = defineProps({ order: { type: Object, required: true } })
const paper = ref(null)
const busy = ref(false)

const customer = computed(() => props.order.user?.name || props.order.address?.full_name || props.order.guest_name || '—')
const address = computed(() => {
  const a = props.order.address || {}
  return [a.address_line || props.order.guest_address_line, a.city || props.order.guest_city, a.governorate || props.order.guest_governorate].filter(Boolean).join('، ') || '—'
})
const totalQuantity = computed(() => (props.order.items || []).reduce((sum, item) => sum + (Number(item.quantity) || 0), 0))
const formattedDate = computed(() => props.order.created_at ? new Date(props.order.created_at).toLocaleDateString('ar-EG') : '—')
const amount = (value) => Number(value || 0).toLocaleString('ar-EG', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
const itemImage = (item) => {
  const image = item.variant?.images?.[0] || item.product?.images?.[0]
  return image?.image_url ? imageUrl(image.image_url) : ''
}
const filename = computed(() => `invoice-${props.order.order_number || props.order.id}`)

async function renderCanvas() {
  if (!paper.value) return null
  await Promise.all([...paper.value.querySelectorAll('img')].map((img) => img.decode?.().catch(() => {}) || Promise.resolve()))
  return html2canvas(paper.value, { scale: 2, useCORS: true, backgroundColor: '#ffffff', logging: false })
}

async function downloadPng() {
  busy.value = true
  try {
    const canvas = await renderCanvas()
    if (!canvas) return
    const link = document.createElement('a')
    link.download = `${filename.value}.png`
    link.href = canvas.toDataURL('image/png')
    link.click()
  } finally { busy.value = false }
}

async function downloadPdf() {
  busy.value = true
  try {
    const canvas = await renderCanvas()
    if (!canvas) return
    const pdf = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4', compress: true })
    const pageW = 210
    const pageH = 297
    const margin = 8
    const contentW = pageW - margin * 2
    const contentH = pageH - margin * 2
    const pagePixelHeight = Math.floor(canvas.width * contentH / contentW)
    let y = 0
    let page = 0
    while (y < canvas.height) {
      if (page) pdf.addPage()
      const height = Math.min(pagePixelHeight, canvas.height - y)
      const slice = document.createElement('canvas')
      slice.width = canvas.width
      slice.height = height
      slice.getContext('2d').drawImage(canvas, 0, y, canvas.width, height, 0, 0, canvas.width, height)
      const image = slice.toDataURL('image/png')
      pdf.addImage(image, 'PNG', margin, margin, contentW, height * contentW / canvas.width)
      y += height
      page += 1
    }
    pdf.save(`${filename.value}.pdf`)
  } finally { busy.value = false }
}

async function sharePdf() {
  busy.value = true
  try {
    const canvas = await renderCanvas()
    if (!canvas) return false
    const pdf = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4', compress: true })
    const pageW = 210
    const pageH = 297
    const margin = 8
    const contentW = pageW - margin * 2
    const contentH = pageH - margin * 2
    const pagePixelHeight = Math.floor(canvas.width * contentH / contentW)
    let y = 0
    let page = 0
    while (y < canvas.height) {
      if (page) pdf.addPage()
      const height = Math.min(pagePixelHeight, canvas.height - y)
      const slice = document.createElement('canvas')
      slice.width = canvas.width
      slice.height = height
      slice.getContext('2d').drawImage(canvas, 0, y, canvas.width, height, 0, 0, canvas.width, height)
      pdf.addImage(slice.toDataURL('image/png'), 'PNG', margin, margin, contentW, height * contentW / canvas.width)
      y += height
      page += 1
    }

    const file = new File([pdf.output('blob')], `${filename.value}.pdf`, { type: 'application/pdf' })
    const text = `فاتورة الطلب رقم ${props.order.order_number || props.order.id}\nأرقام فريق المتابعة لإضافتهم للمجموعة: 01018025973 و 01131109666`
    if (!navigator.share || !navigator.canShare?.({ files: [file] })) {
      pdf.save(`${filename.value}.pdf`)
      return false
    }

    await navigator.share({ files: [file], title: `فاتورة ${props.order.order_number || props.order.id}`, text })
    return true
  } finally { busy.value = false }
}

function printInvoice() { window.print() }

defineExpose({ downloadPdf, downloadPng, sharePdf, printInvoice, busy })
</script>

<template>
  <div ref="paper" class="invoice-paper" dir="rtl" lang="ar">
    <header class="invoice-header">
      <div class="company">
        <img :src="logo" alt="Cairo Metal Trade" class="company-logo" />
        <div><h1>Cairo Metal Trade</h1><p>تجارة المعادن</p></div>
      </div>
      <div class="title-block">
        <h2>أمر بيع</h2>
        <div>رقم الفاتورة: <bdi>{{ order.order_number || order.id }}</bdi></div>
        <div>التاريخ: {{ formattedDate }}</div>
      </div>
    </header>

    <section class="customer-info">
      <div><span>اسم العميل</span><strong>{{ customer }}</strong></div>
      <div><span>العنوان</span><strong>{{ address }}</strong></div>
      <div><span>مندوب المبيعات</span><strong>{{ order.affiliate?.name || '—' }}</strong></div>
    </section>

    <table class="items-table">
      <colgroup><col class="col-image" /><col class="col-name" /><col class="col-color" /><col class="col-qty" /><col class="col-price" /><col class="col-total" /></colgroup>
      <thead><tr><th>صورة المنتج</th><th>اسم الصنف</th><th>اللون</th><th>العدد المطلوب</th><th>السعر</th><th>السعر إجمالي</th></tr></thead>
      <tbody>
        <tr v-for="item in order.items || []" :key="item.id">
          <td class="product-image"><img v-if="itemImage(item)" :src="itemImage(item)" alt="" crossorigin="anonymous" /><span v-else>—</span></td>
          <td class="product-name"><strong>{{ item.product?.name || item.variant?.name || 'صنف' }}</strong><small v-if="item.product?.material || item.variant?.material">{{ item.variant?.material || item.product?.material }}</small></td>
          <td>{{ item.variant?.name || '—' }}</td>
          <td>{{ amount(item.quantity) }}</td>
          <td>{{ amount(item.price) }} <small>{{ order.currency }}</small></td>
          <td>{{ amount(Number(item.price || 0) * Number(item.quantity || 0)) }} <small>{{ order.currency }}</small></td>
        </tr>
        <tr v-if="!order.items?.length"><td colspan="6" class="empty">لا توجد أصناف</td></tr>
      </tbody>
    </table>

    <footer class="invoice-footer">
      <div class="footer-notes"><div><span>إجمالي الكمية</span><b>{{ amount(totalQuantity) }}</b></div><div><span>التسليم</span><b>{{ order.delivery_date || order.delivery_note || '—' }}</b></div><div v-if="order.notes"><span>ملاحظات</span><b>{{ order.notes }}</b></div></div>
      <div class="grand-total"><span>الإجمالي الكلي</span><strong>{{ amount(order.total_amount) }} {{ order.currency }}</strong></div>
    </footer>
    <div class="invoice-signature">Cairo Metal Trade</div>
  </div>
</template>

<style>
.invoice-paper{box-sizing:border-box;width:100%;max-width:794px;min-height:1123px;margin:auto;padding:42px 40px;background:#fff;color:#171717;font-family:Tahoma,Arial,sans-serif;font-size:13px;line-height:1.55;direction:rtl}
.invoice-header{display:flex;justify-content:space-between;align-items:center;border-bottom:2px solid #333;padding-bottom:18px;margin-bottom:20px}
.company{display:flex;align-items:center;gap:14px}.company-logo{width:126px;height:auto;object-fit:contain}.company h1{font-size:20px;margin:0;font-weight:800;direction:ltr}.company p{margin:2px 0 0;color:#666;font-size:14px}
.title-block{text-align:left;line-height:1.8}.title-block h2{font-size:25px;margin:0 0 3px;font-weight:800}.title-block div{font-size:12px}
.customer-info{display:grid;grid-template-columns:1fr 1.7fr 1fr;gap:12px;border:1px solid #555;padding:12px;margin-bottom:18px}.customer-info div{display:flex;flex-direction:column;gap:3px}.customer-info span,.footer-notes span{color:#555;font-size:11px}.customer-info strong{font-size:12px;overflow-wrap:anywhere}
.items-table{width:100%;border-collapse:collapse;table-layout:fixed}.items-table th,.items-table td{border:1px solid #4b4b4b;text-align:center;padding:8px 5px;vertical-align:middle}.items-table thead{display:table-header-group}.items-table th{height:43px;background:#d9d9d9;font-size:12px;font-weight:700}.items-table tbody tr{break-inside:avoid;page-break-inside:avoid;height:82px}.col-image{width:17%}.col-name{width:27%}.col-color{width:14%}.col-qty{width:14%}.col-price{width:14%}.col-total{width:14%}.product-image img{width:64px;height:60px;object-fit:contain;margin:auto}.product-name strong,.product-name small{display:block}.product-name small{font-size:10px;color:#555;margin-top:3px}.items-table td small{font-size:9px}.empty{height:70px}
.invoice-footer{display:flex;justify-content:space-between;align-items:stretch;margin-top:18px;gap:20px}.footer-notes{flex:1;border:1px solid #555;padding:10px 12px;display:flex;flex-direction:column;gap:7px}.footer-notes div{display:flex;gap:14px;align-items:baseline}.footer-notes b{font-size:12px;font-weight:600}.grand-total{min-width:210px;border:1px solid #444;background:#ffe96b;display:flex;flex-direction:column;justify-content:center;align-items:center;padding:10px}.grand-total span{font-size:12px}.grand-total strong{font-size:18px;margin-top:3px}.invoice-signature{text-align:center;color:#777;font-size:11px;margin-top:30px}
@page{size:A4 portrait;margin:8mm}@media print{body *{visibility:hidden!important}.invoice-paper,.invoice-paper *{visibility:visible!important}.invoice-paper{position:absolute!important;top:0;right:0;width:194mm;max-width:none;min-height:0;margin:0;padding:5mm;box-shadow:none}.invoice-paper .items-table thead{display:table-header-group}.invoice-paper tr{break-inside:avoid;page-break-inside:avoid}}
@media(max-width:700px){.invoice-paper{min-height:0;padding:20px 14px;font-size:11px}.invoice-header{gap:8px}.company-logo{width:82px}.company h1{font-size:15px}.title-block h2{font-size:20px}.customer-info{grid-template-columns:1fr 1fr}.items-table th,.items-table td{padding:5px 2px;font-size:10px}.col-image{width:15%}.col-name{width:24%}.col-color{width:13%}.col-qty{width:16%}.col-price,.col-total{width:16%}.product-image img{width:44px;height:44px}.invoice-footer{flex-direction:column}.grand-total{min-width:0}}
</style>
