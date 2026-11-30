<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link, router } from '@inertiajs/vue3';
import { ref, computed, watch, onBeforeUnmount } from 'vue';
import axios from 'axios';

const props = defineProps({
    members: Object,
    search: String,
});

const keyword = ref(props.search || '');
const hasilCari = ref(null);
const sedangMencari = ref(false);
const pesanError = ref('');

let timer = null;
let permintaan = null;

const daftarAnggota = computed(() => hasilCari.value ?? props.members.data);

async function ambilHasil() {
    if (permintaan) {
        permintaan.abort();
    }
    permintaan = new AbortController();
    sedangMencari.value = true;
    pesanError.value = '';

    try {
        const respons = await axios.get(route('members.search'), {
            params: { q: keyword.value.trim() },
            signal: permintaan.signal,
        });
        hasilCari.value = respons.data;
        sedangMencari.value = false;
    } catch (error) {
        if (axios.isCancel(error)) {
            return;
        }
        sedangMencari.value = false;
        pesanError.value = 'Pencarian gagal. Muat ulang halaman, lalu coba lagi.';
    }
}

function resetPencarian() {
    keyword.value = '';
}

watch(keyword, (nilai) => {
    clearTimeout(timer);

    if (nilai.trim() === '') {
        if (permintaan) {
            permintaan.abort();
        }
        hasilCari.value = null;
        sedangMencari.value = false;
        pesanError.value = '';
        return;
    }

    timer = setTimeout(ambilHasil, 300);
});

function hapus(id) {
    if (confirm('Yakin ingin menghapus data anggota ini?')) {
        router.delete(route('members.destroy', id), {
            onSuccess: () => {
                if (keyword.value.trim() !== '') {
                    ambilHasil();
                }
            },
        });
    }
}

onBeforeUnmount(() => {
    clearTimeout(timer);
    if (permintaan) {
        permintaan.abort();
    }
});
</script>

<template>
    <AuthenticatedLayout>
        <div class="p-6">
            <h1 class="text-xl font-bold mb-4">Data Anggota</h1>

            <div v-if="$page.props.flash?.success" class="my-2 text-green-600">
                {{ $page.props.flash.success }}
            </div>

            <div class="mb-4">
                <Link :href="route('members.create')" class="underline text-blue-600">
                    + Tambah Anggota
                </Link>
            </div>

            <div class="mb-4">
                <input
                    v-model="keyword"
                    type="text"
                    placeholder="Ketik nama atau NIS/NIM..."
                    class="border px-3 py-1.5 rounded"
                >
                <button
                    v-if="keyword.trim() !== ''"
                    type="button"
                    @click="resetPencarian"
                    class="ml-2 border px-2.5 py-1.5 rounded"
                >
                    Reset
                </button>
                <span v-if="sedangMencari" class="ml-2 text-gray-500">
                    Mencari...
                </span>
                <p v-if="pesanError" class="text-red-600 mt-1">
                    {{ pesanError }}
                </p>
            </div>

            <table border="1" cellpadding="10" cellspacing="0" class="w-full">
                <thead>
                    <tr>
                        <th>Foto</th>
                        <th>NIS/NIM</th>
                        <th>Nama</th>
                        <th>No. HP</th>
                        <th>Aksi</th>
                    </tr>
                </thead>
                <tbody>
                    <tr v-if="daftarAnggota.length === 0">
                        <td colspan="5">
                            {{ keyword.trim() !== '' ? 'Tidak ada anggota yang ditemukan.' : 'Belum ada data anggota.' }}
                        </td>
                    </tr>
                    <tr v-for="member in daftarAnggota" :key="member.id">
                        <td>
                            <img
                                v-if="member.foto"
                                :src="`/storage/${member.foto}`"
                                :alt="member.nama"
                                class="w-12 h-12 object-cover rounded"
                            >
                            <span v-else>-</span>
                        </td>
                        <td>{{ member.nis_nim }}</td>
                        <td>{{ member.nama }}</td>
                        <td>{{ member.no_hp ?? '-' }}</td>
                        <td>
                            <Link :href="route('members.edit', member.id)" class="underline mr-2">
                                Edit
                            </Link>
                            <button type="button" @click="hapus(member.id)" class="text-red-600 underline">
                                Hapus
                            </button>
                        </td>
                    </tr>
                </tbody>
            </table>

            <template v-if="hasilCari === null">
                <div class="mt-4">
                    Menampilkan {{ members.from ?? 0 }} sampai {{ members.to ?? 0 }} dari {{ members.total }} anggota.
                </div>
                <div class="mt-2">
                    <template v-for="link in members.links" :key="link.label">
                        <Link
                            v-if="link.url"
                            :href="link.url"
                            v-html="link.label"
                            :style="{ fontWeight: link.active ? 'bold' : 'normal', marginRight: '8px' }"
                        />
                        <span
                            v-else
                            v-html="link.label"
                            style="margin-right: 8px; color: gray;"
                        />
                    </template>
                </div>
            </template>
        </div>
    </AuthenticatedLayout>
</template>