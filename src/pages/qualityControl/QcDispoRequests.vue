<script setup>
import Loader from '@/components/Loader.vue'
import Toast from '@/components/Toast.vue'
import { useAuthorization } from '@/composables/useAuthorization'
import ApiService from '@/services/ApiService'
import JwtService from '@/services/JwtService'
import axios from 'axios'
import Moment from 'moment'
import { computed, onMounted, reactive, ref } from 'vue'

const { authUserCan } = useAuthorization()
const canCancelDisposition = computed(() => authUserCan('can.cancel.qc.dispo.requests'))
const canCancelReceiving = computed(() => authUserCan('can.cancel.qc.receive'))
const showReceiving = computed(() => canCancelReceiving.value || !canCancelDisposition.value)
const pageLoading = ref(false)
const searchValue = ref('')
const showCreateDialog = ref(false)
const toast = ref({ message: '', color: 'success', show: false })

const plantsOptions = ref([])
const storageLocations = ref([])
const todayStr = Moment().format('YYYY-MM-DD')
const filters = reactive({ 
  plant_id: null, 
  plant_code: null, 
  storage_locations: [], 
  storage_location_id: null, 
  dateFrom: todayStr, 
  dateTo: todayStr 
})


const selectedRequest = ref(null)
const isDispositionCancelled = request =>
  Boolean(request?.latest_goods_movement_log313?.cancel_material_document)
const selectedDispositionCancelled = computed(() => isDispositionCancelled(selectedRequest.value))
const hasActiveReceiptFor = request =>
  Boolean(request?.latest_goods_movement_log315?.material_document && !request?.latest_goods_movement_log315?.cancel_material_document)
const hasActiveReceipt = computed(() =>
  hasActiveReceiptFor(selectedRequest.value)
)
const serverItems = ref([])
const totalItems = ref(0)
const itemsPerPage = ref(50)
const page = ref(1)
const sortQuery = ref('-created_at')

const storageLocation = ref(null)

onMounted(() => loadPlants())

const loadPlants = async () => {
  try {
    pageLoading.value = true
    const token = JwtService.getToken()
    const response = await axios.get('/managed-plant-storage-locations', {
      headers: { Authorization: `Bearer ${token}` },
    })
    plantsOptions.value = (response.data.plants ?? [])
      .filter(item => item.name !== null)
      .map(item => ({ value: item.id, title: item.name, plant_code: item.plant_code, storage_locations: item.storage_locations }))
    if (plantsOptions.value.length > 0) {
      handlePlantChange(plantsOptions.value[0].value)
    }
    pageLoading.value = false
  } catch (error) {
    console.error(error)
    pageLoading.value = false
  }
}

const headers = [
  { title: '', key: 'action', align: 'center', sortable: false },
  { title: 'MATERIAL DOCUMENT', key: 'material_document', sortable: false },
  { title: 'MATDOC YEAR', key: 'material_document_year', sortable: false },
  { title: 'DOCUMENT DATE', key: 'document_date', sortable: false },
  { title: 'POSTING DATE', key: 'posting_date', sortable: false },
  { title: 'TR NO.', key: 'tr_no', sortable: false },
  { title: 'TO NO.', key: 'to_no', sortable: false },
  { title: 'NO. OF PALLETS', key: 'no_of_pallets', sortable: false },
  { title: 'REMARKS', key: 'remarks', sortable: false },
  { title: 'REQUESTED BY', key: 'requested_by', sortable: false },
  { title: 'CREATED AT', key: 'created_at', sortable: false },
  { title: 'STATUS', key: 'status', sortable: false },

]

const tableLoading = ref(false)
const tableError = ref('')
const cancelDispositionDialog = ref(false)
const cancelDispositionTarget = ref(null)
const cancelDispositionDate = ref(null)
const cancelDispositionSubmitting = ref(false)
const cancelDispositionErrors = ref([])
let inventoryRequest = 0
const loadItems = ({ page, itemsPerPage, sortBy }) => {
  const requestId = ++inventoryRequest
  tableError.value = ''
  if (!filters.plant_code || !filters.storage_location_id) {
    serverItems.value = []
    totalItems.value = 0
    tableLoading.value = false
    return
  }
  tableLoading.value = true

  if (sortBy && sortBy.length > 0) {
    const sort = sortBy[0]
    sortQuery.value = sort.order === 'desc' ? `-${sort.key}` : sort.key
  } else {
    sortQuery.value = '-created_at'
  }

  ApiService.query(`quality-control/get-qc-dispo-requests/${encodeURIComponent(filters.plant_code)}`, {
    params: {
      page,
      itemsPerPage,
      sort: sortQuery.value,
      search: searchValue.value,
      plant_id: filters.plant_id,
      plant_code: filters.plant_code,
      storage_location_id: filters.storage_location_id,
      date_from: filters.dateFrom,
      date_to: filters.dateTo,
    },
  })
    .then((response) => {
      if (requestId !== inventoryRequest) return
      if (!Array.isArray(response.data?.data) || !Number.isFinite(Number(response.data?.total))) {
        throw new Error('Unexpected response while loading QC disposition requests.')
      }
      totalItems.value = response.data.total
      serverItems.value = response.data.data
      if (showCreateDialog.value && selectedRequest.value) {
        const refreshedRequest = serverItems.value.find(item => item.id === selectedRequest.value.id)
        if (refreshedRequest) selectedRequest.value = refreshedRequest
      }
      tableLoading.value = false
    })
    .catch((error) => {
      if (requestId !== inventoryRequest) return
      console.error(error)
      tableError.value = error.response?.data?.message || error.message || 'Could not load QC disposition requests.'
      serverItems.value = []
      totalItems.value = 0
      tableLoading.value = false
    })
}

const handlePlantChange = (plantId) => {
  filters.plant_id = plantId
  const selectedPlant = plantsOptions.value.find(plant => plant.value === plantId)
  filters.plant_code = selectedPlant?.plant_code ?? null
  filters.storage_locations = selectedPlant?.storage_locations ?? []
  storageLocations.value = filters.storage_locations.map(item => ({
    value: item.id,
    title: `${item.code} - ${item.name}`,
  }))
  filters.storage_location_id = storageLocations.value[0]?.value ?? null
  handleLocationChange()
}

const handleLocationChange = () => {
  serverItems.value = []
  totalItems.value = 0
  loadItems({ page: page.value, itemsPerPage: itemsPerPage.value, sortBy: [] })
}


const handleSearch = () => {
  const selectedPlant = plantsOptions.value.find(p => p.value === filters.plant_id)
  filters.plant_code = selectedPlant?.plant_code ?? null
  loadItems({
      page: page.value,
      itemsPerPage: itemsPerPage.value,
      sortBy: [],
  });
}

const isRequestCancellable = request =>
  Boolean(request?.material_document
    && Array.isArray(request.items)
    && request.items.some(item => item.cancel !== true && item.cancel !== 1 && item.cancel !== '1')
    && !isDispositionCancelled(request)
    && !hasActiveReceiptFor(request))

const cancellationDateLimit = postingDate => {
  const date = typeof postingDate === 'string' ? postingDate.slice(0, 10) : ''
  if (!Moment(date, 'YYYY-MM-DD', true).isValid()) return null
  const today = Moment().format('YYYY-MM-DD')
  return date < today ? date : today
}

const dispositionCancellationLimit = computed(() =>
  cancellationDateLimit(cancelDispositionTarget.value?.latest_goods_movement_log313?.posting_date)
)

const openCancelDispositionDialog = request => {
  cancelDispositionTarget.value = request
  cancelDispositionDate.value = dispositionCancellationLimit.value
  cancelDispositionErrors.value = dispositionCancellationLimit.value ? [] : ['The latest 313 posting date is unavailable or invalid. Refresh the table and try again.']
  cancelDispositionDialog.value = true
}

const closeCancelDispositionDialog = () => {
  cancelDispositionDialog.value = false
  cancelDispositionTarget.value = null
  cancelDispositionDate.value = null
  cancelDispositionErrors.value = []
}

const confirmCancelDisposition = async () => {
  const target = cancelDispositionTarget.value
  if (!target || cancelDispositionSubmitting.value) return
  if (!target.latest_goods_movement_log313) {
    cancelDispositionErrors.value = ['No latest goods movement log 313 found.']
    return
  }
  if (isDispositionCancelled(target)) {
    cancelDispositionErrors.value = ['The latest 313 goods movement has already been cancelled.']
    return
  }
  if (!dispositionCancellationLimit.value) {
    cancelDispositionErrors.value = ['The latest 313 posting date is unavailable or invalid. Refresh the table and try again.']
    return
  }
  if (!Moment(cancelDispositionDate.value, 'YYYY-MM-DD', true).isValid() || cancelDispositionDate.value < dispositionCancellationLimit.value) {
    cancelDispositionErrors.value = ['Select a valid cancellation date no earlier than the 313 posting date or today.']
    return
  }
  cancelDispositionSubmitting.value = true
  cancelDispositionErrors.value = []
 
  try {
    const { data } = await ApiService.post('quality-control/cancel-313', {
      // pass the movement log 313 as target id
      id: target.latest_goods_movement_log313?.id,
      cancel_date: cancelDispositionDate.value,
    })
    const errors = [...(data?.errors ?? []), ...(data?.errors_913 ?? [])]

    if (data?.status === 'S') {
      toast.value = {
        message: data.only_913
          ? `Linked ALC 913 ${target.linked913?.material_document ?? ''} cancelled successfully.`
          : `Goods movement ${target.material_document ?? ''} cancelled successfully.`,
        color: 'success',
        show: true,
      }
      closeCancelDispositionDialog()
      loadItems({ page: page.value, itemsPerPage: itemsPerPage.value, sortBy: [] })
    } else {
      cancelDispositionErrors.value = errors.length
        ? errors.map(error => error.MESSAGE || error.message).filter(Boolean)
        : ['Failed to cancel the goods movement.']
    }
  } catch (error) {
    console.error('Failed to cancel QC disposition:', error)
    cancelDispositionErrors.value = [error.response?.data?.message || 'Failed to cancel the goods movement.']
  } finally {
    cancelDispositionSubmitting.value = false
  }
}

const requestItems = computed(() => Array.isArray(selectedRequest.value?.items) ? selectedRequest.value.items : [])
const formatMovementLogs = logs => {
  const entries = Array.isArray(logs) ? logs : (logs ? [logs] : [])
  return entries.filter(log => log != null).map(log => {
    const cancellations = new Map()
    const entries = [log, ...(Array.isArray(log.items) ? log.items : [])]
    for (const entry of entries) {
      if (!entry?.cancel_material_document) continue
      const document = entry.cancel_material_document
      if (!cancellations.has(document) || (!cancellations.get(document) && entry.cancel_date)) {
        cancellations.set(document, entry.cancel_date)
      }
    }
    return { log, cancellations: Array.from(cancellations, ([document, date]) => ({ document, date })) }
  })
}
const movementLogHistory = computed(() => {
  const history = []
  if (canCancelDisposition.value) {
    history.push({ type: '313', logs: formatMovementLogs(selectedRequest.value?.goods_movement_log313) })
  }
  if (showReceiving.value) {
    history.push({ type: '315', logs: formatMovementLogs(selectedRequest.value?.goods_movement_log315) })
  }
  return history
})
const totalSelectedQuantity = computed(() => {
  if (!Array.isArray(selectedRequest.value?.items) || requestItems.value.some(item =>
    item.entry_qty == null || item.entry_qty === '' || !Number.isFinite(Number(item.entry_qty))
  )) return '--'
  return requestItems.value.reduce((sum, item) => sum + Number(item.entry_qty), 0)
})
const refDocNumber = ref('')
const postingDate = ref('')
const documentDate = ref('')
const dispoLoading = ref(false)
const simulateCompleted = ref(false)
const postingAttempted = ref(false)
const dialogAlert = ref({ show: false, type: 'success', message: '' })
const simulationErrors = ref([])

const openCreateDialog = (item) => {
  selectedRequest.value = item
  refDocNumber.value = item.ref_doc_number ?? ''
  postingDate.value = item.posting_date ? String(item.posting_date).slice(0, 10) : ''
  documentDate.value = item.document_date ? String(item.document_date).slice(0, 10) : ''
  simulateCompleted.value = false
  postingAttempted.value = false
  simulationErrors.value = []
  dialogAlert.value = { show: false, type: 'success', message: '' }
  showCreateDialog.value = true
}

const handleReceive = async (method) => {
  if (dispoLoading.value || postingAttempted.value || (method !== 'simulate' && !simulateCompleted.value)) return
  if (selectedDispositionCancelled.value) {
    dialogAlert.value = { show: true, type: 'error', message: 'Receiving is unavailable because the latest 313 goods movement was cancelled.' }
    return
  }
  if (hasActiveReceipt.value) {
    dialogAlert.value = { show: true, type: 'error', message: 'This request has already been received.' }
    return
  }

  simulateCompleted.value = false
  simulationErrors.value = []
  dialogAlert.value = { show: false, type: 'success', message: '' }
  if (!selectedRequest.value?.material_document || !requestItems.value.length || totalSelectedQuantity.value === '--') {
    dialogAlert.value = { show: true, type: 'error', message: 'A material document and pallet details with valid quantities are required.' }
    return
  }
  if (!filters.plant_code || !filters.storage_location_id) {
    dialogAlert.value = { show: true, type: 'error', message: 'Select a plant and storage location.' }
    return
  }
  if (!Moment(postingDate.value, 'YYYY-MM-DD', true).isValid() || !Moment(documentDate.value, 'YYYY-MM-DD', true).isValid()) {
    dialogAlert.value = { show: true, type: 'error', message: 'Select valid posting and document dates.' }
    return
  }

  dispoLoading.value = true
  if (method !== 'simulate') postingAttempted.value = true
  try {
    const response = await ApiService.post('inventories/quality-inspection', {
      method,
      gr_gi_slip_number: selectedRequest.value.material_document,
      ref_doc_number: refDocNumber.value,
      posting_date: postingDate.value,
      document_date: documentDate.value,
      remarks: selectedRequest.value.remarks,
      status: 'for-qc-dispo',
      plant_code: filters.plant_code,
      storage_location_id: filters.storage_location_id,
      from_qc_disposition: true,
      type: 'qc-disposition-receive',
      items: requestItems.value.map(item => ({
        physical_id: item.physical_id,
        rfid_code: item.rfid_code,
        rfid_type: item.rfid_type,
        type_slug: item.type_slug,
        batch: item.batch,
        material_code: item.material,
        entry_qty: item.entry_qty,
        entry_uom: item.entry_uom,
        designated_block_id: item.designated_block_id,
        layer_position: item.layer_position,
      })),
    }, { timeout: 300000 })

    const data = response.data
    if (Array.isArray(data?.results)) {
      if (!data.results.length || data.results.some(result => result.status !== 'S')) {
        simulationErrors.value = data.results.flatMap(result => (result.errors ?? []).map(error => error.MESSAGE))
        throw new Error('One or more chunks failed or returned an unrecognized status.')
      }
    } else {
      const movements = [data?.goods_movement_313, data?.goods_movement_315].filter(Boolean)
      if (!movements.length || movements.some(movement => movement.status !== 'S')) {
        simulationErrors.value = movements.flatMap(movement => (movement.returns ?? []).filter(entry => entry.MESSAGE).map(entry => entry.MESSAGE))
        throw new Error('The response did not confirm a successful goods movement.')
      }
    }

    if (method === 'simulate') {
      simulateCompleted.value = true
      dialogAlert.value = { show: true, type: 'success', message: 'Simulation completed. You may now post the receipt.' }
    } else {
      dialogAlert.value = { show: true, type: 'success', message: 'QC disposition receipt posted successfully.' }
      loadItems({ page: page.value, itemsPerPage: itemsPerPage.value, sortBy: [] })
    }
  } catch (error) {
    console.error('Failed to process QC disposition receipt:', error)
    const message = error.response?.data?.message || error.message || 'Could not process the receipt.'
    dialogAlert.value = {
      show: true,
      type: 'error',
      message: method === 'simulate' ? message : `${message} Check the request status before retrying.`,
    }
    if (method !== 'simulate') loadItems({ page: page.value, itemsPerPage: itemsPerPage.value, sortBy: [] })
  } finally {
    dispoLoading.value = false
  }
}

const cancelDialog = ref(false)
const cancelTarget = ref(null)
const cancelDate = ref(null)
const cancelSubmitting = ref(false)
const cancelErrors = ref([])
const cancelOutcomeUnknown = ref(false)
const receivingCancellationLimit = computed(() =>
  cancellationDateLimit(cancelTarget.value?.latest_goods_movement_log315?.posting_date)
)

const openCancelDialog = (item) => {
  cancelTarget.value = item
  cancelDate.value = receivingCancellationLimit.value
  cancelErrors.value = receivingCancellationLimit.value ? [] : ['The latest 315 posting date is unavailable or invalid. Refresh the table and try again.']
  cancelOutcomeUnknown.value = false
  cancelDialog.value = true
}

const closeCancelDialog = () => {
  if (cancelSubmitting.value) return
  cancelDialog.value = false
  cancelTarget.value = null
  cancelErrors.value = []
}

const confirmCancelReceiving = async () => {
  if (cancelSubmitting.value || cancelOutcomeUnknown.value) return
  const target = cancelTarget.value
  if (isDispositionCancelled(target)) {
    cancelErrors.value = ['Receiving cancellation is unavailable because the latest 313 goods movement was cancelled.']
    return
  }
  const transfer = target?.stock_transfer315
  if (!target?.receiving_material_document || !transfer?.id || !transfer.material_document
    || String(transfer.material_document) !== String(target.receiving_material_document)) {
    cancelErrors.value = ['The matching 315 stock transfer could not be found. Refresh the table and try again.']
    return
  }
  if (!receivingCancellationLimit.value) {
    cancelErrors.value = ['The latest 315 posting date is unavailable or invalid. Refresh the table and try again.']
    return
  }
  console.log(cancelDate.value, receivingCancellationLimit.value)
  if (!Moment(cancelDate.value, 'YYYY-MM-DD', true).isValid() || cancelDate.value < receivingCancellationLimit.value) {
    console.log('Invalid cancellation date:', cancelDate.value)
    cancelErrors.value = ['Select a valid cancellation date no earlier than the 315 posting date or today.']
    return
  }

  cancelSubmitting.value = true
  cancelErrors.value = []

  try {
    const { data } = await ApiService.post('stock-transfer-receiving-cancel-315', {
      stock_transfer_id: transfer.id,
      id: target.id, // qc disposition request id
      cancel_date: cancelDate.value,
    })
    if (data?.status === 'S') {
      toast.value = { message: `Material document ${target.receiving_material_document} cancelled successfully.`, color: 'success', show: true }
      cancelDialog.value = false
      cancelTarget.value = null
    } else {
      const errors = Array.isArray(data?.errors) ? data.errors.map(error => error.MESSAGE || error.message).filter(Boolean) : []
      cancelErrors.value = errors.length ? errors : ['Failed to cancel the receiving material document.']
    }
  } catch (error) {
    console.error('Failed to cancel QC disposition receipt:', error)
    cancelOutcomeUnknown.value = true
    const message = error.response?.data?.message || 'Cancellation could not be confirmed.'
    cancelErrors.value = [`${message} Check the request status before retrying.`]
  } finally {
    cancelSubmitting.value = false
    loadItems({ page: page.value, itemsPerPage: itemsPerPage.value, sortBy: [] })
  }
}

</script>

<template>
  <VCard variant="flat" border class="mb-5 position-relative bg-grey-75" 
      style="border-left: 4px solid rgb(var(--v-theme-primary)) !important;
      background-color: rgb(var(--v-table-header-color));">
      <VCardText class="pa-4 pa-sm-6">
          <VRow align="center" justify="space-between" class="ga-3">
              <VCol cols="12" sm="8">
                  <div class="d-flex align-center ga-4">
                      <VAvatar color="primary" variant="tonal" rounded="lg" size="52">
                          <VIcon icon="ri-thumb-up-line" size="28" />
                      </VAvatar>
                      <div>
                          <div class="text-h4 font-weight-bold">Total Disposition Requests</div>
                          <div class="text-body-2 text-medium-emphasis mt-1">
                              All submitted disposition requests
                          </div>
                      </div>
                  </div>
              </VCol>
              <VCol cols="12" sm="auto" class="d-flex justify-sm-end">
                  <VChip color="primary" variant="tonal" size="large" prepend-icon="ri-file-list-3-line">
                      {{ totalItems.toLocaleString('en-US') }} {{ totalItems === 1 ? 'item' : 'items' }}
                  </VChip>
              </VCol>
          </VRow>
      </VCardText>
  </VCard>

  <VRow class="align-center mt-4 mb-3" dense>
    <VCol cols="12" md="4">
      <VTextField
        v-model="searchValue"
        placeholder="Search..."
        append-inner-icon="ri-search-line"
        single-line
        hide-details
        density="compact"
        @keyup.enter="handleSearch"
      />
    </VCol>
    <VCol cols="12" md="3">
      <v-select
        label="Filter by Plant"
        density="compact"
        hide-details
        :items="plantsOptions.length > 1 ? [{ title: 'All', value: null }, ...plantsOptions] : plantsOptions"
        @update:model-value="handlePlantChange"
        v-model="filters.plant_id"
      />
    </VCol>
    <VCol cols="12" md="3">
      <v-select
        label="Issuing Sloc"
        density="compact"
        hide-details
        :items="storageLocations"
        v-model="filters.storage_location_id"
        @update:model-value="handleLocationChange"
      />
    </VCol>
    
    <VCol cols="12" md="2">
      <v-btn
        block
        color="primary"
        prepend-icon="ri-search-eye-line"
        @click="handleSearch"
      >
        <template #prepend>
          <v-icon color="white"></v-icon>
        </template>
        Search
      </v-btn>
    </VCol>
  </VRow>

  <VRow class="align-center mt-1 mb-3" dense>
    <VCol cols="12" md="2">
      <VTextField
        v-model="filters.dateFrom"
        label="Posting Date From"
        type="date"
        density="compact"
        variant="outlined"
        hide-details
      />
    </VCol>
    <VCol cols="12" md="2">
      <VTextField
        v-model="filters.dateTo"
        label="Posting Date To"
        type="date"
        density="compact"
        variant="outlined"
        hide-details
      />
    </VCol>
  </VRow>


  <v-dialog
    v-model="showCreateDialog"
    max-width="700"
    persistent
  >
    <v-card>
      <v-card-title class="text-h6 font-weight-bold pa-4">
        QC Disposition Request
        <v-alert
            v-if="showReceiving && !hasActiveReceipt && !selectedDispositionCancelled"
            text="Simulate and post QC disposition request to receive"
            type="info"
            variant="tonal"
        ></v-alert>
      </v-card-title>

      <v-divider />
      <v-card-text class="pa-4">
        <VRow dense class="mb-3">
          <VCol cols="12" :sm="canCancelDisposition ? 6 : 12">
            <VCard variant="outlined" rounded="lg" height="100%">
              <VCardText class="d-flex align-center ga-3 pa-3">
                <VAvatar color="primary" variant="tonal" rounded="lg" size="40">
                  <VIcon icon="ri-file-text-line" />
                </VAvatar>
                <div class="text-break">
                  <div class="text-caption text-medium-emphasis">313 Material Document</div>
                  <div class="text-body-1 font-weight-bold">{{ selectedRequest?.latest_goods_movement_log313?.material_document ?? 'N/A' }}</div>
                </div>
              </VCardText>
            </VCard>
          </VCol>
          <VCol v-if="canCancelDisposition" cols="12" sm="6">
            <VCard variant="outlined" rounded="lg" height="100%">
              <VCardText class="d-flex align-center ga-3 pa-3">
                <VAvatar color="primary" variant="tonal" rounded="lg" size="40">
                  <VIcon icon="ri-file-text-line" />
                </VAvatar>
                <div class="text-break">
                  <div class="text-caption text-medium-emphasis">913 Material Document</div>
                  <div class="text-body-1 font-weight-bold">{{ selectedRequest?.goods_movement913?.material_document ?? 'N/A' }}</div>
                </div>
              </VCardText>
            </VCard>
          </VCol>
        </VRow>
        <v-alert v-if="selectedDispositionCancelled" type="warning" variant="tonal" class="mb-4">
          The latest 313 goods movement was cancelled. Receiving actions are unavailable.
        </v-alert>
        <v-alert v-if="dialogAlert.show" :type="dialogAlert.type" variant="tonal" class="mb-4">
          {{ dialogAlert.message }}
          <ul v-if="simulationErrors.length" class="ml-4 mt-1">
            <li v-for="(error, index) in simulationErrors" :key="index">{{ error }}</li>
          </ul>
        </v-alert>
        <VTextField
          :model-value="selectedRequest?.material_document ?? ''"
          label="GR GI Slip Number"
          density="compact"
          variant="outlined"
          bg-color="grey-50"
          class="mb-3"
          hide-details="auto"
          readonly
        />
        <VTextField
          v-model="refDocNumber"
          label="Ref Doc Number"
          density="compact"
          variant="outlined"
          class="mb-3"
          hide-details="auto"
          :readonly="!showReceiving || selectedDispositionCancelled"
          :disabled="dispoLoading || postingAttempted"
          @update:model-value="simulateCompleted = false; dialogAlert.show = false"
        />

        <VTextField
            v-model="postingDate"
            label="Posting Date"
            type="date"
            density="compact"
            variant="outlined"
            class="mb-3"
            hide-details="auto"
            :readonly="!showReceiving || selectedDispositionCancelled || dispoLoading || postingAttempted || hasActiveReceipt"
            @update:model-value="simulateCompleted = false; dialogAlert.show = false"
        />

        <VTextField
            v-model="documentDate"
            label="Document Date"
            type="date"
            density="compact"
            variant="outlined"
            class="mb-3"
            hide-details="auto"
            :readonly="!showReceiving || selectedDispositionCancelled || dispoLoading || postingAttempted || hasActiveReceipt"
            @update:model-value="simulateCompleted = false; dialogAlert.show = false"
        />
       
        <v-textarea
          :model-value="selectedRequest?.remarks ?? ''"
          class="mb-4"
          label="Remarks"
          lines="1"
          variant="outlined"
          density="compact"
          bg-color="grey-50"
          readonly
        />
        <v-divider class="mb-4" />
        <div class="d-flex gap-3 mb-4">
          <v-card
            variant="tonal"
            color="primary"
            rounded="lg"
            class="flex-1-1"
          >
            <v-card-text class="pa-3">
              <div class="text-caption text-medium-emphasis text-uppercase font-weight-bold mb-1">Total Pallets</div>
              <div class="text-h5 font-weight-bold">{{ Array.isArray(selectedRequest?.items) ? requestItems.length : '--' }}</div>
            </v-card-text>
          </v-card>
          <v-card
            variant="tonal"
            color="success"
            rounded="lg"
            class="flex-1-1"
          >
            <v-card-text class="pa-3">
              <div class="text-caption text-medium-emphasis text-uppercase font-weight-bold mb-1">Total Quantity</div>
              <div class="text-h5 font-weight-bold">{{ totalSelectedQuantity }}</div>
            </v-card-text>
          </v-card>
        </div>
        <v-table density="compact">
          <thead>
            <tr>
              <th>Physical ID</th>
              <th>Batch</th>
              <th class="text-center">Quantity</th>
              <th>Bin Location</th>
              <th class="text-center">Layer</th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="item in requestItems"
              :key="item.id"
            >
              <td>{{ item.physical_id ?? '--' }}</td>
              <td>{{ item.batch ?? '--' }}</td>
              <td class="text-center">{{ item.entry_qty ?? '--' }} {{ item.entry_uom }} </td>
              <td>{{ item.designated_block?.lot?.label && item.designated_block?.label ? `${item.designated_block.lot.label} - ${item.designated_block.label}` : '--' }}</td>
              <td class="text-center">{{ item.layer_position ?? '--' }}</td>
            </tr>
          </tbody>
        </v-table>
        <div v-if="!requestItems.length" class="text-center text-medium-emphasis py-4">
          No pallet details available.
        </div>
        
      </v-card-text>

      <v-divider />
      <v-card-text class="pa-4">
        <div v-for="group in movementLogHistory" :key="group.type" class="mb-4">
          <div class="text-subtitle-1 font-weight-bold mb-3">{{ group.type }} Material Document History</div>
          <div v-if="!group.logs.length" class="text-medium-emphasis">No material document logs available.</div>
          <v-timeline v-else side="end" align="start" density="compact">
            <v-timeline-item
              v-for="({ log, cancellations }, index) in group.logs"
              :key="log.id ?? index"
              :dot-color="cancellations.length ? 'error' : 'primary'"
              size="small"
            >
              <v-card variant="outlined" class="mb-3">
                <v-card-text class="pa-3">
                  <div class="d-flex flex-wrap align-center ga-2 mb-2">
                    <span class="font-weight-bold">Material Document: {{ log.material_document ?? '--' }}</span>
                    <v-chip v-if="cancellations.length" size="small" color="error" variant="tonal">Cancelled</v-chip>
                  </div>
                  <div>Year: {{ log.material_document_year ?? '--' }}</div>
                  <div>Posting Date: {{ log.posting_date ?? '--' }}</div>
                  <div>Document Date: {{ log.document_date ?? '--' }}</div>
                  <div v-for="cancellation in cancellations" :key="cancellation.document" class="mt-2">
                      Cancellation MatDoc:
                      <span class="text-error font-weight-medium">{{ cancellation.document }}</span>
                      <span v-if="cancellation.date"> ({{ cancellation.date }})</span>
                  </div>
                </v-card-text>
              </v-card>
            </v-timeline-item>
          </v-timeline>
        </div>
      </v-card-text>

      <v-card-actions class="pa-4">
        <v-btn
          color="error"
          variant="outlined"
          :disabled="dispoLoading"
          @click="showCreateDialog = false"
        >
          Close
        </v-btn>
        <v-spacer />
        <v-btn
          v-if="showReceiving && !hasActiveReceipt && !selectedDispositionCancelled"
          color="secondary"
          variant="outlined"
          :disabled="dispoLoading || postingAttempted"
          :loading="dispoLoading && !postingAttempted"
          @click="handleReceive('simulate')"
        >
          Simulate
        </v-btn>
        <v-btn
          v-if="showReceiving && !hasActiveReceipt && !selectedDispositionCancelled && (simulateCompleted || postingAttempted)"
          class="px-6"
          color="primary"
          variant="outlined"
          :disabled="dispoLoading || postingAttempted"
          :loading="dispoLoading && postingAttempted"
          @click="handleReceive('')"
        >
          Post
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <v-dialog v-model="cancelDispositionDialog" max-width="520" persistent>
    <v-card>
      <v-card-title class="text-h6 font-weight-bold">Cancel QC Disposition</v-card-title>
      <v-divider />
      <v-card-text>
        <p class="mb-4">
          This will reverse material document
          <strong>{{ cancelDispositionTarget?.material_document ?? '--' }}</strong> (movement type 313)
          and its linked ALC 913, if posted. This action cannot be undone.
        </p>
        <VTextField
          v-model="cancelDispositionDate"
          type="date"
          label="Cancel Date"
          :max="dispositionCancellationLimit"
          density="compact"
          hide-details
        />
        <v-alert v-if="cancelDispositionErrors.length" type="error" density="compact" class="mt-4">
          <div v-for="(error, index) in cancelDispositionErrors" :key="index">{{ error }}</div>
        </v-alert>
      </v-card-text>
      <v-card-actions>
        <v-spacer />
        <v-btn variant="outlined" color="secondary" :disabled="cancelDispositionSubmitting" @click="closeCancelDispositionDialog">
          Close
        </v-btn>
        <v-btn color="error" :loading="cancelDispositionSubmitting" :disabled="cancelDispositionSubmitting" @click="confirmCancelDisposition">
          Confirm Cancel
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <v-dialog v-model="cancelDialog" max-width="580" persistent>
    <v-card>
      <v-card-title class="text-h6 font-weight-bold mt-2">Cancel Receiving</v-card-title>
      <v-divider />
      <v-card-text>
        <p class="mb-4 mt-3">
          Do you want to cancel material document <strong>{{ cancelTarget?.receiving_material_document }}</strong>?
          This will reverse the BU 315 receipt and cannot be undone.
        </p>
        <VTextField
          v-model="cancelDate"
          type="date"
          label="Cancel Posting Date"
          :max="receivingCancellationLimit"
          :disabled="cancelSubmitting || cancelOutcomeUnknown"
          density="compact"
          hide-details
        />
        <v-alert v-if="cancelErrors.length" type="error" density="compact" class="mt-4">
          <div v-for="(error, index) in cancelErrors" :key="index">{{ error }}</div>
        </v-alert>
      </v-card-text>
      <v-card-actions class="px-4 mb-2">
        <v-spacer />
        <v-btn variant="outlined" color="secondary" :disabled="cancelSubmitting" @click="closeCancelDialog">Close</v-btn>
        <v-btn variant="flat" color="error" :loading="cancelSubmitting" :disabled="!cancelDate || cancelSubmitting || cancelOutcomeUnknown" @click="confirmCancelReceiving">
          Confirm Cancel
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>

  <VCard>
    <v-alert v-if="tableError" type="error" variant="tonal" class="ma-4">
      {{ tableError }}
    </v-alert>
    <VDataTableServer
        v-model:items-per-page="itemsPerPage"
        :headers="headers"
        :items="serverItems"
        :items-length="totalItems"
        :loading="tableLoading"
        item-value="id"
        density="compact"
        @update:options="loadItems"
        class="text-no-wrap"
    >
        <template #header.material_document="{ column }">
            <span>MATERIAL</span><br />
            <span>DOCUMENT</span>
        </template>
        <template #header.material_document_year="{ column }">
            <span>MATDOC</span><br />
            <span>YEAR</span>
        </template>
        <template #header.document_date="{ column }">
            <span>DOCUMENT</span><br />
            <span>DATE</span>
        </template>
         <template #header.no_of_pallets="{ column }">
            <span>NO. OF</span><br />
            <span>PALLETS</span>
        </template>
      <template #item.action="{ item }">
        <v-menu location="end">
          <template #activator="{ props: menuProps }">
            <v-btn icon="ri-more-2-line" variant="text" color="grey" aria-label="Request actions" v-bind="menuProps" />
          </template>
          <v-list>
            <v-list-item prepend-icon="ri-eye-line" @click="openCreateDialog(item)">View Details</v-list-item>
            <v-list-item
              v-if="canCancelDisposition && isRequestCancellable(item)"
              prepend-icon="ri-close-circle-line"
              @click="openCancelDispositionDialog(item)"
            >
              Cancel
            </v-list-item>
            <v-list-item
              v-if="canCancelReceiving && hasActiveReceiptFor(item) && !isDispositionCancelled(item)"
              prepend-icon="ri-close-circle-line"
              @click="openCancelDialog(item)"
            >
              Cancel Receiving
            </v-list-item>
          </v-list>
        </v-menu>
      </template>
      <template #item.material_id="{ item }">
        {{ item.material?.description }}
      </template>
      <template #item.no_of_pallets="{ item }">
        <v-chip color="info" variant="outlined">
            {{ item.items?.length.toLocaleString('en-US') }} {{ item.items?.length === 1 ? 'PALLET' : 'PALLETS' }}
        </v-chip>
      </template>
      <template #item.requested_by="{ item }">
        {{ item.user?.name }}
      </template>
      <template #item.tr_no="{ item }">
        {{ item.latest_goods_movement_log313?.movement_transfer_request?.transaction_no }}
      </template>
      <template #item.to_no="{ item }">
        <span v-if="item.latest_goods_movement_log313?.movement_transfer_request?.movement_transfer_order?.transaction_no">
          {{ item.latest_goods_movement_log313?.movement_transfer_request?.movement_transfer_order?.transaction_no }}
        </span>
        <v-chip
          v-else
          size="small"
          color="warning"
          variant="tonal"
        >
          Pending
        </v-chip>
      </template>
      <template #item.created_at="{ item }">
        {{ item.created_at ? Moment(item.created_at).format('MM/DD/YY hh:mm A') : '' }}
      </template>

        <template #item.status="{ item }">
            <div class="d-flex flex-column align-start ga-1 py-1">
              <div v-if="canCancelDisposition" class="d-flex flex-column align-start ga-1">
                <span v-if="showReceiving" class="text-caption font-weight-bold">313</span>
                <template v-if="isDispositionCancelled(item)">
                    <v-chip
                        size="small"
                        color="error"
                        variant="tonal"
                        prepend-icon="ri-close-circle-line"
                    >
                        Cancelled
                    </v-chip>
                    <div class="d-flex align-center ga-1 text-caption text-error ps-1">
                        <v-icon size="13" icon="ri-close-circle-line" />
                        <span class="text-decoration-line-through">
                            {{ item.latest_goods_movement_log313?.material_document }}
                        </span>
                    </div>
                </template>
                <v-chip v-else-if="item.latest_goods_movement_log313?.material_document" size="small" :color="hasActiveReceiptFor(item) ? 'success' : 'warning'" variant="tonal">
                  {{ hasActiveReceiptFor(item) ? 'Received by QC' : 'For QC Receiving' }}
                </v-chip>
                <span v-else class="text-medium-emphasis">--</span>
              </div>

              <div v-if="showReceiving" class="d-flex flex-column align-start ga-1">
                <span v-if="canCancelDisposition" class="text-caption font-weight-bold">315</span>
                <template v-if="hasActiveReceiptFor(item)">
                <v-chip
                    size="small"
                    color="success"
                    variant="tonal"
                    prepend-icon="ri-checkbox-circle-line"
                >
                    Received
                </v-chip>

                <div class="d-flex align-center ga-1 text-caption ps-1">
                    <v-icon size="14" icon="ri-file-text-line" class="text-medium-emphasis" />
                    <span class="font-weight-medium text-high-emphasis">
                    {{ item.latest_goods_movement_log315?.material_document }}
                    </span>
                </div>
                </template>

                <v-chip v-else-if="isDispositionCancelled(item)" size="small" color="error" variant="tonal">
                  Cancelled by ALC
                </v-chip>
                <template v-else>
                    <v-chip
                        size="small"
                        color="warning"
                        variant="tonal"
                        prepend-icon="ri-time-line"
                    >
                        For QC Receiving
                    </v-chip>

                <v-tooltip
                    v-if="item.latest_goods_movement_log315?.cancel_material_document"
                    text="Previous receiving document was cancelled; awaiting re-receiving"
                    location="bottom"
                >
                    <template #activator="{ props }">
                    <div
                        v-bind="props"
                        class="d-flex align-center ga-1 text-caption text-error ps-1 cursor-pointer"
                    >
                        <v-icon size="13" icon="ri-close-circle-line" />
                        <span class="text-decoration-line-through">
                        {{ item.latest_goods_movement_log315?.material_document }}
                        </span>
                    </div>
                    </template>
                </v-tooltip>
                </template>
              </div>
            </div>
        </template>


    </VDataTableServer>
  </VCard>
    <Loader :show="pageLoading" />
    <Toast v-model:show="toast.show" :message="toast.message" :color="toast.color" />
</template>
