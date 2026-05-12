<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->
# Agent Rules — Project Standards

Dokumen ini berisi aturan wajib yang harus diikuti oleh AI saat membantu development project ini. Semua rules bersifat **mandatory** dan tidak boleh dilanggar tanpa persetujuan eksplisit dari developer.

---

## 1. 📁 Struktur Komponen

### Aturan
- **Wajib** membuat komponen UI (button, input, modal, card, badge, dsb.) di dalam folder `components/`.
- **Dilarang keras** menulis JSX komponen UI secara langsung di dalam file halaman (`pages/` atau `app/`).
- Setiap komponen harus berdiri sendiri, reusable, dan memiliki props yang jelas.

### Struktur Folder
```
components/
├── ui/
│   ├── Button.tsx
│   ├── Input.tsx
│   ├── Modal.tsx
│   ├── Card.tsx
│   └── Badge.tsx
├── layout/
│   ├── Navbar.tsx
│   ├── Sidebar.tsx
│   └── Footer.tsx
└── shared/
    └── ...
```

### Contoh BENAR ✅
```tsx
// pages/dashboard.tsx
import Button from '@/components/ui/Button';
import Card from '@/components/ui/Card';

export default function DashboardPage() {
  return (
    <Card>
      <Button variant="primary">Simpan</Button>
    </Card>
  );
}
```

### Contoh SALAH ❌
```tsx
// pages/dashboard.tsx — JANGAN lakukan ini
export default function DashboardPage() {
  return (
    <div className="rounded-xl shadow p-4">
      <button className="bg-blue-500 text-white px-4 py-2 rounded">
        Simpan
      </button>
    </div>
  );
}
```

---

## 2. 🌐 Struktur Fetching API

### Aturan
- **Dilarang keras** melakukan `fetch` atau `axios` call langsung di dalam file halaman.
- Semua base URL dan API key **wajib** disimpan di file `.env.local`.
- Semua konfigurasi API client (axios instance, headers, dsb.) **wajib** dibuat di `lib/api.js` atau `lib/api.ts`.
- Semua fungsi pemanggilan API **wajib** dikelompokkan di folder `services/`.

### Struktur Folder
```
lib/
└── api.ts          ← konfigurasi axios/fetch client

services/
├── authService.ts
├── userService.ts
└── productService.ts

.env.local
├── NEXT_PUBLIC_API_URL=https://api.example.com
└── API_SECRET_KEY=xxxx
```

### Contoh BENAR ✅
```ts
// lib/api.ts
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL,
  headers: { 'Content-Type': 'application/json' },
});

export default api;
```

```ts
// services/userService.ts
import api from '@/lib/api';

export const getUsers = () => api.get('/users');
export const getUserById = (id: string) => api.get(`/users/${id}`);
```

```tsx
// pages/users.tsx
import { getUsers } from '@/services/userService';
```

### Contoh SALAH ❌
```tsx
// pages/users.tsx — JANGAN lakukan ini
export default function UsersPage() {
  const res = await fetch('https://api.example.com/users', {
    headers: { Authorization: 'Bearer hardcoded-token' },
  });
}
```

---

## 3. 🔐 Hooks Harus Co-located di Folder Halaman

### Aturan
- **Dilarang** menulis logika (login, fetch data, state management, dsb.) langsung di dalam file halaman (`page.jsx` / `page.tsx`).
- Setiap halaman yang membutuhkan hooks **wajib** membuat subfolder `hooks/` di dalam folder halaman tersebut.
- File hook diberi nama sesuai fungsinya, misal `useLogin.js`, `useHomeData.js`, dsb.
- Halaman hanya boleh **memanggil** hook, bukan mengandung logikanya.
- Prinsip ini berlaku untuk **semua jenis hooks** — autentikasi, fetching data, form handling, dsb. — bukan hanya login.

### Struktur Folder
```
app/
├── home/
│   ├── page.jsx              ← hanya memanggil hook
│   └── hooks/
│       └── useHomeData.js    ← logika fetch data halaman home
│
├── login/
│   ├── page.jsx              ← hanya memanggil hook
│   └── hooks/
│       └── useLogin.js       ← logika autentikasi login
│
├── dashboard/
│   ├── page.jsx
│   └── hooks/
│       ├── useDashboardStats.js
│       └── useUserSession.js
│
└── profile/
    ├── page.jsx
    └── hooks/
        └── useProfile.js
```

### Contoh BENAR ✅
```js
// app/login/hooks/useLogin.js
import { useState } from 'react';
import { loginUser } from '@/services/authService';
import { useRouter } from 'next/navigation';

export function useLogin() {
  const router = useRouter();
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  const login = async (email, password) => {
    setLoading(true);
    try {
      await loginUser({ email, password });
      router.push('/dashboard');
    } catch (err) {
      setError('Email atau password salah.');
    } finally {
      setLoading(false);
    }
  };

  return { login, loading, error };
}
```

```jsx
// app/login/page.jsx
import { useLogin } from './hooks/useLogin';

export default function LoginPage() {
  const { login, loading, error } = useLogin();

  return (
    <form onSubmit={(e) => { e.preventDefault(); login(email, password); }}>
      {error && <p>{error}</p>}
      <button disabled={loading}>Login</button>
    </form>
  );
}
```

```js
// app/home/hooks/useHomeData.js
import { useState, useEffect } from 'react';
import { getHomeContent } from '@/services/homeService';

export function useHomeData() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    getHomeContent().then(setData).finally(() => setLoading(false));
  }, []);

  return { data, loading };
}
```

```jsx
// app/home/page.jsx
import { useHomeData } from './hooks/useHomeData';

export default function HomePage() {
  const { data, loading } = useHomeData();

  if (loading) return <p>Loading...</p>;
  return <div>{data?.title}</div>;
}
```

### Contoh SALAH ❌
```jsx
// app/login/page.jsx — JANGAN lakukan ini
export default function LoginPage() {
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

  // ❌ logika langsung di dalam page
  const handleLogin = async () => {
    setLoading(true);
    const res = await fetch('/api/login', { method: 'POST' });
    // ...
  };
}
```

---

## 4. 🛠️ Wajib Membuat File Helper

### Aturan
- Semua fungsi utilitas/pembantu (format tanggal, jam, mata uang, teks, dsb.) **wajib** diletakkan di folder `helpers/` atau `utils/`.
- **Dilarang** menulis logika formatting secara inline di dalam JSX atau halaman.
- Helper harus bersifat **pure function**, reusable, dan mudah di-test.

### Struktur Folder
```
helpers/
├── dateHelper.ts       ← format tanggal & jam
├── currencyHelper.ts   ← format mata uang
├── stringHelper.ts     ← manipulasi teks
└── numberHelper.ts     ← format angka
```

### Contoh Isi Helper ✅

```ts
// helpers/dateHelper.ts
export const formatDate = (date: Date | string): string => {
  return new Intl.DateTimeFormat('id-ID', {
    day: '2-digit', month: 'long', year: 'numeric',
  }).format(new Date(date));
};

export const formatTime = (date: Date | string): string => {
  return new Intl.DateTimeFormat('id-ID', {
    hour: '2-digit', minute: '2-digit',
  }).format(new Date(date));
};

export const getCurrentYear = (): number => new Date().getFullYear();
```

```ts
// helpers/currencyHelper.ts
export const formatRupiah = (amount: number): string => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency', currency: 'IDR', minimumFractionDigits: 0,
  }).format(amount);
};
```

```ts
// helpers/stringHelper.ts
export const truncateText = (text: string, maxLength: number): string => {
  return text.length > maxLength ? `${text.slice(0, maxLength)}...` : text;
};

export const capitalize = (text: string): string => {
  return text.charAt(0).toUpperCase() + text.slice(1).toLowerCase();
};
```

### Contoh Penggunaan di Halaman ✅
```tsx
// pages/products.tsx
import { formatRupiah } from '@/helpers/currencyHelper';
import { formatDate } from '@/helpers/dateHelper';

export default function ProductsPage() {
  return (
    <p>{formatRupiah(150000)}</p>       // Rp 150.000
    <p>{formatDate('2024-01-15')}</p>   // 15 Januari 2024
  );
}
```

### Contoh SALAH ❌
```tsx
// JANGAN tulis formatting inline seperti ini
<p>{`Rp ${product.price.toLocaleString()}`}</p>
<p>{new Date(order.date).toLocaleDateString()}</p>
```

---

## ✅ Ringkasan Checklist

| Rule | Wajib | Dilarang |
|------|-------|---------|
| Komponen UI | Dibuat di `components/` | Inline di halaman |
| API Call | Melalui `services/` + `lib/api.ts` + `.env` | Hardcode di halaman |
| Logika Halaman | Di `[halaman]/hooks/useXxx.js` | Inline di `page.jsx` |
| Fungsi Utilitas | Di `helpers/` atau `utils/` | Inline di JSX |

---

> **Catatan:** Rules ini berlaku untuk seluruh file dalam project. Jika ada kebutuhan pengecualian, harus didiskusikan terlebih dahulu dengan developer sebelum implementasi.
