<template>
  <div class="min-h-screen bg-gray-50 p-6 font-sans">
    <h1 class="text-2xl font-bold text-gray-800 mb-4">Customer Summary</h1>

    <!-- 🔍 Search Box -->
    <div class="mb-4">
      <input
        v-model="search"
        type="text"
        placeholder="Search by field or value..."
        class="w-full max-w-md px-4 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring focus:border-blue-300"
      />
    </div>

    <!-- 📊 Filtered Table -->
    <div class="overflow-auto rounded-lg shadow border border-gray-300 bg-white">
      <table class="min-w-full divide-y divide-gray-200">
        <tbody>
          <tr
            v-for="(row, i) in filteredRows"
            :key="i"
            class="even:bg-gray-50 border-b border-gray-200"
          >
            <th class="text-left px-5 py-3 bg-gray-100 text-sm font-medium text-gray-700 w-1/3 border-r border-gray-200">
              {{ row.header.name }}
            </th>
            <td class="px-5 py-3 text-sm text-gray-900">
              {{ formatValue(row.value) }}
            </td>
          </tr>
        </tbody>
      </table>

      <div
        v-if="filteredRows.length === 0"
        class="p-4 text-gray-500 text-sm"
      >
        No matching fields found.
      </div>
    </div>
  </div>
</template>

<script setup>
import json from '~/data/customer.json'
import { ref, computed } from 'vue'

const headers = json.MasterCustomerSummary.header
const data = json.MasterCustomerSummary.data[0]
const search = ref('')

// 🔍 Improved filter: checks both keys and values
const filteredRows = computed(() => {
  if (!search.value.trim()) {
    return headers.map((header, i) => ({ header, value: data[i] }))
  }

  const term = search.value.toLowerCase()
  return headers
    .map((header, i) => ({
      header,
      value: data[i]
    }))
    .filter(({ header, value }) => {
      const keyMatch = header.name.toLowerCase().includes(term)
      const valMatch = value !== null && value !== undefined && String(value).toLowerCase().includes(term)
      return keyMatch || valMatch
    })
})

function formatValue(value) {
  return value === null || value === undefined || value === '' ? '—' : String(value)
}
</script>
