<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link, useForm } from '@inertiajs/vue3';
const props = defineProps({ item: Object });
const form = useForm({ kode_barang: props.item.kode_barang, nama_barang: props.item.nama_barang, kategori: props.item.kategori, jumlah: props.item.jumlah, lokasi_simpan: props.item.lokasi_simpan });
function submit() { form.put(route('items.update', props.item.id)); }
</script>
<template><AuthenticatedLayout><div class="mx-auto max-w-2xl p-6"><h1 class="mb-5 text-2xl font-bold">Edit Barang</h1><form @submit.prevent="submit" class="space-y-4 rounded bg-white p-6 shadow"><div><label class="mb-1 block">Kode Barang</label><input v-model="form.kode_barang" class="w-full rounded border-gray-300"/><p v-if="form.errors.kode_barang" class="text-sm text-red-600">{{ form.errors.kode_barang }}</p></div>
<div><label class="mb-1 block">Nama Barang</label><input v-model="form.nama_barang" class="w-full rounded border-gray-300"/><p v-if="form.errors.nama_barang" class="text-sm text-red-600">{{ form.errors.nama_barang }}</p></div>
<div><label class="mb-1 block">Kategori</label><input v-model="form.kategori" class="w-full rounded border-gray-300"/><p v-if="form.errors.kategori" class="text-sm text-red-600">{{ form.errors.kategori }}</p></div>
<div><label class="mb-1 block">Jumlah</label><input v-model="form.jumlah" type="number" min="0" class="w-full rounded border-gray-300"/><p v-if="form.errors.jumlah" class="text-sm text-red-600">{{ form.errors.jumlah }}</p></div>
<div><label class="mb-1 block">Lokasi Simpan</label><input v-model="form.lokasi_simpan" class="w-full rounded border-gray-300"/><p v-if="form.errors.lokasi_simpan" class="text-sm text-red-600">{{ form.errors.lokasi_simpan }}</p></div><div class="flex gap-3 pt-2"><button type="submit" :disabled="form.processing" class="rounded bg-emerald-600 px-4 py-2 text-white disabled:opacity-50">{ form.processing ? 'Menyimpan...' : 'Simpan' }</button><Link :href="route('items.index')" class="rounded border px-4 py-2">Kembali</Link></div></form></div></AuthenticatedLayout></template>
