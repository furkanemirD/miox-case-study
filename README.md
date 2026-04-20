# Hasar Takip — Mülakat Case Study (MIOX)

Sigorta hasar sürecini **özet kart + dikey timeline** ile sunan, **Registry Pattern** ile adım bileşenlerini ölçeklenebilir şekilde yöneten modern bir Next.js uygulamasıdır. Üst bölümde **3 saniye kuralı** (hasar numarası, durum, tahmini bitiş) öne çıkarılır.

## Kullanılan teknolojiler

| Alan | Teknoloji |
|------|-----------|
| Framework | **Next.js 16** (App Router, React Server / Client Components) |
| Dil | **TypeScript** |
| Client state | **Zustand** |
| Sunucu / async state (altyapı) | **TanStack React Query** (`QueryClientProvider` — API entegrasyonu için hazır) |
| Stil | **Tailwind CSS v4** |
| UI kit | **shadcn/ui** (Base UI tabanlı bileşenler: Card, Button, Popover, Progress) |
| Doğrulama | **Zod** — JSON / claim payload için runtime şema |
| Animasyon | **Framer Motion** |
| İkonlar | **Lucide React** |

## Mimari kararlar

### Registry Pattern (`src/lib/registry.tsx`)

`processDetails` içindeki her adım `title` alanı ile **discriminated union** olarak modellenir. UI tarafında `title → render fonksiyonu` eşlemesi **registry** içinde tutulur.

**Neden?**

- **Open/Closed:** Yeni bir adım tipi (ör. `Subrogation`) eklendiğinde mevcut `switch` zincirlerini şişirmek yerine yalnızca yeni bir bileşen + registry girişi eklersiniz; mevcut kodu bozmazsınız.
- **Ölçeklenebilirlik:** Onlarca farklı adım tipi olduğunda tek merkezden haritalama, test ve dokümantasyon kolaylaşır.
- **Okunabilirlik:** `StepRenderer` timeline kabuğunu üstlenir; iş alanı bileşenleri `src/components/claims/` altında modüler kalır.

### Zod ile runtime doğrulama (`src/lib/validation.ts`)

TypeScript yalnızca **derleme zamanı** güvencesi verir. Harici API veya PDF’ten gelen JSON için **`claimSchema`** ile **parse / safeParse** kullanılıyor; store başlangıcı (`getInitialClaim`) ve `setClaim` / `completeStepById` sonrası güncellemeler şemadan geçirilir.

### Hata yönetimi

- **`ClaimErrorBoundary`:** Dashboard ağacındaki beklenmeyen render hatalarında kullanıcıya kart tabanlı fallback ve “Tekrar dene” sunar.
- **`src/app/error.tsx`:** Next.js App Router seviyesinde yakalanan hatalar için genel hata ekranı ve `reset()` desteği.

## Çalıştırma

```bash
npm install
npm run dev
```

Üretim derlemesi:

```bash
npm run build
npm start
```

## Gelecek geliştirmeler (vakit olsaydı)

- **Gerçek OpenAI / LLM API:** “AI ile Açıkla” ve yüzen asistan için streaming yanıtlar, rate limit ve içerik politikası.
- **Unit & entegrasyon testleri:** **Jest** + React Testing Library ile registry ve Zod şeması; kritik store aksiyonları.
- **E2E:** Playwright ile timeline ve belge yükleme akışı.
- **PWA:** offline özet ve push bildirimi (adım tamamlandığında).
- **React Query ile API:** hasar detayını `useQuery`, mutasyonları `useMutation` + optimistic update.
- **Erişilebilirlik:** odak tuzakları, reduced-motion tercihi, daha zengin `aria-live` bölgeleri.

## Son kontrol listesi

- [x] **Responsive:** Özet kartlar mobilde `sm:grid-cols-3`, masaüstünde `lg:sticky` yan sütun; timeline `min-w-0` ile taşma önlendi; hasar numarası `break-all`.
- [x] **“AI ile Açıkla”:** Popover tetikleyici her adımda çalışır; içerik `max-w-[min(100vw-2rem,28rem)]` ile dar ekranda taşmaz (`side="bottom"` / `align="end"`).
- [x] **3 saniye kuralı:** Üstte üç Card — hasar no, mevcut durum, tahmini bitiş — önce görünür; timeline altta.

---

**Not:** Bu depo mülakat / case study amaçlıdır; üretim ortamı için kimlik doğrulama, loglama ve gerçek API sözleşmeleri eklenmelidir.
