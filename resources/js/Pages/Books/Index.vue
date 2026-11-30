<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Link, router } from '@inertiajs/vue3';
import { ref, computed, watch, onBeforeUnmount } from 'vue';
import axios from 'axios';

const props = defineProps({
    books: Object,
    search: String,
});

const keyword = ref(props.search || '');
const hasilCari = ref(null);
const sedangMencari = ref(false);
const pesanError = ref('');

let timer = null;
let permintaan = null;

const daftarBuku = computed(() => hasilCari.value ?? props.books.data);

async function ambilHasil() {
    if (permintaan) {
        permintaan.abort();
    }
    permintaan = new AbortController();
    sedangMencari.value = true;
    pesanError.value = '';

    try {
        const respons = await axios.get(route('books.search'), {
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

    // Ubah angka 300 menjadi 800 jika menerapkan Latihan Mandiri jeda 800 ms
    timer = setTimeout(ambilHasil, 300);
});

function hapus(id) {
    if (confirm('Yakin ingin menghapus buku ini?')) {
        router.delete(route('books.destroy', id), {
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

        <div>
            <h1>Data Buku</h1>

            <!-- Flash Message -->
            <div v-if="$page.props.flash?.success" style="color: green; margin-bottom: 10px;">
                {{ $page.props.flash.success }}
            </div>

            <br>

            <!-- Tombol Tambah -->
            <Link href="/books/create">
                + Tambah Buku
            </Link>

            <br><br>

            <!-- Live Search -->
            <input
                v-model="keyword"
                type="text"
                placeholder="Ketik judul, pengarang, atau penerbit..."
            >

            <button
                v-if="keyword.trim() !== ''"
                type="button"
                @click="resetPencarian"
                style="margin-left: 6px;"
            >
                Reset
            </button>

            <span v-if="sedangMencari" style="margin-left: 8px; color: gray;">
                Mencari...
            </span>

            <p v-if="pesanError" style="color: red; margin-top: 6px;">
                {{ pesanError }}
            </p>

            <br><br>

            <!-- Tabel Buku -->
            <table border="1" cellpadding="10" cellspacing="0">

                <thead>
                    <tr>
                        <th>Kode</th>
                        <th>Judul</th>
                        <th>Pengarang</th>
                        <th>Penerbit</th>
                        <th>Tahun</th>
                        <th>Stok</th>
                        <th>Aksi</th>
                    </tr>
                </thead>

                <tbody>

                    <tr v-if="daftarBuku.length === 0">
                        <td colspan="7">
                            {{ keyword.trim() !== '' ? 'Tidak ada buku yang ditemukan.' : 'Belum ada data buku.' }}
                        </td>
                    </tr>

                    <tr
                        v-for="book in daftarBuku"
                        :key="book.id"
                    >
                        <td>{{ book.kode_buku }}</td>
                        <td>{{ book.judul }}</td>
                        <td>{{ book.pengarang }}</td>
                        <td>{{ book.penerbit ?? '-' }}</td>
                        <td>{{ book.tahun ?? '-' }}</td>
                        <td>{{ book.stok }}</td>

                        <td>
                            <Link :href="`/books/${book.id}/edit`">
                                Edit
                            </Link>

                            &nbsp;

                            <button @click="hapus(book.id)">
                                Hapus
                            </button>
                        </td>
                    </tr>

                </tbody>

            </table>

            <br>

            <!-- Informasi jumlah data & Paginasi saat mode daftar normal -->
            <template v-if="hasilCari === null">
                <div>
                    Menampilkan
                    {{ books.from ?? 0 }}
                    sampai
                    {{ books.to ?? 0 }}
                    dari
                    {{ books.total }}
                    buku.
                </div>

                <br>

                <div>
                    <template v-for="link in books.links" :key="link.label">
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