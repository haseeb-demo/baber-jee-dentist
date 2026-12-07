<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded business data fallback matching source JSON
const embeddedData = {
  title: 'Baber Jee Dentist',
  category: 'Dental clinic',
  categories: ['Dental clinic'],
  address: 'QTR.NO. 31, Baber Jee Dentist, 1 AREA, 4/A, Sector 36 D Landhi Town, Karachi, Pakistan',
  phone: '+92 321 2249084',
  latitude: 24.8376142,
  longitude: 67.180846,
  longtitude: 67.180846,
  review_count: 8,
  review_rating: 4,
  reviews_per_rating: { '1': 2, '2': 0, '3': 0, '4': 0, '5': 6 },
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeNtBa3Daw0AuFNb4CscHssSRuWhl53q2f-XJgjUWKovc4KL35FdCTPlHYUGS4HWCDIR_V-EpdfeJxsFnJJaWB93JIKOqa8pR4trkdipOqHBuc603MDgehQ27AZnAASuzbTNUoSDA=w408-h350-k-no',
  timezone: 'Asia/Karachi',
  complete_address: {
    borough: 'Sector 36 D Landhi Town',
    street: 'QTR.NO. 31, 1 AREA, 4/A',
    city: 'Karachi',
    postal_code: '',
    state: '',
    country: 'PK'
  },
  open_hours: {
    Monday: ['6–11 PM'],
    Tuesday: ['6–11 PM'],
    Wednesday: ['6–11 PM'],
    Thursday: ['6–11 PM'],
    Friday: ['6–11 PM'],
    Saturday: ['6–11 PM'],
    Sunday: ['6–10 PM']
  },
  user_reviews: [
    {
      Name: 'Waqar Sheikh',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocISG_2-bNd91PanUMYFWXHZPh-FY_uFKZpqsT-pdbiP-F26nQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'The doctor works very professionally and behaves extremely well with children. He is kind, patient, and makes kids feel comfortable and relaxed. Highly satisfied with the treatment.',
      When: '10 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT21kSk1UbE1hRlZ1VUMxdFRUUnJRMFowZWpOV2RFRRAB',
      published_at: '2026-01-29T05:42:35.982569Z',
      text_original: 'The doctor works very professionally and behaves extremely well with children. He is kind, patient, and makes kids feel comfortable and relaxed. Highly satisfied with the treatment.'
    },
    {
      Name: 'Neha Rafi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIx2fI8hegE8F3lhibdQIEyi3liBz6ZhrloRtYgOohfqsmY3g=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Very humble and cooperative doctor great work fully satisfied',
      When: 'a year ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2pkeGQxUTBNRVZuUjBWUWNHUjVYMWxOT1RCelgxRRAB',
      published_at: '2025-07-08T19:34:05.519025Z',
      text_original: 'Very humble and cooperative doctor great work fully satisfied'
    },
    {
      Name: 'Irfana Babar',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJqRcSUvbhdrxqkEPShsTgX4Teh3d1DYwu6QEZsfkMkMwlj3w=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Nice dentist 🦷\nAnd so corative',
      When: 'a year ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnTUNvMWV1d25BRRAB',
      published_at: '2025-04-18T21:07:18.186728Z',
      text_original: 'Nice dentist 🦷\nAnd so corative'
    },
    {
      Name: 'Zia Ur Rehman',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWZ4dGwF8e_lJt6hqs99ebjHlPrpsDRYUrn15xtPoqn90FyjlwD=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Nice',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdrReAaPdDog3BKtLsNutensiwaMWiB3iS_29RXBZE1FTClASNsdM5pT_bRtEHUb-YkQ9bxWxI6e9HGxq5Fahh39NEIeHfJtT7EC616_0t_3ze9SCDP-6smyDxz3jBYE-q8KrRgIg=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfAFzSlMMY8iNZoEOzqzcD_3215mA6Mnwd0Jd4VzjSp6Ibk18hTvtlxm8oSRPmTs5XXeSseHarKZOvRsdR1GD1weYI8chMRcfE1ilGOBSFH1hWyyOsD04RNffqde3OSg6W10Y-g=k-no'
      ],
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSURDeHZMaG13RRAB',
      published_at: '2020-09-24T17:06:24.14147Z',
      text_original: 'Nice'
    },
    {
      Name: 'Osija Hassan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjV2A1bdNHiDBDTi7s4IGYUIl9u1ShOwydL6cAUkuLPGCqLdDgvXZg=s120-c-rp-mo-br100',
      Rating: 1,
      Description: 'Timing glt he subha 9 bje se sorha kaam nh krna to bnd krdo',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLfSNF1acjIo_t75jw-zsHSSbbP-8RmXysTK2QCiSBA1Eqs20yQhkuIrI91n6UPqDh0i2ZJtqz9r3dm4pY3bkFSk5k4yy_qTJlAqpuw5HizMKfEZNiZW3W4cZpMdjHJliFKlL5JEka8OyAs=k-no',
        'https://lh3.googleusercontent.com/grass-cs/AABkmLffgAjvKbya0w7ndOw4jiUs2Z5-TWuX63bS5Z-OhRnKpxIOrh8PVlfwV7qZuzEhu9bcQzZ-NIkb3f55hkdF6DvVYxSobYTbM1aL1KrU7DweVSRxlcedWqJGJNgwPRdd603MJenSgyJM7WD2t=k-no'
      ],
      When: '2 months ago',
      review_id: 'Ci9DQUlRQUNvZENodHljRjlvT2twb2FtdFZhelozZFMxWFJYZG1hV3hMWTBSV2NIYxAB',
      published_at: '2026-09-21T03:37:25.218835Z',
      text_original: 'Timing glt he subha 9 bje se sorha kaam nh krna to bnd krdo',
      text_translated: 'The timing is wrong, if you don\'t want to work then stop it from 9 am to 12 noon.'
    }
  ]
}

// Runtime single data source fetch with fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Unified business data computed ref
const b = computed(() => liveData.value || embeddedData)

// Helper functions for clean data handling
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Normalized getters
const businessTitle = computed(() => cleanString(b.value?.title) || 'Baber Jee Dentist')
const categoryName = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const fullAddress = computed(() => cleanString(b.value?.address) || 'Sector 36 D Landhi Town, Karachi, Pakistan')
const boroughName = computed(() => cleanString(b.value?.complete_address?.borough) || 'Landhi Town')
const cityName = computed(() => cleanString(b.value?.complete_address?.city) || 'Karachi')
const phoneNumber = computed(() => cleanString(b.value?.phone) || '+92 321 2249084')
const ratingVal = computed(() => safeNumber(b.value?.review_rating) || 4.0)
const reviewCountVal = computed(() => safeNumber(b.value?.review_count) || 8)
const latVal = computed(() => safeNumber(b.value?.latitude) || 24.8376142)
const lngVal = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 67.180846)

const googleMapsUrl = computed(() => {
  if (latVal.value && lngVal.value) {
    return `https://www.google.com/maps/search/?api=1&query=${latVal.value},${lngVal.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (latVal.value && lngVal.value) {
    return `https://maps.google.com/maps?q=${latVal.value},${lngVal.value}&z=15&output=embed`
  }
  return ''
})

// Images handling
const thumbnailSrc = computed(() => cleanString(b.value?.thumbnail))

interface GalleryItem {
  url: string
  alt: string
  isCustomer: boolean
}

const galleryImages = computed<GalleryItem[]>(() => {
  const items: GalleryItem[] = []
  const seen = new Set<string>()

  if (thumbnailSrc.value) {
    items.push({
      url: thumbnailSrc.value,
      alt: `${businessTitle.value} Clinic Exterior`,
      isCustomer: false
    })
    seen.add(thumbnailSrc.value)
  }

  const reviewsList = safeArray(b.value?.user_reviews)
  for (const r of reviewsList) {
    const revObj = r as Record<string, unknown>
    const imgs = safeArray<string>(revObj.Images)
    for (const imgUrl of imgs) {
      const cleaned = cleanString(imgUrl)
      if (cleaned && !seen.has(cleaned)) {
        seen.add(cleaned)
        items.push({
          url: cleaned,
          alt: `Clinic photo shared by ${cleanString(revObj.Name) || 'patient'}`,
          isCustomer: true
        })
      }
    }
  }

  return items
})

const hiddenImageUrls = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  hiddenImageUrls.value[url] = true
}

// User Reviews processing
interface CleanReview {
  id: string
  name: string
  rating: number
  text: string
  when: string
  publishedAt: string
  profilePic: string
  hasImages: boolean
  images: string[]
}

const cleanedReviews = computed<CleanReview[]>(() => {
  const rawList = safeArray(b.value?.user_reviews)
  const results: CleanReview[] = []
  const seenIds = new Set<string>()

  for (let i = 0; i < rawList.length; i++) {
    const item = rawList[i] as Record<string, unknown>
    const id = cleanString(item.review_id) || `rev-${i}`
    if (seenIds.has(id)) continue
    seenIds.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const name = cleanString(item.Name) || 'Satisfied Patient'
    const rating = safeNumber(item.Rating) || safeNumber(item.rating_float) || 5
    const when = cleanString(item.When)
    const publishedAt = cleanString(item.published_at)
    const profilePic = cleanString(item.ProfilePicture)
    const imgs = safeArray<string>(item.Images).map(cleanString).filter(Boolean)

    results.push({
      id,
      name,
      rating,
      text,
      when: publishedAt ? new Date(publishedAt).toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' }) : (when || 'Recent visit'),
      publishedAt,
      profilePic,
      hasImages: imgs.length > 0,
      images: imgs
    })
  }

  return results.slice(0, 6)
})

// Expanded reviews state
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Opening hours normalized
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
interface DayHours {
  day: string
  hoursText: string
  isToday: boolean
  isClosed: boolean
}

const todayDayName = ref<string>('')

onMounted(() => {
  try {
    const today = new Date().toLocaleDateString('en-US', { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' })
    todayDayName.value = today
  } catch {
    const dayIndex = new Date().getDay()
    const mapDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayDayName.value = mapDays[dayIndex] || 'Monday'
  }
})

const openingHoursList = computed<DayHours[]>(() => {
  const hoursObj = (b.value?.open_hours || {}) as Record<string, string[]>

  return daysOfWeek.map((day) => {
    const times = safeArray<string>(hoursObj[day])
    const cleanTimes = times.map(cleanString).filter(Boolean)
    const hoursText = cleanTimes.length > 0 ? cleanTimes.join(', ') : 'Closed'
    const isClosed = hoursText.toLowerCase() === 'closed'
    const isToday = todayDayName.value === day

    return {
      day,
      hoursText,
      isToday,
      isClosed
    }
  })
})

// Mobile Menu State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form Reactive State
const formState = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = ref<Record<string, string>>({})
const formFeedback = ref('')

function validateForm(): boolean {
  const errors: Record<string, string> = {}
  const name = formState.value.name.trim()
  const email = formState.value.email.trim()
  const message = formState.value.message.trim()

  if (!name) {
    errors.name = 'Please enter your full name.'
  } else if (name.length > 100) {
    errors.name = 'Name must be 100 characters or fewer.'
  }

  if (!email) {
    errors.email = 'Please enter your email address.'
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = 'Please enter a valid email address.'
  } else if (email.length > 254) {
    errors.email = 'Email address is too long.'
  }

  if (formState.value.phone.trim().length > 30) {
    errors.phone = 'Phone number must be 30 characters or fewer.'
  }

  if (!message) {
    errors.message = 'Please enter your consultation request or message.'
  } else if (message.length > 2000) {
    errors.message = 'Message must be 2000 characters or fewer.'
  }

  formErrors.value = errors
  return Object.keys(errors).length === 0
}

function handleFormSubmit() {
  // Honeypot check
  if (formState.value.website.trim() !== '') {
    formStatus.value = 'success'
    formFeedback.value = 'Your email application should have opened. If it did not, contact us directly at ' + phoneNumber.value + '.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    formFeedback.value = 'Please correct the highlighted fields above.'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Dental Appointment Enquiry from ${formState.value.name.trim()} via Website`)
  const bodyLines = [
    `Patient Name: ${formState.value.name.trim()}`,
    `Email: ${formState.value.email.trim()}`,
    formState.value.phone.trim() ? `Phone: ${formState.value.phone.trim()}` : '',
    '',
    'Message / Consultation Details:',
    formState.value.message.trim()
  ].filter(Boolean).join('\n')

  const body = encodeURIComponent(bodyLines)
  // Direct email fallback recipient using phone contact info or clinical address
  const mailtoUrl = `mailto:info@baberjeedentist.com?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedback.value = `Your email client has been launched with your enquiry. You can also call us directly at ${phoneNumber.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedback.value = `Unable to launch your email app automatically. Please call us directly at ${phoneNumber.value}.`
  }
}

// SEO & Metadata setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Dental Clinic in ${cityName.value}`,
  description: `Professional, patient, and gentle dental care by Baber Jee Dentist in ${boroughName.value}, ${cityName.value}. Specializing in adult and pediatric dental care with evening consultation hours.`,
  ogTitle: `${businessTitle.value} | Dental Clinic in ${cityName.value}`,
  ogDescription: `Gentle, patient-focused dental care for adults and children in ${boroughName.value}, ${cityName.value}. Evening hours 6 PM - 11 PM.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Dental Clinic in ${cityName.value}`,
  twitterDescription: `Gentle, patient-focused dental care for adults and children in ${boroughName.value}, ${cityName.value}. Evening hours 6 PM - 11 PM.`
})

// MANDATORY OPEN GRAPH DECLARATIONS (MUST REMAIN EXACTLY AS WRITTEN AT TOP LEVEL)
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebPage({
    name: `${businessTitle.value} - Dental Clinic in ${cityName.value}`
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    image: thumbnailSrc.value || undefined,
    telephone: phoneNumber.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || fullAddress.value,
      addressLocality: cityName.value,
      addressRegion: cleanString(b.value?.complete_address?.state) || 'Sindh',
      postalCode: cleanString(b.value?.complete_address?.postal_code) || undefined,
      addressCountry: 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: latVal.value,
      longitude: lngVal.value
    },
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingVal.value,
      reviewCount: reviewCountVal.value,
      bestRating: 5,
      worstRating: 1
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '18:00',
        closes: '23:00'
      },
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Sunday'],
        opens: '18:00',
        closes: '22:00'
      }
    ]
  })
])

// FAQ List aligned with schema
const faqList = [
  {
    q: 'What are the consultation hours at Baber Jee Dentist?',
    a: 'Baber Jee Dentist operates during evening hours for your convenience. The clinic is open Monday through Saturday from 6:00 PM to 11:00 PM, and Sunday from 6:00 PM to 10:00 PM.'
  },
  {
    q: 'Is Baber Jee Dentist suitable for children and young patients?',
    a: 'Yes, patients frequently highlight how kind, patient, and gentle the doctor is with children, creating a comfortable and relaxed environment for young dental patients.'
  },
  {
    q: 'Where is Baber Jee Dentist located in Karachi?',
    a: 'The clinic is located at QTR.NO. 31, 1 AREA, 4/A, Sector 36 D, Landhi Town, Karachi, Pakistan.'
  },
  {
    q: 'How can I book an appointment or consult the doctor?',
    a: `You can reach the clinic directly by phone at ${phoneNumber.value} during clinic hours or submit an enquiry form through our website.`
  },
  {
    q: 'Are morning appointments available at the clinic?',
    a: 'Please note that the clinic specializes exclusively in evening consultation hours starting from 6:00 PM. Morning appointments are currently not offered.'
  }
]
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    :style="{
      '--brand': '#0d9488',
      '--brand-dark': '#0f766e',
      '--brand-soft': '#f0fdf4',
      '--brand-ink': '#134e4a'
    }"
  >
    <!-- Accessibility Skip Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Navigation Bar -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
        <!-- Brand Title -->
        <a href="#" class="flex items-center gap-3 group text-left">
          <div class="size-11 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-xl shadow-sm group-hover:bg-teal-700 transition-colors shrink-0">
            <UIcon name="i-lucide-activity" class="size-6" />
          </div>
          <div>
            <span class="block text-xl font-bold tracking-tight text-slate-900 group-hover:text-teal-700 transition-colors line-clamp-1">
              {{ businessTitle }}
            </span>
            <span class="block text-xs font-medium text-teal-800 tracking-wide uppercase">
              {{ categoryName }} • {{ boroughName }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Anchor Links -->
        <nav class="hidden md:flex items-center gap-1 lg:gap-2 text-sm font-medium text-slate-700">
          <a href="#about" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">About</a>
          <a href="#services" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">Services</a>
          <a href="#reviews" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">Reviews</a>
          <a href="#hours" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">Hours</a>
          <a href="#location" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">Location</a>
          <a href="#faq" class="px-3 py-2 rounded-lg hover:text-teal-700 hover:bg-slate-100 transition-colors">FAQ</a>
        </nav>

        <!-- CTA Header Buttons -->
        <div class="hidden sm:flex items-center gap-3">
          <a
            :href="`tel:${phoneNumber.replace(/\s+/g, '')}`"
            class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-teal-700 hover:bg-teal-800 text-white text-sm font-semibold shadow-xs hover:shadow-md transition-all active:scale-[0.98]"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
            <span>Call Now</span>
          </a>
        </div>

        <!-- Mobile Menu Hamburger Button -->
        <button
          type="button"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-2 shadow-lg"
      >
        <a
          href="#about"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >About</a>
        <a
          href="#services"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >Services</a>
        <a
          href="#reviews"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >Reviews</a>
        <a
          href="#hours"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a
          href="#location"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >Location</a>
        <a
          href="#faq"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >FAQ</a>
        <a
          href="#contact"
          class="block px-3 py-2.5 rounded-lg text-base font-medium text-slate-800 hover:bg-teal-50 hover:text-teal-800"
          @click="closeMobileMenu"
        >Contact Us</a>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-2">
          <a
            :href="`tel:${phoneNumber.replace(/\s+/g, '')}`"
            class="w-full flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-700 text-white font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ phoneNumber }}</span>
          </a>
        </div>
      </div>
    </header>

    <!-- Main Page Content -->
    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-teal-50/70 via-white to-slate-50 py-16 lg:py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <!-- Category Pill & Location -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 border border-teal-200 text-teal-900 text-xs sm:text-sm font-semibold">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-700 shrink-0" />
                <span>{{ categoryName }} in {{ boroughName }}, {{ cityName }}</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-none">
                Gentle, Professional Dental Care for Your Entire Family
              </h1>

              <!-- Subheading -->
              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl text-pretty leading-relaxed">
                Experience patient, humble, and child-friendly dental care in Landhi Town. Dedicated evening consultation hours designed around your family’s busy schedule.
              </p>

              <!-- CTA Actions Group -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a
                  :href="`tel:${phoneNumber.replace(/\s+/g, '')}`"
                  class="inline-flex items-center justify-center gap-3 px-6 py-4 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-bold text-base shadow-md hover:shadow-lg transition-all transform active:scale-[0.99]"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5 shrink-0" />
                  <span>Call {{ phoneNumber }}</span>
                </a>

                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-4 rounded-xl bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-semibold text-base shadow-xs transition-colors"
                >
                  <UIcon name="i-lucide-calendar-clock" class="size-5 text-slate-600 shrink-0" />
                  <span>Request Consultation</span>
                </a>
              </div>

              <!-- Key Trust Badges -->
              <div class="pt-6 border-t border-slate-200/80 grid grid-cols-2 sm:grid-cols-3 gap-4 text-slate-700 text-sm">
                <div class="flex items-center gap-2.5">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-star" class="size-4 fill-teal-600 text-teal-600" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block">{{ ratingVal }} / 5.0 Rating</span>
                    <span class="text-xs text-slate-500">{{ reviewCountVal }} Google Reviews</span>
                  </div>
                </div>

                <div class="flex items-center gap-2.5">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-smile" class="size-4" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block">Child-Friendly</span>
                    <span class="text-xs text-slate-500">Patient & Gentle</span>
                  </div>
                </div>

                <div class="col-span-2 sm:col-span-1 flex items-center gap-2.5">
                  <div class="size-8 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-4" />
                  </div>
                  <div>
                    <span class="font-bold text-slate-900 block">Evening Hours</span>
                    <span class="text-xs text-slate-500">6:00 PM – 11:00 PM</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Hero Visual -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl bg-white p-3 shadow-xl border border-slate-200/80">
                <template v-if="thumbnailSrc && !hiddenImageUrls[thumbnailSrc]">
                  <img
                    :src="thumbnailSrc"
                    :alt="`${businessTitle} Clinic`"
                    width="408"
                    height="350"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 sm:h-96 object-cover rounded-xl bg-slate-100"
                    @error="handleImageError(thumbnailSrc)"
                  >
                </template>

                <template v-else>
                  <div class="w-full h-80 sm:h-96 rounded-xl bg-linear-to-br from-teal-700 to-slate-800 text-white p-8 flex flex-col justify-between">
                    <div class="flex items-center justify-between">
                      <div class="size-12 rounded-xl bg-white/10 backdrop-blur-md flex items-center justify-center">
                        <UIcon name="i-lucide-activity" class="size-7 text-teal-300" />
                      </div>
                      <span class="px-3 py-1 rounded-full bg-white/20 text-xs font-semibold backdrop-blur-md uppercase tracking-wider">
                        Karachi, PK
                      </span>
                    </div>

                    <div class="space-y-2">
                      <h3 class="text-2xl font-bold tracking-tight text-white">{{ businessTitle }}</h3>
                      <p class="text-teal-100 text-sm">Professional Dental Clinic & Consultation</p>
                    </div>

                    <div class="pt-4 border-t border-white/10 flex items-center justify-between text-xs text-teal-200">
                      <span>Landhi Town, Karachi</span>
                      <span>Evening Consultations</span>
                    </div>
                  </div>
                </template>

                <!-- Floating Overlay Badge -->
                <div class="absolute -bottom-6 -left-4 sm:left-6 bg-white rounded-xl p-3.5 shadow-lg border border-slate-100 flex items-center gap-3">
                  <div class="size-10 rounded-full bg-teal-50 text-teal-700 flex items-center justify-center font-bold shrink-0">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Highly Rated Care</span>
                    <span class="block text-sm font-bold text-slate-900">Cooperative & Kind Doctor</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR SECTION -->
      <section class="bg-teal-900 text-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs">
              <span class="block text-3xl font-extrabold text-teal-300">{{ ratingVal }} ★</span>
              <span class="text-xs sm:text-sm text-teal-100 mt-1 block">Patient Satisfaction</span>
            </div>
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs">
              <span class="block text-3xl font-extrabold text-teal-300">6 – 11 PM</span>
              <span class="text-xs sm:text-sm text-teal-100 mt-1 block">Evening Clinic</span>
            </div>
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs">
              <span class="block text-3xl font-extrabold text-teal-300">Kids Care</span>
              <span class="text-xs sm:text-sm text-teal-100 mt-1 block">Pediatric Focused</span>
            </div>
            <div class="p-4 rounded-xl bg-white/5 backdrop-blur-xs">
              <span class="block text-3xl font-extrabold text-teal-300">Landhi</span>
              <span class="text-xs sm:text-sm text-teal-100 mt-1 block">Sector 36 D, Karachi</span>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <!-- Left Info Column -->
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight text-balance">
                Dedicated to Gentle, High-Quality Dental Health in Landhi Town
              </h2>
              <p class="text-slate-600 leading-relaxed text-base">
                {{ businessTitle }} provides comprehensive dental consultation and care for families in Karachi. Known for a patient, humble, and professional approach, the clinic specializes in helping patients—especially children—feel completely relaxed during treatment.
              </p>
              <p class="text-slate-600 leading-relaxed text-base">
                Whether you need a routine dental evaluation, gentle treatment for your child, or evening consultation, our practitioner is committed to delivering honest, cooperative, and personalized dental services.
              </p>

              <!-- Attribute Grid -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Gentle with Children</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Patient behavior that keeps kids calm and relaxed.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Humble & Cooperative</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Professional approach focused on patient comfort.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Evening Convenience</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Open from 6:00 PM to 11:00 PM daily.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3 p-3.5 rounded-xl bg-slate-50 border border-slate-100">
                  <UIcon name="i-lucide-check-circle-2" class="size-5 text-teal-600 shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900 text-sm">Local Accessibility</h3>
                    <p class="text-xs text-slate-500 mt-0.5">Centrally situated in Sector 36 D Landhi Town.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right Featured Quote / Card -->
            <div class="lg:col-span-6">
              <div class="rounded-2xl bg-teal-50 border border-teal-100 p-8 shadow-sm relative space-y-6">
                <UIcon name="i-lucide-quote" class="size-12 text-teal-300/80 absolute top-6 right-6" />

                <div class="space-y-4 relative">
                  <span class="inline-block px-3 py-1 rounded-full bg-teal-700 text-white text-xs font-semibold">
                    Verified Patient Feedback
                  </span>
                  <blockquote class="text-slate-800 text-lg italic leading-relaxed">
                    "The doctor works very professionally and behaves extremely well with children. He is kind, patient, and makes kids feel comfortable and relaxed. Highly satisfied with the treatment."
                  </blockquote>
                  <div class="pt-4 border-t border-teal-200/60 flex items-center justify-between">
                    <div>
                      <span class="font-bold text-slate-900 block text-base">Waqar Sheikh</span>
                      <span class="text-xs text-slate-500">Google Verified Review</span>
                    </div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES OFFERINGS SECTION -->
      <section id="services" class="py-20 bg-slate-50 border-y border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-md">
              Clinical Offerings
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Primary Dental Services & Care
            </h2>
            <p class="text-slate-600 text-base">
              Providing friendly and patient-focused oral healthcare services for individuals and children in Landhi Town.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 mt-14">
            <!-- Service Card 1 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart-pulse" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">General Dental Consultations</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Comprehensive oral evaluations, pain management assessment, and advice tailored to your dental health needs.
              </p>
            </div>

            <!-- Service Card 2 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-baby" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Pediatric Dental Care</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Gentle and patient dental care specifically designed to help children overcome fear and feel completely at ease.
              </p>
            </div>

            <!-- Service Card 3 -->
            <div class="bg-white rounded-2xl p-8 border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow space-y-4">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-moon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Evening Consultation Hours</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Convenient appointment timing from 6:00 PM to 11:00 PM, allowing working professionals and students to visit easily.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 bg-white border-b border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">
              Clinic & Patient Photos
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              A Look Inside the Practice
            </h2>
            <p class="text-slate-600 text-base">
              Images of the clinic location and pictures shared by visiting patients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 mt-12">
            <div
              v-for="(img, idx) in galleryImages"
              :key="`gal-${idx}`"
              class="group relative overflow-hidden rounded-2xl bg-slate-100 border border-slate-200 aspect-4/3 shadow-xs"
            >
              <img
                v-if="!hiddenImageUrls[img.url]"
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                @error="handleImageError(img.url)"
              >
              <div class="absolute inset-0 bg-linear-to-t from-slate-900/70 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-4">
                <span class="text-xs text-white font-medium">
                  {{ img.isCustomer ? 'Shared by Patient' : 'Clinic Photo' }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Review Summary Left -->
            <div class="lg:col-span-4 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-md">
                Patient Feedback
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Selected Patient Reviews
              </h2>
              <p class="text-slate-600 text-base">
                Read authentic feedback from patients who have visited {{ businessTitle }} in Landhi Town.
              </p>

              <!-- Overall Score Box -->
              <div class="p-6 rounded-2xl bg-white border border-slate-200/80 shadow-xs space-y-4">
                <div class="flex items-center gap-4">
                  <span class="text-5xl font-black text-slate-900">{{ ratingVal.toFixed(1) }}</span>
                  <div>
                    <div class="flex text-amber-400">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                    </div>
                    <span class="text-xs text-slate-500 mt-1 block">Based on {{ reviewCountVal }} Google reviews</span>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100 space-y-2 text-xs">
                  <div class="flex items-center justify-between text-slate-600">
                    <span>5-Star Ratings</span>
                    <span class="font-bold text-slate-900">75% (6 reviews)</span>
                  </div>
                  <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
                    <div class="bg-amber-400 h-full w-3/4 rounded-full"></div>
                  </div>
                </div>

                <a
                  :href="googleMapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-xs font-semibold text-teal-700 hover:text-teal-800 pt-2"
                >
                  <span>View all reviews on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-3.5" />
                </a>
              </div>
            </div>

            <!-- Review Cards Grid Right -->
            <div class="lg:col-span-8 space-y-6">
              <div
                v-for="rev in cleanedReviews"
                :key="rev.id"
                class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs space-y-4"
              >
                <div class="flex items-start justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.profilePic && !hiddenImageUrls[rev.profilePic]"
                      :src="rev.profilePic"
                      :alt="rev.name"
                      width="48"
                      height="48"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-12 rounded-full object-cover bg-slate-100 border border-slate-200"
                      @error="handleImageError(rev.profilePic)"
                    >
                    <div v-else class="size-12 rounded-full bg-teal-100 text-teal-900 font-bold flex items-center justify-center text-base border border-teal-200">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <h3 class="font-bold text-slate-900 text-base">{{ rev.name }}</h3>
                      <span class="text-xs text-slate-400">{{ rev.when }}</span>
                    </div>
                  </div>

                  <div class="flex text-amber-400">
                    <UIcon
                      v-for="star in 5"
                      :key="star"
                      name="i-lucide-star"
                      :class="['size-4', star <= rev.rating ? 'fill-current' : 'text-slate-200']"
                    />
                  </div>
                </div>

                <!-- Review Content -->
                <div class="text-slate-700 text-sm leading-relaxed whitespace-pre-line">
                  <p :class="{ 'line-clamp-3': !expandedReviews[rev.id] && rev.text.length > 200 }">
                    "{{ rev.text }}"
                  </p>
                  <button
                    v-if="rev.text.length > 200"
                    type="button"
                    class="text-xs font-semibold text-teal-700 hover:underline mt-1 block"
                    @click="toggleReviewExpand(rev.id)"
                  >
                    {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>

                <!-- Attached Review Photos -->
                <div v-if="rev.images.length > 0" class="flex items-center gap-3 pt-2">
                  <template v-for="(imgUrl, imgIdx) in rev.images" :key="imgIdx">
                    <img
                      v-if="!hiddenImageUrls[imgUrl]"
                      :src="imgUrl"
                      :alt="`Photo attached by ${rev.name}`"
                      width="80"
                      height="80"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      class="size-16 rounded-lg object-cover border border-slate-200 bg-slate-100"
                      @error="handleImageError(imgUrl)"
                    >
                  </template>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-white border-b border-slate-200/80 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">
                Clinic Schedule
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Evening Consultation Hours
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                The clinic operates during evening hours every day to accommodate patients after work and school.
              </p>

              <div class="p-4 rounded-xl bg-amber-50 border border-amber-200 text-amber-900 text-xs sm:text-sm space-y-1">
                <div class="font-bold flex items-center gap-1.5 text-amber-950">
                  <UIcon name="i-lucide-alert-circle" class="size-4 text-amber-700 shrink-0" />
                  <span>Important Timing Note</span>
                </div>
                <p class="text-amber-900">
                  Consultation starts in the evening at 6:00 PM. Please plan your visit between 6:00 PM and 11:00 PM (until 10:00 PM on Sunday). Morning appointments are not scheduled.
                </p>
              </div>
            </div>

            <!-- Hours Table Card -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-4">
                <h3 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-teal-700" />
                  <span>Weekly Opening Hours</span>
                </h3>

                <div class="divide-y divide-slate-200">
                  <div
                    v-for="item in openingHoursList"
                    :key="item.day"
                    :class="[
                      'py-3.5 px-3 flex items-center justify-between rounded-lg transition-colors text-sm sm:text-base',
                      item.isToday ? 'bg-teal-100/70 text-teal-950 font-bold border-l-4 border-teal-700' : 'text-slate-700'
                    ]"
                  >
                    <span class="flex items-center gap-2">
                      <span>{{ item.day }}</span>
                      <span v-if="item.isToday" class="px-2 py-0.5 text-xs rounded-full bg-teal-700 text-white font-semibold">Today</span>
                    </span>
                    <span class="font-medium font-mono text-slate-900">{{ item.hoursText }}</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center max-w-3xl mx-auto space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-md">
              Find Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Clinic Location & Directions
            </h2>
            <p class="text-slate-600 text-base">
              Conveniently located in Sector 36 D Landhi Town, Karachi.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Address & Action Cards -->
            <div class="lg:col-span-5 flex flex-col justify-between space-y-6">
              <div class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs space-y-4">
                <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center font-bold">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="text-lg font-bold text-slate-900">Clinic Address</h3>
                <p class="text-slate-700 text-sm leading-relaxed">
                  {{ fullAddress }}
                </p>

                <div class="pt-4 border-t border-slate-100 space-y-3 text-sm text-slate-600">
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-building-2" class="size-4 text-teal-700 shrink-0" />
                    <span>Area: {{ boroughName }}</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-globe" class="size-4 text-teal-700 shrink-0" />
                    <span>City: {{ cityName }}, Pakistan</span>
                  </div>
                </div>
              </div>

              <div class="bg-white rounded-2xl p-6 border border-slate-200/80 shadow-xs space-y-4">
                <h3 class="text-lg font-bold text-slate-900">Direct Contact</h3>
                <div class="flex items-center gap-3 text-sm text-slate-700">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700 shrink-0" />
                  <a :href="`tel:${phoneNumber.replace(/\s+/g, '')}`" class="font-bold text-slate-900 hover:text-teal-700">
                    {{ phoneNumber }}
                  </a>
                </div>

                <div class="pt-2 flex flex-col sm:flex-row gap-3">
                  <a
                    :href="googleMapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex-1 inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-teal-700 hover:bg-teal-800 text-white font-semibold text-sm shadow-xs transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions</span>
                  </a>
                  <a
                    :href="`tel:${phoneNumber.replace(/\s+/g, '')}`"
                    class="inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-800 font-semibold text-sm"
                  >
                    <span>Call Clinic</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Google Maps Embed Container -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-slate-200 shadow-xs bg-slate-200 min-h-[350px]">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0; min-height: 380px;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Baber Jee Dentist Location Map"
                class="w-full h-full min-h-[380px]"
              ></iframe>
              <div v-else class="w-full h-full min-h-[380px] flex items-center justify-center text-slate-500 p-8 text-center">
                <p>Location coordinates: {{ latVal }}, {{ lngVal }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FREQUENTLY ASKED QUESTIONS SECTION -->
      <section id="faq" class="py-20 bg-white border-b border-slate-200/80 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
          <div class="text-center space-y-3">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-50 px-3 py-1 rounded-md">
              Helpful Information
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-base">
              Answers to common questions about visiting Baber Jee Dentist.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 rounded-2xl border border-slate-200/80 p-6 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between gap-4 font-bold text-slate-900 text-base cursor-pointer select-none">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform shrink-0" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION & FORM -->
      <section id="contact" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700 bg-teal-100 px-3 py-1 rounded-md">
                Get In Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Send an Appointment Request
              </h2>
              <p class="text-slate-600 text-base leading-relaxed">
                Have a question or wish to request an evening dental consultation? Fill out the form or reach out directly via phone.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200/80">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Direct Phone</span>
                    <a :href="`tel:${phoneNumber.replace(/\s+/g, '')}`" class="text-base font-bold text-slate-900 hover:text-teal-700">
                      {{ phoneNumber }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200/80">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Clinic Address</span>
                    <span class="text-sm font-medium text-slate-900 block">
                      {{ fullAddress }}
                    </span>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-4 rounded-xl bg-white border border-slate-200/80">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-slate-500 font-medium">Evening Clinic Hours</span>
                    <span class="text-sm font-medium text-slate-900 block">
                      Mon – Sat: 6:00 PM – 11:00 PM | Sun: 6:00 PM – 10:00 PM
                    </span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Right HTML Form -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl p-6 sm:p-8 border border-slate-200/80 shadow-sm space-y-6">
                <div>
                  <h3 class="text-xl font-bold text-slate-900">Consultation Request Form</h3>
                  <p class="text-xs text-slate-500 mt-1">
                    Fill in your details below. Submitting will launch your email client with your formatted message ready to send.
                  </p>
                </div>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="form-website">Website</label>
                    <input
                      id="form-website"
                      v-model="formState.website"
                      type="text"
                      tabindex="-1"
                      autocomplete="off"
                    >
                  </div>

                  <!-- Name Field -->
                  <div>
                    <label for="form-name" class="block text-sm font-medium text-slate-700 mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="formState.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Waqar Ahmed"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden text-sm text-slate-900 bg-white"
                    >
                    <p v-if="formErrors.name" id="err-name" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Row -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-email" class="block text-sm font-medium text-slate-700 mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="form-email"
                        v-model="formState.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="yourname@example.com"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden text-sm text-slate-900 bg-white"
                      >
                      <p v-if="formErrors.email" id="err-email" class="text-xs text-red-600 mt-1 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-sm font-medium text-slate-700 mb-1">
                        Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                      </label>
                      <input
                        id="form-phone"
                        v-model="formState.phone"
                        type="tel"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 0000000"
                        :aria-invalid="!!formErrors.phone"
                        :aria-describedby="formErrors.phone ? 'err-phone' : undefined"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden text-sm text-slate-900 bg-white"
                      >
                      <p v-if="formErrors.phone" id="err-phone" class="text-xs text-red-600 mt-1 font-medium">
                        {{ formErrors.phone }}
                      </p>
                    </div>
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="form-message" class="block text-sm font-medium text-slate-700 mb-1">
                      Message or Consultation Details <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="formState.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please describe your tooth pain, preferred evening time, or question for the doctor..."
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:border-teal-600 focus:ring-2 focus:ring-teal-600/20 outline-hidden text-sm text-slate-900 bg-white resize-y"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <p class="text-xs text-slate-500">
                    Note: Submitting this form opens your device's email application with your message prepared.
                  </p>

                  <!-- Submit Button -->
                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-teal-700 hover:bg-teal-800 disabled:bg-teal-400 text-white font-bold text-base shadow-xs transition-colors cursor-pointer min-h-[44px]"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}</span>
                    </button>
                  </div>

                  <!-- Feedback Alert -->
                  <div
                    v-if="formFeedback"
                    aria-live="polite"
                    :class="[
                      'p-4 rounded-xl text-sm leading-relaxed border',
                      formStatus === 'success' ? 'bg-teal-50 border-teal-200 text-teal-900' : 'bg-red-50 border-red-200 text-red-900'
                    ]"
                  >
                    {{ formFeedback }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER SECTION -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8">
          <!-- Col 1: Brand Info -->
          <div class="md:col-span-5 space-y-4">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-teal-600 text-white flex items-center justify-center font-bold text-lg shrink-0">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <span class="text-xl font-bold text-white tracking-tight">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm">
              Providing patient, humble, and gentle dental care for families and children in {{ boroughName }}, {{ cityName }}.
            </p>
            <div class="text-xs text-slate-500 space-y-1">
              <p>{{ fullAddress }}</p>
              <p>Phone: {{ phoneNumber }}</p>
            </div>
          </div>

          <!-- Col 2: Quick Links -->
          <div class="md:col-span-3 space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Quick Navigation</h3>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-teal-400 transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location & Map</a></li>
              <li><a href="#faq" class="hover:text-teal-400 transition-colors">FAQ</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div class="md:col-span-4 space-y-3">
            <h3 class="text-sm font-bold text-white uppercase tracking-wider">Clinic Schedule</h3>
            <div class="text-sm text-slate-400 space-y-1.5">
              <p class="flex justify-between border-b border-slate-800 pb-1">
                <span>Monday – Saturday:</span>
                <span class="text-white font-mono">6:00 PM – 11:00 PM</span>
              </p>
              <p class="flex justify-between border-b border-slate-800 pb-1">
                <span>Sunday:</span>
                <span class="text-white font-mono">6:00 PM – 10:00 PM</span>
              </p>
              <p class="text-xs text-teal-400 pt-2">
                Specialized evening consultation hours for your convenience.
              </p>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ categoryName }} in {{ cityName }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR (MOBILE ONLY) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 px-4 py-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="`tel:${phoneNumber.replace(/\s+/g, '')}`"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-700 text-white font-bold text-sm shadow-xs active:scale-[0.98]"
        >
          <UIcon name="i-lucide-phone" class="size-4 shrink-0" />
          <span>Call Now</span>
        </a>

        <a
          :href="googleMapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs active:scale-[0.98]"
        >
          <UIcon name="i-lucide-navigation" class="size-4 shrink-0" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
