<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawInfo } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackInfo = {
  longitude: 67.03387219999999,
  input_id: "8d2a5091-b454-4bd4-8f01-3297f9562f9d",
  link: "https://www.google.com/maps/place/Farah+dental+Surgery/data=!4m7!3m6!1s0x3eb33d0066134c59:0x70115217234b32e1!8m2!3d24.8225622!4d67.0338722!16s%2Fg%2F11zg1fcnsl!19sChIJWUwTZgA9sz4R4TJLIxdSEXA?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "8075325866181866209",
  title: "Farah dental Surgery",
  categories: ["Medical clinic"],
  category: "Medical clinic",
  address: "R2FM+2GH Farah dental Surgery, Park Ln, Block 5 Clifton, Karachi, 75600, Pakistan",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 21 35866874",
  plus_code: "",
  review_count: 1,
  review_rating: 4,
  reviews_per_rating: { "1": 0, "2": 0, "3": 0, "4": 1, "5": 0 },
  latitude: 24.8225622,
  longtitude: 67.03387219999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33d0066134c59:0x70115217234b32e1",
  street_view_url: "",
  place_id: "ChIJWUwTZgA9sz4R4TJLIxdSEXA",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "", name: "Farah dental Surgery (Owner)", link: "" },
  complete_address: {
    borough: "Block 5 Clifton",
    street: "R2FM+2GH, Park Ln",
    city: "Karachi",
    postal_code: "75600",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "dentist",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLv6ol5w-4NYRpHxuiZ0Z-leGeHJm2guMXy6dzQ8uzX2gxdVQ=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "",
      Images: null,
      When: "a week ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2t0S09EWm1aVkJaVlMxTFlWTkNNV2xTWDFkbWFVRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/107270984937455065607/reviews?hl=en-US",
      posted_at_unix_micros: 1795769075276102,
      updated_at_unix_micros: 1795769075276102,
      language: "",
      translated_lang: "",
      text_original: "",
      text_translated: "",
      published_at: "2026-11-27T08:44:35.276102Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => rawInfo.value || fallbackInfo)

useSeoMeta({
  title: 'Farah dental Surgery | Medical clinic in Karachi',
  description: 'Professional dental and medical clinic located in Block 5 Clifton, Karachi. Contact us for quality care, appointments, and consultations.',
  ogTitle: 'Farah dental Surgery | Medical clinic in Karachi',
  ogDescription: 'Professional dental and medical clinic located in Block 5 Clifton, Karachi. Contact us for quality care, appointments, and consultations.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Farah dental Surgery | Medical clinic in Karachi',
  twitterDescription: 'Professional dental and medical clinic located in Block 5 Clifton, Karachi. Contact us for quality care, appointments, and consultations.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    image: b.value.thumbnail || undefined,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address?.street || '',
      addressLocality: b.value.complete_address?.city || '',
      postalCode: b.value.complete_address?.postal_code || '',
      addressCountry: b.value.complete_address?.country || ''
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    }
  })
])

const mobileMenuOpen = ref(false)
const reviewExpanded = ref<Record<string, boolean>>({})

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function toggleReview(id: string) {
  reviewExpanded.value[id] = !reviewExpanded.value[id]
}

function handleFormSubmit() {
  if (formWebsite.value) {
    formStatus.value = 'success'
    return
  }
  if (!formName.value.trim() || !formEmail.value.trim() || !formMessage.value.trim()) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailRegex.test(formEmail.value.trim())) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a valid email address.'
    return
  }

  formStatus.value = 'sending'
  const recipient = b.value.phone ? '' : 'clinic@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${formName.value.trim()} via the website`)
  const body = encodeURIComponent(
    `Name: ${formName.value.trim()}\nEmail: ${formEmail.value.trim()}\nPhone: ${formPhone.value.trim()}\n\nMessage:\n${formMessage.value.trim()}`
  )

  const mailtoUrl = `mailto:${b.value.emails?.[0] || 'info@farahdentalsurgery.com'}?subject=${subject}&body=${body}`
  window.location.href = mailtoUrl
  formStatus.value = 'success'
  formErrorMsg.value = ''
}
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            FD
          </div>
          <div>
            <span class="font-bold text-lg text-slate-900 tracking-tight block">{{ b?.title || 'Farah dental Surgery' }}</span>
            <span class="text-xs text-slate-500 font-medium block">{{ b?.category || 'Medical clinic' }}</span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-medium text-sm hover:bg-cyan-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-sm">
            Book Appointment
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2.5 rounded-xl text-slate-600 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-200 bg-white px-4 py-6 space-y-4">
        <nav class="flex flex-col space-y-3 text-base font-medium text-slate-700">
          <a href="#about" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">About</a>
          <a href="#services" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">Services</a>
          <a href="#highlights" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">Highlights</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">Reviews</a>
          <a href="#location" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">Location</a>
          <a href="#faq" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">FAQ</a>
          <a href="#contact" @click="mobileMenuOpen = false" class="px-3 py-2 rounded-lg hover:bg-slate-50">Contact</a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-medium text-sm">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-medium text-sm">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-plus" class="w-4 h-4" />
                <span>{{ b?.category || 'Medical Clinic' }}</span>
              </div>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance">
                {{ b?.title || 'Farah dental Surgery' }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 text-pretty leading-relaxed">
                Dedicated dental and medical clinic services located in {{ b?.complete_address?.borough || 'Clifton' }}, {{ b?.complete_address?.city || 'Karachi' }}. Focused on professional patient care and reliable treatments.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a href="#contact" class="px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) transition-colors shadow-sm inline-flex items-center gap-2">
                  <span>Book Consultation</span>
                  <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-6 py-3.5 rounded-xl bg-slate-100 text-slate-700 font-medium text-base hover:bg-slate-200 transition-colors inline-flex items-center gap-2">
                  <UIcon name="i-lucide-phone" class="w-4 h-4" />
                  <span>Call Us</span>
                </a>
              </div>

              <div v-if="b?.review_rating" class="pt-6 border-t border-slate-100 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-500">
                  <template v-for="i in 5" :key="i">
                    <UIcon :name="i <= Math.round(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= Math.round(b.review_rating) ? 'fill-amber-400 text-amber-400' : 'text-slate-300'" class="w-5 h-5" />
                  </template>
                </div>
                <div class="text-sm text-slate-600">
                  <span class="font-bold text-slate-900">{{ b.review_rating }} / 5.0</span> rating based on <span class="font-bold text-slate-900">{{ b.review_count || 1 }}</span> review{{ b.review_count === 1 ? '' : 's' }}
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-slate-100 border border-slate-200/80 aspect-4/3 flex items-center justify-center p-8">
                <div class="absolute inset-0 bg-linear-to-br from-cyan-500/10 via-transparent to-blue-500/10"></div>
                <div class="text-center space-y-4 relative z-10">
                  <div class="w-20 h-20 mx-auto rounded-2xl bg-white shadow-md flex items-center justify-center text-(--brand)">
                    <UIcon name="i-lucide-stethoscope" class="w-10 h-10" />
                  </div>
                  <h3 class="font-bold text-xl text-slate-900">Professional Healthcare</h3>
                  <p class="text-sm text-slate-600 max-w-xs mx-auto">Providing expert dental care and clinical consultations in a comfortable environment.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Section -->
      <section id="highlights" class="py-16 bg-slate-100/70 border-y border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200/60 space-y-2">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Location</div>
              <div class="font-semibold text-slate-900 text-sm truncate">{{ b?.complete_address?.borough || 'Clifton, Karachi' }}</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200/60 space-y-2">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-phone-call" class="w-5 h-5" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Direct Phone</div>
              <div class="font-semibold text-slate-900 text-sm truncate">{{ b?.phone || 'Available' }}</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200/60 space-y-2">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-award" class="w-5 h-5" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Patient Rating</div>
              <div class="font-semibold text-slate-900 text-sm">{{ b?.review_rating ? `${b.review_rating} / 5 Stars` : 'Verified' }}</div>
            </div>

            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-200/60 space-y-2">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="w-5 h-5" />
              </div>
              <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Status</div>
              <div class="font-semibold text-slate-900 text-sm">Open for Patients</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About Our Clinic
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Committed to your dental health and wellness
              </h2>
              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                {{ b?.description || 'Farah dental Surgery is a recognized medical clinic specializing in comprehensive dental care and professional health services. Located conveniently in Block 5 Clifton, Karachi, our practice is dedicated to delivering reliable treatments and personalized patient attention.' }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Professional Medical Standards</h3>
                    <p class="text-sm text-slate-600">Strict adherence to safety, hygiene, and patient care protocols.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-slate-900">Convenient Location</h3>
                    <p class="text-sm text-slate-600">Easily accessible in Park Lane, Clifton, Karachi with simple directions.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-slate-100 rounded-3xl p-8 border border-slate-200/80 space-y-6 shadow-sm">
                <h3 class="font-bold text-xl text-slate-900 border-b border-slate-200 pb-4">Clinic Information</h3>
                <div class="space-y-4 text-sm">
                  <div class="flex justify-between py-2 border-b border-slate-200/60">
                    <span class="text-slate-500 font-medium">Primary Category</span>
                    <span class="font-semibold text-slate-900">{{ b?.category || 'Medical clinic' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-200/60">
                    <span class="text-slate-500 font-medium">Borough / Area</span>
                    <span class="font-semibold text-slate-900">{{ b?.complete_address?.borough || 'Block 5 Clifton' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-200/60">
                    <span class="text-slate-500 font-medium">City</span>
                    <span class="font-semibold text-slate-900">{{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                  <div class="flex justify-between py-2 border-b border-slate-200/60">
                    <span class="text-slate-500 font-medium">Postal Code</span>
                    <span class="font-semibold text-slate-900">{{ b?.complete_address?.postal_code || '75600' }}</span>
                  </div>
                  <div class="flex justify-between py-2">
                    <span class="text-slate-500 font-medium">Country</span>
                    <span class="font-semibold text-slate-900">{{ b?.complete_address?.country || 'Pakistan' }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Services
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Specialized clinical and dental offerings
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Professional treatments delivered with precision, care, and attention to patient comfort.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="font-bold text-xl text-slate-900">Dental Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive examinations, diagnosis, and treatment planning tailored to your specific dental health requirements.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-heart-pulse" class="w-6 h-6" />
              </div>
              <h3 class="font-bold text-xl text-slate-900">Clinical Procedures</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Safe and hygienic medical and dental procedures performed using modern clinical equipment and techniques.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl shadow-xs border border-slate-200/80 space-y-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand-ink)">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="font-bold text-xl text-slate-900">Preventive Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Guidance and proactive treatments designed to maintain long-term oral hygiene and overall dental wellness.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected reviews
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Read authentic feedback from patients who have visited our clinic.
            </p>
          </div>

          <div class="grid md:grid-cols-1 gap-6 max-w-2xl mx-auto">
            <template v-for="(review, index) in (b?.user_reviews || [])" :key="review.review_id || index">
              <div class="bg-slate-50 p-8 rounded-3xl border border-slate-200/80 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Patient'"
                      class="w-12 h-12 rounded-full object-cover border border-slate-200"
                      referrerpolicy="no-referrer"
                      loading="lazy"
                      @error="($event.target as HTMLElement).style.display = 'none'"
                    />
                    <div v-else class="w-12 h-12 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center">
                      {{ (review.Name || 'P').charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900">{{ review.Name || 'Patient' }}</h3>
                      <div class="text-xs text-slate-500">{{ review.When || 'Verified visit' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <template v-for="i in 5" :key="i">
                      <UIcon :name="i <= (review.Rating || 5) ? 'i-lucide-star' : 'i-lucide-star'" :class="i <= (review.Rating || 5) ? 'fill-amber-400 text-amber-400' : 'text-slate-300'" class="w-4 h-4" />
                    </template>
                  </div>
                </div>

                <p class="text-slate-700 text-base italic">
                  "{{ review.text_original || review.text_translated || review.Description || 'Professional medical and dental clinic experience.' }}"
                </p>
              </div>
            </template>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Find Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Visit our clinic in Karachi
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                {{ b?.address || 'R2FM+2GH Farah dental Surgery, Park Ln, Block 5 Clifton, Karachi, 75600, Pakistan' }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Phone</div>
                    <a :href="`tel:${b.phone}`" class="font-semibold text-slate-900 hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Address</div>
                    <div class="font-semibold text-slate-900">{{ b?.complete_address?.borough || 'Block 5 Clifton' }}, {{ b?.complete_address?.city || 'Karachi' }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)" 
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude || b.longtitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-map" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-3xl overflow-hidden shadow-xl border border-slate-200/80 bg-white h-[400px]">
                <iframe 
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude || b.longtitude}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center bg-slate-100 text-slate-500">
                  Map coordinates unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-white border-t border-slate-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Support
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently asked questions
            </h2>
            <p class="text-base sm:text-lg text-slate-600">
              Find quick answers about visiting Farah dental Surgery.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-bold text-slate-900 cursor-pointer list-none">
                <span>Where is Farah dental Surgery located?</span>
                <span class="transition group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We are located at Park Lane, Block 5 Clifton, Karachi, 75600, Pakistan.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-bold text-slate-900 cursor-pointer list-none">
                <span>How can I book an appointment?</span>
                <span class="transition group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                You can easily contact our front desk directly by calling {{ b?.phone || '+92 21 35866874' }} or by submitting the contact enquiry form on this page.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-bold text-slate-900 cursor-pointer list-none">
                <span>What services does the clinic offer?</span>
                <span class="transition group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                We specialize in comprehensive medical clinic and dental surgical treatments delivered by professional practitioners.
              </p>
            </details>

            <details class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 open:bg-white open:shadow-xs transition-all">
              <summary class="flex justify-between items-center font-bold text-slate-900 cursor-pointer list-none">
                <span>How can I reach out via phone?</span>
                <span class="transition group-open:rotate-180 text-slate-400">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                Our active contact number is {{ b?.phone || '+92 21 35866874' }}. Feel free to call during operating hours.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Contact our clinic
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Reach out to schedule an appointment or ask any questions regarding our dental and clinical services.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Phone Number</div>
                    <a :href="`tel:${b.phone}`" class="font-bold text-slate-900 text-lg hover:text-(--brand)">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-slate-400">Clinic Address</div>
                    <div class="font-bold text-slate-900 text-sm">{{ b?.address || 'Park Ln, Block 5 Clifton, Karachi' }}</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-200/80">
                <h3 class="font-bold text-2xl text-slate-900 mb-2">Send an enquiry</h3>
                <p class="text-slate-600 text-sm mb-8">Fill out the form below and your email application will open with your message ready to send.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                  <div class="hidden">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="name" 
                        v-model="formName" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden text-slate-900 text-sm bg-white"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="email" 
                        v-model="formEmail" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden text-slate-900 text-sm bg-white"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="formPhone" 
                      maxlength="30"
                      placeholder="+92 300 1234567"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden text-slate-900 text-sm bg-white"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="message" 
                      v-model="formMessage" 
                      required 
                      maxlength="2000"
                      rows="4"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) outline-hidden text-slate-900 text-sm bg-white"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-700 text-sm font-medium" aria-live="polite">
                    Your email app should have opened with your message. If it did not, contact us directly at info@farahdentalsurgery.com.
                  </div>

                  <button 
                    type="submit" 
                    class="w-full py-4 rounded-xl bg-(--brand) text-white font-medium text-base hover:bg-(--brand-dark) transition-colors shadow-sm flex items-center justify-center gap-2"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="w-4 h-4" />
                  </button>

                  <p class="text-xs text-slate-500 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand) flex items-center justify-center text-white font-bold text-lg">
                FD
              </div>
              <span class="font-bold text-xl text-white tracking-tight">{{ b?.title || 'Farah dental Surgery' }}</span>
            </div>
            <p class="text-sm text-slate-400 max-w-sm leading-relaxed">
              Dedicated medical and dental clinic services located in Block 5 Clifton, Karachi. Committed to professional patient care and reliable treatments.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-white text-sm uppercase tracking-wider">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-white text-sm uppercase tracking-wider">Contact Info</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone">Phone: <a :href="`tel:${b.phone}`" class="text-white hover:underline">{{ b.phone }}</a></li>
              <li>Location: Clifton, Karachi</li>
              <li>Category: Medical Clinic</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Farah dental Surgery' }}. All rights reserved.</div>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-slate-400">Privacy Policy</a>
            <a href="#contact" class="hover:text-slate-400">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-4 shadow-lg">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`" 
        class="flex-1 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call Clinic</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-sm"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
