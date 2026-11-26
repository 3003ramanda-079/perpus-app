<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link, router } from '@inertiajs/vue3';
import { ref } from 'vue';
const props = defineProps({ items: Object, search: String });
const keyword = ref(props.search || '');
function cari() { router.get(route('items.index'), { search: keyword.value }, { preserveState: true }); }
function hapus(id) { if (confirm('Hapus barang ini secara permanen?')) router.delete(route('items.destroy', id)); }
</script>
<template>
<AuthenticatedLayout><div class="p-6">
  <div class="mb-5 flex flex-wrap items-center justify-between gap-3"><h1 class="text-2xl font-bold text-gray-800">Data Inventaris</h1><Link :href="route('items.create')" class="rounded bg-emerald-600 px-4 py-2 text-white hover:bg-emerald-700">+ Tambah Barang</Link></div>
  <div v-if="$page.props.flash?.success" class="mb-4 rounded bg-green-100 p-3 text-green-800">{{ $page.props.flash.success }}</div>
  <div class="mb-4 flex gap-2"><input v-model="keyword" @keyup.enter="cari" class="w-full max-w-sm rounded border-gray-300" placeholder="Cari kode, nama, atau kategori..."><button @click="cari" class="rounded bg-gray-800 px-4 py-2 text-white">Cari</button></div>
  <div class="overflow-x-auto rounded bg-white shadow"><table class="w-full text-left text-sm"><thead class="bg-gray-100"><tr><th class="p-3">Kode</th><th class="p-3">Nama Barang</th><th class="p-3">Kategori</th><th class="p-3">Jumlah</th><th class="p-3">Lokasi Simpan</th><th class="p-3">Aksi</th></tr></thead><tbody><tr v-if="!items.data.length"><td colspan="6" class="p-4 text-center text-gray-500">Belum ada data barang.</td></tr><tr v-for="item in items.data" :key="item.id" class="border-t"><td class="p-3">{{ item.kode_barang }}</td><td class="p-3">{{ item.nama_barang }}</td><td class="p-3">{{ item.kategori }}</td><td class="p-3">{{ item.jumlah }}</td><td class="p-3">{{ item.lokasi_simpan }}</td><td class="p-3 whitespace-nowrap"><Link :href="route('items.edit', item.id)" class="mr-3 text-blue-600">Edit</Link><button @click="hapus(item.id)" class="text-red-600">Hapus</button></td></tr></tbody></table></div>
  <div class="mt-4 flex flex-wrap gap-2"><template v-for="link in items.links" :key="link.label"><Link v-if="link.url" :href="link.url" v-html="link.label" class="rounded border px-3 py-1" :class="link.active ? 'bg-gray-800 text-white' : 'bg-white'"/><span v-else v-html="link.label" class="px-3 py-1 text-gray-400"/></template></div>
</div></AuthenticatedLayout></template>
