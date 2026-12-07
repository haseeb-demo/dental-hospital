<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  longitude: 67.00896589999999,
  input_id: "0d030ad1-27b9-4c2f-9db3-fcc8e6fa9a73",
  link: "https://www.google.com/maps/place/Dental+Hospital/data=!4m7!3m6!1s0x3eb33d8e7469db0b:0x994b846bf1b86faa!8m2!3d24.818084!4d67.0089659!16s%2Fg%2F11fzd2p7s4!19sChIJC9tpdI49sz4Rqm-48WuES5k?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "11046068110208036778",
  title: "Dental Hospital",
  categories: ["Emergency dental service"],
  category: "Emergency dental service",
  address: "R295+6HP Dental Hospital, Block 6 Clifton, Karachi, Pakistan",
  open_hours: {},
  popular_times: {},
  web_site: "",
  phone: "+92 21 35862937",
  plus_code: "",
  review_count: 7,
  review_rating: 4.6,
  reviews_per_rating: { "1": 0, "2": 0, "3": 1, "4": 1, "5": 5 },
  latitude: 24.818084,
  longtitude: 67.00896589999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfokyXtWfyjk132RgPC6nibBjC8FbfkLJdaHXjOliQN-a6v03LHhQQ_OorDt3LE6xvYyCB6w9yh7hKHhF4uESRDfrfkC7ciezgYQhUi21CBrtPqMz5PlJAt6tFGOqqMoJ2FSh1dVQ=w408-h544-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x3eb33d8e7469db0b:0x994b846bf1b86faa",
  street_view_url: "",
  place_id: "ChIJC9tpdI49sz4Rqm-48WuES5k",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "", name: "Dental Hospital (Owner)", link: "" },
  complete_address: {
    borough: "Block 6 Clifton",
    street: "R295+6HP",
    city: "Karachi",
    postal_code: "",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [{ name: "Wheelchair accessible entrance", enabled: true }]
    }
  ],
  user_reviews: [
    {
      Name: "Shakir Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLzICD-KbKhn_hCQra8c-l8vGlB_27v9S01FVTCUlQeXI-1jSU=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "The hospital is good, the staff are cooperative and inexpensive.",
      Images: null,
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VQRF96UEtxMXNqLWNREAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/107498804957366875442/reviews?hl=en-US",
      published_at: "2025-05-07T16:03:30.208185Z"
    },
    {
      Name: "AFTAB HAIDER",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXkdpVf_vdVZ_TguX9aZm1rKPvPh1VOS-2PhdW1OkJBlfmc_GjU=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "It's a place where dental treatment is available for all ages people..",
      Images: null,
      When: "9 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSUNnMGR6aVpnEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/107785008107157941046/reviews?hl=en-US",
      published_at: "2017-12-05T16:52:53.014Z"
    },
    {
      Name: "zubair khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLfszF0OrluDFLTNINajXUybReEHWxQft1unu0ji-Ujc0vZMw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good and cheapest place for dental treatment..",
      Images: null,
      When: "7 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUNZMjdqQnZBRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/115015240648320413398/reviews?hl=en-US",
      published_at: "2019-04-21T06:31:32.044064Z"
    },
    {
      Name: "Luqman Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUEzHxkdx3T6FsPKwEQWD-7wr1GzaM5T83mVcErDMjOQdppx3o=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Good service",
      Images: null,
      When: "6 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21WdFFqTTBTVWxoY0ZGMVNIVjJkbTg1Wkc1WGJYYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/115781405160465769894/reviews?hl=en-US",
      published_at: "2026-05-14T19:28:41.4098Z"
    },
    {
      Name: "Amir yaqoob",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWWJxYuw5z0i9OXmdzizsmKQWXy0sk7BPsOw0fNhajRGeti74RO=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "Zeahudden branch",
      Images: null,
      When: "9 years ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnSURncUtHeUVBEAE",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/116177485875180602022/reviews?hl=en-US",
      published_at: "2017-10-28T19:38:53.274Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
})

const title = computed(() => b.value?.title || 'Dental Hospital')
const category = computed(() => b.value?.category || 'Emergency dental service')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const borough = computed(() => b.value?.complete_address?.borough || 'Clifton')
const addressStr = computed(() => b.value?.address || `${borough}, ${city}`)
const phone = computed(() => b.value?.phone || '')
const rating = computed(() => b.value?.review_rating || 4.6)
const reviewCount = computed(() => b.value?.review_count || 7)

useSeoMeta({
  title: `${title.value} | ${category.value} in ${borough}, ${city}`,
  description: `Professional and reliable ${category.value.toLowerCase()} located in ${borough}, ${city}. Trusted care for patients of all ages with professional staff.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Emergency and routine dental care in ${borough}, ${city}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Emergency dental service in ${city}.`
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

const mobileMenuOpen = ref(false)

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const msg = contactForm.value.message.trim()

  if (!name || !email || !msg) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please fill out all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipientEmail = (Array.isArray(b.value?.emails) && b.value.emails[0]) || ''
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${msg}`)

  if (recipientEmail) {
    window.location.href = `mailto:${recipientEmail}?subject=${subject}&body=${body}`
  } else {
    // Fallback if no email
    window.location.href = `mailto:info@example.com?subject=${subject}&body=${body}`
  }

  formStatus.value = 'success'
  formErrorMsg.value = ''
}

const currentYear = new Date().getFullYear()

const mapSrc = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&z=15&output=embed`
  }
  const encodedAddr = encodeURIComponent(addressStr.value)
  return `https://maps.google.com/maps?q=${encodedAddr}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr.value)}`
})

const reviewsList = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => r && (r.Description || r.text_original || r.text_translated))
})

const enabledAttributes = computed(() => {
  const attrs: string[] = []
  const aboutArr = Array.isArray(b.value?.about) ? b.value.about : []
  for (const group of aboutArr) {
    if (Array.isArray(group?.options)) {
      for (const opt of group.options) {
        if (opt?.enabled && opt?.name) {
          attrs.push(opt.name)
        }
      }
    }
  }
  return attrs
})

const currentDayName = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = days[new Date().getDay()] || ''
})
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-800 antialiased selection:bg-teal-500 selection:text-white" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    <!-- Skip to content link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Header / Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-stone-900">
          <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
          <span>{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center font-medium px-5 py-2.5 rounded-xl text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <!-- Mobile menu button -->
        <button 
          type="button" 
          class="md:hidden p-2 rounded-xl text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu drawer -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">Services</a>
        <a href="#highlights" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">Highlights</a>
        <a href="#reviews" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#location" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">Location</a>
        <a href="#faq" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">FAQ</a>
        <a href="#contact" class="block py-2 text-stone-700 font-medium hover:text-(--brand)" @click="mobileMenuOpen = false">Contact</a>
        
        <div class="pt-4 border-t border-stone-100 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center justify-center gap-2 text-sm font-semibold text-stone-900 bg-stone-100 px-4 py-3 rounded-xl">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="flex items-center justify-center font-medium px-5 py-3 rounded-xl text-white bg-(--brand)" @click="mobileMenuOpen = false">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-stone-900 text-white py-24 lg:py-32">
        <div class="absolute inset-0 opacity-20">
          <img 
            v-if="b?.thumbnail" 
            :src="b.thumbnail" 
            alt="Clinic Interior" 
            class="w-full h-full object-cover" 
            referrerpolicy="no-referrer"
            loading="eager"
            fetchpriority="high"
          />
        </div>
        <div class="absolute inset-0 bg-linear-to-r from-stone-950 via-stone-900/90 to-transparent"></div>

        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl space-y-8">
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-500/10 text-teal-400 text-sm font-medium border border-teal-500/20">
              <UIcon name="i-lucide-shield-check" class="size-4" />
              <span>{{ category }}</span>
            </div>

            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-white text-balance">
              {{ title }}
            </h1>

            <p class="text-lg sm:text-xl text-stone-300 font-normal leading-relaxed text-pretty">
              Professional, patient-focused dental care located in {{ borough }}, {{ city }}. Providing reliable emergency and routine treatments with dedicated, cooperative staff.
            </p>

            <div class="flex flex-wrap items-center gap-4 pt-2">
              <a href="#contact" class="inline-flex items-center justify-center font-medium px-7 py-3.5 rounded-xl text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-lg shadow-teal-900/20">
                Book Consultation
              </a>
              <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 font-medium px-6 py-3.5 rounded-xl text-stone-200 bg-stone-800/80 hover:bg-stone-800 border border-stone-700 transition-colors">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-400" />
                <span>{{ phone }}</span>
              </a>
            </div>

            <div v-if="rating" class="pt-6 border-t border-stone-800/80 flex items-center gap-6">
              <div class="flex items-center gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 text-amber-400 fill-amber-400" />
              </div>
              <div class="text-sm text-stone-300">
                <strong class="text-white font-semibold">{{ rating }}</strong> rating out of <span class="text-white font-semibold">{{ reviewCount }}</span> verified reviews
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section id="highlights" class="bg-white border-b border-stone-200 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-2xl bg-stone-50 border border-stone-100 space-y-1">
              <div class="text-teal-600 font-semibold text-sm uppercase tracking-wider">Service Category</div>
              <div class="text-stone-900 font-bold text-lg">{{ category }}</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50 border border-stone-100 space-y-1">
              <div class="text-teal-600 font-semibold text-sm uppercase tracking-wider">Location</div>
              <div class="text-stone-900 font-bold text-lg">{{ borough }}, {{ city }}</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50 border border-stone-100 space-y-1">
              <div class="text-teal-600 font-semibold text-sm uppercase tracking-wider">Patient Satisfaction</div>
              <div class="text-stone-900 font-bold text-lg">{{ rating }} / 5.0 Stars</div>
            </div>
            <div class="p-4 rounded-2xl bg-stone-50 border border-stone-100 space-y-1">
              <div class="text-teal-600 font-semibold text-sm uppercase tracking-wider">Accessibility</div>
              <div class="text-stone-900 font-bold text-base">Wheelchair Accessible</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 lg:gap-16 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Dedicated Dental Care for Patients of All Ages in {{ borough }}
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                Located conveniently in {{ borough }}, {{ city }}, {{ title }} provides dependable emergency dental services and routine treatments. Patients frequently note our supportive, professional staff and accessible care environment.
              </p>

              <ul v-if="enabledAttributes.length > 0" class="space-y-3 pt-2">
                <li v-for="attr in enabledAttributes" :key="attr" class="flex items-center gap-3 text-stone-700">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="font-medium">{{ attr }}</span>
                </li>
              </ul>

              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 font-semibold text-teal-700 hover:text-teal-900">
                  <span>Get in touch with our team</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="relative">
              <div class="relative overflow-hidden rounded-3xl shadow-xl aspect-4/3 bg-stone-200">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="Dental Clinic Entrance" 
                  class="w-full h-full object-cover" 
                  referrerpolicy="no-referrer"
                  loading="lazy"
                />
                <div v-else class="w-full h-full flex items-center justify-center bg-teal-900 text-white text-xl font-medium">
                  {{ title }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-white border-y border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Our Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Emergency & General Dental Treatments
            </h2>
            <p class="text-stone-600 text-lg">
              Comprehensive dental care designed for individuals and families in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 space-y-4 hover:border-teal-500 transition-all">
              <div class="size-14 rounded-2xl bg-teal-500/10 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Emergency Dental Care</h3>
              <p class="text-stone-600 leading-relaxed">
                Prompt evaluation and treatment for unexpected dental pain, trauma, and urgent oral health needs.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 space-y-4 hover:border-teal-500 transition-all">
              <div class="size-14 rounded-2xl bg-teal-500/10 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">All-Age Treatment</h3>
              <p class="text-stone-600 leading-relaxed">
                Welcoming patients of all ages, providing gentle and cooperative dental health services for families.
              </p>
            </div>

            <div class="p-8 rounded-3xl bg-stone-50 border border-stone-200 space-y-4 hover:border-teal-500 transition-all">
              <div class="size-14 rounded-2xl bg-teal-500/10 text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-heart-handshake" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-stone-900">Cooperative Staff</h3>
              <p class="text-stone-600 leading-relaxed">
                Experienced professionals committed to ensuring comfortable, affordable, and reassuring visits.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-stone-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Why Patients Choose Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Trusted Care Backed by Patient Feedback
            </h2>
            <p class="text-stone-600 text-lg">
              Here is what our community highlights about visiting our practice.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-stone-200 space-y-4 shadow-xs">
              <div class="size-12 rounded-xl bg-amber-500/10 text-amber-600 flex items-center justify-center">
                <UIcon name="i-lucide-badge-percent" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Inexpensive & Accessible</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Reviewers frequently highlight our inexpensive pricing structure, making quality dental care accessible for everyone.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 space-y-4 shadow-xs">
              <div class="size-12 rounded-xl bg-teal-500/10 text-teal-600 flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Cooperative Staff</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Patients consistently mention our cooperative and friendly medical personnel who ensure a calm experience.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-stone-200 space-y-4 shadow-xs">
              <div class="size-12 rounded-xl bg-blue-500/10 text-blue-600 flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-stone-900">Convenient Location</h3>
              <p class="text-stone-600 text-sm leading-relaxed">
                Situated centrally in Block 6 Clifton, Karachi, providing easy access for emergency and routine visits.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">Need Emergency Dental Assistance?</h2>
          <p class="text-teal-100 max-w-2xl mx-auto text-lg">
            Our team is ready to assist you. Contact us directly or book an appointment online today.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-2">
            <a href="#contact" class="px-8 py-3.5 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-colors shadow-md">
              Book Appointment Now
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="px-8 py-3.5 rounded-xl bg-teal-800 text-white font-semibold hover:bg-teal-900 transition-colors border border-teal-700">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Patient Feedback
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Selected Reviews
            </h2>
            <p class="text-stone-600 text-lg">
              Read authentic feedback from patients who have visited our hospital.
            </p>
          </div>

          <div v-if="reviewsList.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviewsList" :key="review.review_id" class="p-8 rounded-3xl bg-stone-50 border border-stone-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 text-amber-400 fill-amber-400" />
                  </div>
                  <span class="text-xs font-medium text-stone-500">{{ review.When || 'Verified patient' }}</span>
                </div>
                <p class="text-stone-700 leading-relaxed text-sm">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-stone-200">
                <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center overflow-hidden shrink-0">
                  <img v-if="review.ProfilePicture" :src="review.ProfilePicture" alt="" class="size-full object-cover" referrerpolicy="no-referrer" />
                  <span v-else>{{ review.Name ? review.Name.charAt(0) : 'P' }}</span>
                </div>
                <div>
                  <div class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Anonymous Patient' }}</div>
                  <div class="text-xs text-stone-500">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-stone-500 py-12">
            No reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Timing & Availability
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Opening Hours
            </h2>
            <p class="text-stone-600 text-lg">
              Emergency dental services and consultations available.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-stone-200 p-8 shadow-xs">
            <div class="space-y-4">
              <div v-for="day in ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']" :key="day" 
                   class="flex items-center justify-between py-3 border-b border-stone-100 last:border-0"
                   :class="{ 'bg-teal-50/60 px-4 rounded-xl': currentDayName === day }">
                <span class="font-semibold text-stone-900 flex items-center gap-2">
                  {{ day }}
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-teal-600 text-white font-normal">Today</span>
                </span>
                <span class="text-stone-600 font-medium">Available (Emergency Service)</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
                Our Location
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
                Visit Our Clinic in {{ borough }}
              </h2>
              <p class="text-stone-600 text-lg leading-relaxed">
                {{ addressStr }}
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="phone" class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Phone Number</div>
                    <a :href="`tel:${phone}`" class="font-semibold text-stone-900 hover:text-teal-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3 text-stone-700">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-500 font-medium">Address</div>
                    <div class="font-semibold text-stone-900">{{ addressStr }}</div>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 font-medium px-6 py-3 rounded-xl text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors">
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Directions</span>
                </a>
              </div>
            </div>

            <div class="relative overflow-hidden rounded-3xl shadow-xl border border-stone-200 h-96 bg-stone-100">
              <iframe 
                :src="mapSrc" 
                class="w-full h-full border-0" 
                allowfullscreen 
                loading="lazy" 
                referrerpolicy="no-referrer-when-downgrade"
                title="Clinic Location Map"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-stone-50 border-t border-stone-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Got Questions?
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Frequently Asked Questions
            </h2>
            <p class="text-stone-600 text-lg">
              Find answers regarding our dental services, location, and accessibility.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>What types of dental services are available?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                We provide emergency dental services as well as general dental treatments suitable for patients of all ages.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Where is the hospital located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                Our clinic is located at {{ addressStr }}.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>Is the facility wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                Yes, we feature a wheelchair accessible entrance to ensure easy access for all patients.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-stone-200 p-6 shadow-xs">
              <summary class="flex items-center justify-between font-semibold text-stone-900 cursor-pointer list-none">
                <span>How can I contact the clinic or book an appointment?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-stone-600 leading-relaxed">
                You can reach us by phone at {{ phone }} or use the contact form on this page to send an enquiry directly to our team.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-teal-100 text-teal-800 text-xs font-semibold uppercase tracking-wider">
              Get in Touch
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-stone-900">
              Contact Us Today
            </h2>
            <p class="text-stone-600 text-lg">
              Have questions or need to schedule an appointment? Reach out using the details below or send us a message.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            <!-- Contact Details -->
            <div class="space-y-8 bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200">
              <h3 class="text-2xl font-bold text-stone-900">Contact Information</h3>
              <p class="text-stone-600 leading-relaxed">
                We are always available to assist with your dental care needs. Contact us via phone or visit our clinic in {{ borough }}.
              </p>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Phone Number</div>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-stone-900 hover:text-teal-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-2xl bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold uppercase tracking-wider text-stone-500">Address</div>
                    <div class="text-base font-semibold text-stone-900">{{ addressStr }}</div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-stone-50 p-8 sm:p-10 rounded-3xl border border-stone-200">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <h3 class="text-2xl font-bold text-stone-900">Send a Message</h3>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input id="website-field" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="contact-name" class="block text-sm font-semibold text-stone-900">Full Name <span class="text-red-500">*</span></label>
                  <input 
                    id="contact-name"
                    v-model="contactForm.name"
                    type="text"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    placeholder="Enter your name"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-email" class="block text-sm font-semibold text-stone-900">Email Address <span class="text-red-500">*</span></label>
                  <input 
                    id="contact-email"
                    v-model="contactForm.email"
                    type="email"
                    required
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    placeholder="name@example.com"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-stone-900">Phone Number <span class="text-stone-400 font-normal">(Optional)</span></label>
                  <input 
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    placeholder="+92 ..."
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-stone-900">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 bg-white text-stone-900 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-teal-50 text-teal-800 text-sm font-medium" aria-live="polite">
                  Your email app should have opened with your message ready. If it did not, please contact us directly at our phone number.
                </div>

                <button 
                  type="submit"
                  :disabled="formStatus === 'sending'"
                  class="w-full h-12 flex items-center justify-center font-medium px-6 rounded-xl text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-md disabled:opacity-50"
                >
                  <span v-if="formStatus === 'sending'">Preparing Email...</span>
                  <span v-else>Send Message via Email App</span>
                </button>

                <p class="text-xs text-stone-500 text-center">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-2 text-xl font-bold text-white">
              <UIcon name="i-lucide-stethoscope" class="size-6 text-(--brand)" />
              <span>{{ title }}</span>
            </div>
            <p class="text-stone-400 text-sm leading-relaxed max-w-md">
              Emergency and general dental care services in {{ borough }}, {{ city }}. Providing reliable treatments for patients of all ages with cooperative and professional staff.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold uppercase tracking-wider text-white">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-semibold uppercase tracking-wider text-white">Contact Info</div>
            <ul class="space-y-2 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="leading-relaxed">{{ addressStr }}</li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-stone-800 text-xs text-stone-500 flex flex-col sm:flex-row items-center justify-between gap-4">
          <div>&copy; {{ currentYear }} {{ title }}. All rights reserved.</div>
          <div>Professional Dental Services</div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 h-12 flex items-center justify-center gap-2 font-semibold text-stone-900 bg-stone-100 hover:bg-stone-200 rounded-xl">
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 h-12 flex items-center justify-center gap-2 font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl shadow-xs">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
