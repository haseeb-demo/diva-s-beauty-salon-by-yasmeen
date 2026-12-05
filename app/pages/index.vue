<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Defensive Normalization Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const trimmed = value.trim().replace(/\s+/g, ' ')
  if (!trimmed || trimmed.toLowerCase() === 'n/a') return ''
  return trimmed
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Single Data Source with Fallback
const EMBEDDED_DATA = {
  title: "Diva's beauty salon by Yasmeen",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "Basement house no:1, Street no: 20, G-13/3 G 13/3 G-13, Islamabad, Pakistan",
  complete_address: {
    street: "Basement house no:1, Street no: 20",
    borough: "G-13/3 G 13/3 G-13",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 51 2300725",
  review_count: 49,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 2, "5": 46 },
  latitude: 33.6520251,
  longitude: 72.9629675,
  longtitude: 72.9629675,
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/Diva%27s+beauty+salon+by+Yasmeen/data=!4m7!3m6!1s0x38df970046241b89:0x7f816da2d30d69a5!8m2!3d33.6520251!4d72.9629675!16s%2Fg%2F11nr350syn!19sChIJiRskRgCX3zgRpWkN06JtgX8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeSF_dSo1smBO7wi9GA9QaWSk5oIYBGq-3-jOpLMxI4FDPoLnUFDHt1MniD21mR9CAVo80eCPPkliP3LqBZM0YinKAHs7essvo4GnhcsVRTI4axHSbofue0xlaEMBw_DD3bPqt9dKm4eB3l=w408-h306-k-no",
  open_hours: {
    Monday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Friday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"]
  },
  user_reviews: [
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2psaVZGVndUV1o0WDNSVmVubHRXbTFCZUZjMGVFRRAB",
      Name: "zerochasefatimaj",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLI1EIa2ZIGcxA5TE6lf8YA-ZyCpLR38ywgQYtmY5z6S_CKEQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Absolutely AMAZING experience! I can't recommend this salon enough! The staff was incredibly friendly, welcoming, and professional, and the service was beyond my expectations. Everything was beautifully maintained, and the attention to detail was exceptional. I was genuinely SO happy with the results! You can tell they truly care about their clients and take pride in what they do. This is definitely going to be my go-to salon from now on! 10/10 experience!",
      published_at: "2026-09-20T05:11:17.171856Z",
      text_original: "Absolutely AMAZING experience! I can't recommend this salon enough! The staff was incredibly friendly, welcoming, and professional, and the service was beyond my expectations. Everything was beautifully maintained, and the attention to detail was exceptional. I was genuinely SO happy with the results! You can tell they truly care about their clients and take pride in what they do. This is definitely going to be my go-to salon from now on! 10/10 experience!"
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tOMGJHRk1NVmRNUVVzelUyTlhTMFUxTVVnM1JFRRAB",
      Name: "Aleeza Chouhan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIwrvIi6zOvNk0Z7lDqfJQU2OjfCcAe8rqEx7pPDWjag-r7og=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Absolutely loved my time here! 10/10 for sure. They're so skilled and they really pay attention to every small detail. Plus everything was super hygienic. The service is amazing, the staff is friendly, and the quality of work is excellent. If you want a place where you feel comfortable and get great results, this is the one.",
      published_at: "2026-08-06T18:07:12.025006Z",
      text_original: "Absolutely loved my time here! 10/10 for sure. They're so skilled and they really pay attention to every small detail. Plus everything was super hygienic. The service is amazing, the staff is friendly, and the quality of work is excellent. If you want a place where you feel comfortable and get great results, this is the one."
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25ORGFtNHRjVGN6T1V4dFNUTnRkV1E0VlU1V1lYYxAB",
      Name: "Mishal Fazil",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKkGSM7wHDX2d1S39iUgrIC8T6OMsQo3nCMeFTNWTj9zMsLdQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great service and staff! I got party makeup done from them twice and got so many compliments! Their staff is very cooperative and the owner is such a sweet lady! Highly recommended",
      published_at: "2026-08-14T12:11:09.434078Z",
      text_original: "Great service and staff! I got party makeup done from them twice and got so many compliments! Their staff is very cooperative and the owner is such a sweet lady! Highly recommended"
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21OWFRrSmtVRzVpV1hSb1ZsTjBjakpxT1ZSU1ZFRRAB",
      Name: "Beaconhouse Margalla Came",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI3aEILjZnZ4sMjogdVQ4WNmUERWkOo22sjSQjAr8JvS0betg=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "I've visited this salon five times, and I've always had a great experience. The bridal makeup, loose curls, blow-dry, threading, waxing, facial, lip hair removal, and haircut are all done beautifully. The staff are friendly, professional, and make you feel comfortable. Highly recommend this salon for quality services!",
      published_at: "2026-08-07T11:21:15.225428Z",
      text_original: "I've visited this salon five times, and I've always had a great experience. The bridal makeup, loose curls, blow-dry, threading, waxing, facial, lip hair removal, and haircut are all done beautifully. The staff are friendly, professional, and make you feel comfortable. Highly recommend this salon for quality services!"
    },
    {
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25OSVN6TTRVblZqY1RCa1NFSnVXR3B0TkVJMVFWRRAB",
      Name: "haider foltyn",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIe76mL-ijeuWHk4_VgKnbtlF5gbLt5C8vxFbYkV8r0fshKyA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "We've visited this salon six times, and every experience has been excellent. The haircut, makeup, hairstyling, waxing, facial, and threading services are always done with great care and professionalism. The staff are friendly, skilled, and make us feel comfortable every time. The quality is consistently outstanding, which is why we keep coming back.",
      published_at: "2026-08-07T11:04:04.603106Z",
      text_original: "We've visited this salon six times, and every experience has been excellent. The haircut, makeup, hairstyling, waxing, facial, and threading services are always done with great care and professionalism. The staff are friendly, skilled, and make us feel comfortable every time. The quality is consistently outstanding, which is why we keep coming back."
    }
  ]
}

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => {
  const val = liveData.value
  return val && typeof val === 'object' ? val : EMBEDDED_DATA
})

// Normalized Derived Data
const businessTitle = computed(() => cleanString(b.value?.title) || "Diva's Beauty Salon by Yasmeen")
const businessCategory = computed(() => cleanString(b.value?.category) || "Beauty salon")
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => cleanString(b.value?.address) || "G-13/3, Islamabad, Pakistan")
const ratingScore = computed(() => safeNumber(b.value?.review_rating) || 4.9)
const ratingCount = computed(() => safeNumber(b.value?.review_count) || 49)
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))

const rawLat = computed(() => safeNumber(b.value?.latitude))
const rawLng = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapEmbedUrl = computed(() => {
  if (rawLat.value !== null && rawLng.value !== null) {
    return `https://maps.google.com/maps?q=${rawLat.value},${rawLng.value}&z=16&output=embed`
  }
  if (businessAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=16&output=embed`
  }
  return ''
})

const googleMapsLink = computed(() => {
  const explicitLink = cleanString(b.value?.link)
  if (explicitLink && (explicitLink.startsWith('http://') || explicitLink.startsWith('https://'))) {
    return explicitLink
  }
  if (rawLat.value !== null && rawLng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${rawLat.value},${rawLng.value}`
  }
  return businessAddress.value ? `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value)}` : ''
})

const phoneTelLink = computed(() => {
  const p = businessPhone.value
  return p ? `tel:${p.replace(/[^\d+]/g, '')}` : ''
})

// Services derived from authentic client feedback
const beautyServices = [
  {
    title: 'Bridal & Event Makeup',
    description: 'Expertly tailored bridal, festive, and party makeup crafted to enhance your natural beauty and last throughout your special occasions.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Hair Styling & Treatments',
    description: 'Precision haircuts, bouncy blow-drys, loose curls, and signature hair styling designed for effortless everyday grace or glamour.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Facials & Skincare',
    description: 'Rejuvenating facial treatments tailored to restore radiance, skin health, and a luminous glow in a relaxed, hygienic space.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Precision Beauty Essentials',
    description: 'Gentle threading, lip hair removal, and clean waxing services executed with meticulous care and high hygiene standards.',
    icon: 'i-lucide-check-circle-2'
  }
]

// Day highlighting for hours table
const currentDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const dayStr = new Date().toLocaleDateString('en-US', { weekday: 'Long', timeZone: tz })
    currentDayName.value = dayStr
  } catch {
    const fallbackDays = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = fallbackDays[new Date().getDay()] || null
  }
})

// Hours array normalization
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const formattedHours = computed(() => {
  const hoursObj = (b.value?.open_hours as Record<string, string[]>) || {}
  return daysOrder.map(day => {
    const ranges = safeArray(hoursObj[day])
    const text = ranges.length > 0 ? ranges.join(', ') : 'Closed'
    return {
      day,
      hours: text,
      isToday: currentDayName.value === day
    }
  })
})

// Reviews Processing
const reviewsList = computed(() => {
  const rawReviews = safeArray(b.value?.user_reviews)
  return rawReviews.map((rev: any) => {
    const name = cleanString(rev?.Name) || 'Satisfied Client'
    const desc = cleanString(rev?.text_original) || cleanString(rev?.Description) || cleanString(rev?.text_translated)
    const rating = safeNumber(rev?.Rating) || 5
    const pic = cleanString(rev?.ProfilePicture)
    const initial = name.charAt(0).toUpperCase()
    return {
      id: cleanString(rev?.review_id) || name,
      name,
      rating,
      text: desc,
      picture: pic,
      initial
    }
  }).filter(r => r.text.length > 0).slice(0, 6)
})

// FAQ Items
const faqList = [
  {
    q: "Where is Diva's Beauty Salon located in Islamabad?",
    a: `We are located in Sector G-13/3, Islamabad, Pakistan at: ${businessAddress.value}. Directions and map access are available on this page.`
  },
  {
    q: "What services are offered at the salon?",
    a: "We offer bridal makeup, party makeup, signature haircuts, blow-drys, loose curls, facial treatments, waxing, threading, and lip hair removal."
  },
  {
    q: "What are your opening hours?",
    a: "We are open 7 days a week, from Monday to Sunday, between 11:00 AM and 9:00 PM."
  },
  {
    q: "How can I book an appointment?",
    a: `You can reach out to us directly by calling ${businessPhone.value || 'our salon phone'}, or send an enquiry using the contact form on this page.`
  },
  {
    q: "What hygiene standards does the salon maintain?",
    a: "Client reviews consistently highlight our super hygienic environment, well-maintained tools, and meticulous attention to detail during every service."
  }
]

// Mobile Menu Navigation State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Image error handling
const thumbnailFailed = ref(false)
function onImageError() {
  thumbnailFailed.value = true
}

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let valid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = form.value.name.trim()
  if (!trimmedName) {
    formErrors.value.name = 'Please provide your name.'
    valid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    valid = false
  }

  const trimmedEmail = form.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please provide your email address.'
    valid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    valid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email must be under 254 characters.'
    valid = false
  }

  const trimmedMessage = form.value.message.trim()
  if (!trimmedMessage) {
    formErrors.value.message = 'Please type a brief message or service request.'
    valid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message must be under 2000 characters.'
    valid = false
  }

  return valid
}

function submitContactForm() {
  // Check Honeypot
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your email application should have opened. If it did not, contact us directly via telephone.'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const subject = `Enquiry from ${form.value.name.trim()} - Diva's Beauty Salon Website`
  let body = `Name: ${form.value.name.trim()}\nEmail: ${form.value.email.trim()}\n`
  if (form.value.phone.trim()) {
    body += `Phone: ${form.value.phone.trim()}\n`
  }
  body += `\nMessage:\n${form.value.message.trim()}`

  // Standard mailto construction
  const recipient = 'info@example.com' // Clean fallback as no email is present in raw GMB data
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = `Your email application should have opened with your draft. You can also reach us immediately by phone at ${businessPhone.value || 'our salon'}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to launch your email client automatically. Please call us directly at ${businessPhone.value}.`
  }
}

// Structured SEO Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | Beauty Salon in Sector G-13, Islamabad`,
  description: `Diva's Beauty Salon by Yasmeen in G-13/3 Islamabad offers bridal makeup, party makeup, haircuts, blow-drys, facials, threading & hygienic beauty care. Rated 4.9/5.`,
  ogTitle: `${businessTitle.value} | Premier Beauty Salon in Islamabad`,
  ogDescription: `Specializing in party makeup, bridal styling, haircuts, facials, and personal grooming in Sector G-13, Islamabad. Rated 4.9 stars by 49 clients.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | Beauty Salon Islamabad`,
  twitterDescription: `Bridal makeup, hair styling, facials & grooming in G-13/3 Islamabad by Yasmeen. Rated 4.9 stars.`
})

// Mandatory Open Graph Declarations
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
  {
    '@type': 'HealthAndBeautyBusiness',
    name: businessTitle.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: 'Basement house no:1, Street no: 20, G-13/3',
      addressLocality: 'Islamabad',
      addressCountry: 'PK'
    },
    telephone: businessPhone.value,
    image: thumbnailImg.value || undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingScore.value,
      reviewCount: ratingCount.value
    },
    geo: (rawLat.value && rawLng.value) ? {
      '@type': 'GeoCoordinates',
      latitude: rawLat.value,
      longitude: rawLng.value
    } : undefined
  },
  {
    '@type': 'FAQPage',
    mainEntity: faqList.map(item => ({
      '@type': 'Question',
      name: item.q,
      acceptedAnswer: {
        '@type': 'Answer',
        text: item.a
      }
    }))
  }
])
</script>

<template>
  <div 
    class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-rose-100 selection:text-rose-900"
    style="--brand: #be185d; --brand-dark: #9d174d; --brand-soft: #fdf2f8; --brand-ink: #831843;"
  >
    <!-- Skip to Content Link -->
    <a 
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-stone-900 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-stone-200/80 transition-all">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="group flex items-center gap-3">
          <div class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-serif font-bold text-xl group-hover:scale-105 transition-transform">
            D
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-bold text-lg leading-tight tracking-tight text-stone-900">
              Diva's Salon
            </span>
            <span class="text-xs text-stone-500 font-medium">
              by Yasmeen
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#why-us" class="hover:text-(--brand) transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a
            v-if="phoneTelLink"
            :href="phoneTelLink"
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-full text-sm font-semibold bg-(--brand) text-white hover:bg-(--brand-dark) transition-all shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-navigation"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-navigation"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3 shadow-xl"
      >
        <nav class="flex flex-col space-y-3 text-base font-medium text-stone-700 pt-2">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Services</a>
          <a href="#why-us" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Why Choose Us</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Location</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">FAQ</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-stone-50">Contact Us</a>
        </nav>
        <div v-if="phoneTelLink" class="pt-2 border-t border-stone-100">
          <a
            :href="phoneTelLink"
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold shadow-xs"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative pt-12 pb-16 lg:pt-20 lg:pb-28 overflow-hidden bg-linear-to-b from-rose-50/50 via-stone-50 to-stone-50">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase border border-rose-200/60">
                <UIcon name="i-lucide-sparkles" class="size-3.5" />
                <span>{{ businessCategory }} in Sector G-13, Islamabad</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-extrabold text-stone-900 tracking-tight leading-[1.15] text-balance">
                {{ businessTitle }}
              </h1>

              <p class="text-base sm:text-lg text-stone-600 max-w-2xl leading-relaxed text-pretty">
                Welcome to your trusted salon in G-13/3, Islamabad. Managed personally by Yasmeen, we specialize in high-quality bridal makeup, party glam, modern haircuts, radiant facials, and attentive personal care in a clean, welcoming atmosphere.
              </p>

              <!-- Ratings Highlight Badge -->
              <div class="flex flex-wrap items-center gap-4 pt-1">
                <div class="flex items-center gap-1.5 bg-white px-3.5 py-2 rounded-xl shadow-xs border border-stone-200/80">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="font-bold text-stone-900 text-sm ml-1">{{ ratingScore }}</span>
                  <span class="text-stone-500 text-xs">({{ ratingCount }} reviews)</span>
                </div>
                <div class="text-xs text-stone-500 font-medium flex items-center gap-1.5">
                  <UIcon name="i-lucide-shield-check" class="size-4 text-emerald-600" />
                  <span>Super Hygienic & Highly Recommended</span>
                </div>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-wrap items-center gap-4 pt-3">
                <a
                  v-if="phoneTelLink"
                  :href="phoneTelLink"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-all"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white text-stone-800 font-semibold border border-stone-300 hover:bg-stone-100 transition-all shadow-xs"
                >
                  <span>Send Enquiry</span>
                  <UIcon name="i-lucide-send" class="size-4 text-stone-500" />
                </a>
              </div>
            </div>

            <!-- Hero Image / Visual Representation -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Background decorative border -->
                <div class="absolute -inset-2 rounded-3xl bg-linear-to-tr from-rose-200 to-amber-100 blur-lg opacity-60"></div>
                
                <div class="relative rounded-2xl overflow-hidden bg-white shadow-xl border border-stone-200/80">
                  <img
                    v-if="thumbnailImg && !thumbnailFailed"
                    :src="thumbnailImg"
                    :alt="`Interior view of ${businessTitle}`"
                    width="408"
                    height="306"
                    decoding="async"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    class="w-full h-80 lg:h-96 object-cover"
                    @error="onImageError"
                  />
                  <div v-else class="w-full h-80 lg:h-96 bg-stone-100 flex flex-col items-center justify-center p-8 text-center">
                    <div class="size-16 rounded-full bg-rose-100 text-(--brand-ink) flex items-center justify-center mb-4">
                      <UIcon name="i-lucide-sparkles" class="size-8" />
                    </div>
                    <span class="font-serif font-bold text-xl text-stone-800">{{ businessTitle }}</span>
                    <span class="text-sm text-stone-500 mt-2">Professional Care & Personal Attention</span>
                  </div>

                  <!-- Overlay Info Card -->
                  <div class="p-5 bg-white border-t border-stone-100 flex items-center justify-between">
                    <div>
                      <div class="text-xs text-stone-500 font-medium uppercase tracking-wider">Location</div>
                      <div class="text-sm font-semibold text-stone-900 truncate max-w-[220px]">
                        G-13/3, Islamabad
                      </div>
                    </div>
                    <a
                      v-if="googleMapsLink"
                      :href="googleMapsLink"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-xs font-semibold text-(--brand-ink) hover:underline flex items-center gap-1"
                    >
                      <span>Directions</span>
                      <UIcon name="i-lucide-map-pin" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="py-6 bg-white border-y border-stone-200/80">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <div class="text-2xl font-bold text-stone-900 font-serif">4.9 / 5.0</div>
              <div class="text-xs text-stone-500 font-medium">Customer Rating (49 Reviews)</div>
            </div>
            <div class="space-y-1 border-l border-stone-100">
              <div class="text-2xl font-bold text-stone-900 font-serif">7 Days</div>
              <div class="text-xs text-stone-500 font-medium">Open 11:00 AM – 9:00 PM</div>
            </div>
            <div class="space-y-1 border-l border-stone-100">
              <div class="text-2xl font-bold text-stone-900 font-serif">G-13/3</div>
              <div class="text-xs text-stone-500 font-medium">Convenient Islamabad Location</div>
            </div>
            <div class="space-y-1 border-l border-stone-100">
              <div class="text-2xl font-bold text-stone-900 font-serif">100%</div>
              <div class="text-xs text-stone-500 font-medium">Dedicated Client Care</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 lg:py-24 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">About Our Salon</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
              Dedicated to Detail, Hygiene & Style
            </h3>
            <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
              At Diva's Beauty Salon by Yasmeen, we believe every client deserves a relaxing, clean, and personalized beauty experience. Whether you are preparing for your wedding day, a festive celebration, or regular beauty care, our friendly staff works carefully to deliver flawless results tailored to your preferences.
            </p>
          </div>

          <!-- Feature Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs space-y-3">
              <div class="size-12 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h4 class="font-serif text-xl font-bold text-stone-900">Compliment-Worthy Makeup</h4>
              <p class="text-stone-600 text-sm leading-relaxed">
                Known across Islamabad for exquisite party and bridal makeup that highlights your best features with precision and lasting hold.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs space-y-3">
              <div class="size-12 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-shield-check" class="size-6" />
              </div>
              <h4 class="font-serif text-xl font-bold text-stone-900">Uncompromising Hygiene</h4>
              <p class="text-stone-600 text-sm leading-relaxed">
                We maintain spotless workstations and sanitized instruments, ensuring every client feels comfortable, safe, and valued.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs space-y-3">
              <div class="size-12 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center font-bold">
                <UIcon name="i-lucide-heart" class="size-6" />
              </div>
              <h4 class="font-serif text-xl font-bold text-stone-900">Warm & Sweet Hospitality</h4>
              <p class="text-stone-600 text-sm leading-relaxed">
                Led personally by Yasmeen, our friendly team makes every appointment feel welcoming, attentive, and stress-free.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES SECTION -->
      <section id="services" class="py-16 lg:py-24 bg-stone-100/70 border-t border-stone-200/80 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Salon Offerings</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">Our Signature Services</h3>
            <p class="text-stone-600 text-sm sm:text-base">
              Each service is performed with high-quality products and careful attention to your unique personal style.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="service in beautyServices" 
              :key="service.title"
              class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs flex items-start gap-5 hover:border-rose-300 transition-colors"
            >
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) shrink-0 flex items-center justify-center">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <div class="space-y-2">
                <h4 class="font-serif text-xl font-bold text-stone-900">{{ service.title }}</h4>
                <p class="text-stone-600 text-sm leading-relaxed">{{ service.description }}</p>
              </div>
            </div>
          </div>

          <!-- Call to action inside Services -->
          <div class="mt-12 text-center bg-white p-8 rounded-2xl border border-stone-200/80 max-w-3xl mx-auto shadow-xs">
            <h4 class="font-serif text-xl font-bold text-stone-900">Planning for a Special Event?</h4>
            <p class="text-stone-600 text-sm mt-2 mb-6">
              Book early to secure your preferred time for bridal styling or party makeup sessions.
            </p>
            <a
              v-if="phoneTelLink"
              :href="phoneTelLink"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors text-sm shadow-xs"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ businessPhone }} to Book</span>
            </a>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section id="why-us" class="py-16 lg:py-24 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Client Benefits</h2>
              <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">
                Why Clients Keep Coming Back to Diva's Salon
              </h3>
              <p class="text-stone-600 text-base leading-relaxed">
                With a 4.9-star rating based on 49 real client reviews, our reputation in Islamabad is built on consistent quality, genuine care, and exceptional results.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-4">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900 text-base">Attentive & Skilled Staff</h4>
                    <p class="text-stone-600 text-sm mt-0.5">Every hair strand, makeup stroke, and facial step is handled with expert craftsmanship.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900 text-base">Clean & Hygienic Environment</h4>
                    <p class="text-stone-600 text-sm mt-0.5">High cleanliness standards give you total peace of mind during your visit.</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-6 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check-circle-2" class="size-4" />
                  </div>
                  <div>
                    <h4 class="font-bold text-stone-900 text-base">Personalized Owner Care</h4>
                    <p class="text-stone-600 text-sm mt-0.5">Yasmeen oversees salon operations to ensure consistent quality and client happiness.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Testimonial Quote Highlight -->
            <div class="lg:col-span-6 bg-linear-to-br from-rose-50 to-amber-50 p-8 sm:p-10 rounded-3xl border border-rose-200/70 shadow-sm relative">
              <UIcon name="i-lucide-sparkles" class="size-8 text-rose-400 absolute top-6 right-6 opacity-60" />
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" />
              </div>
              <blockquote class="font-serif text-lg sm:text-xl text-stone-800 italic leading-relaxed">
                "I got party makeup done from them twice and got so many compliments! Their staff is very cooperative and the owner is such a sweet lady! Highly recommended."
              </blockquote>
              <div class="mt-6 pt-4 border-t border-rose-200/60 flex items-center justify-between">
                <div>
                  <div class="font-bold text-stone-900 text-sm">Mishal Fazil</div>
                  <div class="text-xs text-stone-500">Verified Client Review</div>
                </div>
                <span class="text-xs font-semibold px-2.5 py-1 rounded-full bg-white text-rose-800 border border-rose-200">5.0 / 5.0</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 lg:py-24 bg-stone-100/70 border-t border-stone-200/80 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div class="space-y-3">
              <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Selected Reviews</h2>
              <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">What Our Clients Say</h3>
              <p class="text-stone-600 text-sm sm:text-base max-w-xl">
                Real feedback left by visitors who experienced our beauty treatments and makeup services.
              </p>
            </div>

            <!-- Rating Summary Card -->
            <div class="bg-white p-5 rounded-2xl border border-stone-200/80 shadow-xs flex items-center gap-4 shrink-0">
              <div class="text-3xl font-bold text-stone-900 font-serif">{{ ratingScore }}</div>
              <div class="space-y-1">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <div class="text-xs text-stone-500 font-medium">Based on {{ ratingCount }} reviews</div>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                  <span class="text-xs text-stone-400 font-medium">Verified</span>
                </div>

                <p class="text-stone-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-3 border-t border-stone-100">
                <img
                  v-if="rev.picture"
                  :src="rev.picture"
                  :alt="rev.name"
                  width="40"
                  height="40"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover bg-stone-100 shrink-0"
                />
                <div v-else class="size-10 rounded-full bg-rose-100 text-(--brand-ink) font-bold flex items-center justify-center text-sm shrink-0">
                  {{ rev.initial }}
                </div>
                <div>
                  <div class="font-bold text-stone-900 text-sm truncate max-w-[180px]">{{ rev.name }}</div>
                  <div class="text-xs text-stone-500">Google Reviewer</div>
                </div>
              </div>
            </div>
          </div>

          <div v-if="googleMapsLink" class="mt-10 text-center">
            <a
              :href="googleMapsLink"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
            >
              <span>View all reviews on Google Maps</span>
              <UIcon name="i-lucide-map-pin" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 lg:py-24 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Salon Schedule</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">Opening Hours</h3>
            <p class="text-stone-600 text-sm sm:text-base">
              We are open seven days a week for your convenience.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200/80 shadow-xs overflow-hidden max-w-xl mx-auto">
            <div class="divide-y divide-stone-100">
              <div
                v-for="item in formattedHours"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm transition-colors"
                :class="item.isToday ? 'bg-rose-50/70 font-semibold text-(--brand-ink)' : 'text-stone-700'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="item.isToday" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">
                    Today
                  </span>
                </div>
                <div class="font-mono text-stone-800">{{ item.hours }}</div>
              </div>
            </div>
            <div class="p-4 bg-stone-50 text-center text-xs text-stone-500 border-t border-stone-100">
              Appointment recommended for bridal and elaborate makeup services.
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="py-16 lg:py-24 bg-stone-100/70 border-t border-stone-200/80 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Visit Us</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">Our Location</h3>
            <p class="text-stone-600 text-sm sm:text-base">
              Conveniently located in Sector G-13/3, Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Address details -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-6">
                <div class="space-y-2">
                  <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Full Address</div>
                  <div class="font-serif text-xl font-bold text-stone-900">
                    Diva's Beauty Salon by Yasmeen
                  </div>
                  <p class="text-stone-600 text-sm leading-relaxed">
                    {{ businessAddress }}
                  </p>
                </div>

                <div v-if="businessPhone" class="space-y-2 pt-4 border-t border-stone-100">
                  <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Telephone</div>
                  <a :href="phoneTelLink" class="text-lg font-bold text-(--brand-ink) hover:underline flex items-center gap-2">
                    <UIcon name="i-lucide-phone" class="size-5" />
                    <span>{{ businessPhone }}</span>
                  </a>
                </div>

                <div class="space-y-2 pt-4 border-t border-stone-100">
                  <div class="text-xs font-semibold uppercase tracking-wider text-stone-400">Landmark</div>
                  <p class="text-sm text-stone-600">
                    Basement House No: 1, Street No: 20, Sector G-13/3, Islamabad.
                  </p>
                </div>
              </div>

              <div class="pt-6 border-t border-stone-100">
                <a
                  v-if="googleMapsLink"
                  :href="googleMapsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3.5 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors text-sm shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7 rounded-2xl overflow-hidden border border-stone-200/80 bg-white shadow-xs min-h-[320px]">
              <iframe
                v-if="mapEmbedUrl"
                :src="mapEmbedUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Google Map location of Diva's Beauty Salon"
                class="w-full h-full min-h-[380px]"
              ></iframe>
              <div v-else class="w-full h-full min-h-[380px] bg-stone-100 flex items-center justify-center p-6 text-stone-500 text-sm">
                Map view currently unavailable. Please use the address listed alongside.
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 lg:py-24 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Questions & Answers</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">Frequently Asked Questions</h3>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, index) in faqList"
              :key="index"
              class="group bg-white p-6 rounded-2xl border border-stone-200/80 shadow-xs text-left [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-serif font-bold text-lg text-stone-900 cursor-pointer select-none">
                <span>{{ item.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-stone-400 group-open:rotate-180 transition-transform shrink-0 ml-4" />
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed border-t border-stone-100 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 lg:py-24 bg-stone-100/70 border-t border-stone-200/80 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="max-w-2xl mx-auto text-center space-y-3 mb-16">
            <h2 class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get in Touch</h2>
            <h3 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900">Send an Enquiry or Message</h3>
            <p class="text-stone-600 text-sm sm:text-base">
              Have a question about bridal makeup packages, party styling, or appointments? Send us your message below.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Contact info column -->
            <div class="lg:col-span-5 space-y-8 bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs">
              <h4 class="font-serif text-xl font-bold text-stone-900">Contact Information</h4>

              <div class="space-y-6">
                <div v-if="businessPhone" class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-400 font-semibold uppercase">Phone</div>
                    <a :href="phoneTelLink" class="text-base font-bold text-stone-900 hover:text-(--brand-ink) transition-colors">
                      {{ businessPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-400 font-semibold uppercase">Location</div>
                    <div class="text-sm text-stone-700 mt-0.5 leading-relaxed">
                      {{ businessAddress }}
                    </div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-rose-50 text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-stone-400 font-semibold uppercase">Salon Hours</div>
                    <div class="text-sm text-stone-700 mt-0.5">
                      Monday – Sunday: 11:00 AM – 9:00 PM
                    </div>
                  </div>
                </div>
              </div>

              <div class="p-4 rounded-xl bg-rose-50/60 border border-rose-100 text-xs text-stone-600 leading-relaxed">
                <strong>Note:</strong> Submitting this form prepares your message in your phone or computer's default email client.
              </div>
            </div>

            <!-- Form column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs">
              <form @submit.prevent="submitContactForm" class="space-y-6" novalidate>
                
                <!-- Honeypot Field -->
                <div class="sr-only" aria-hidden="true">
                  <label for="form-website">Do not fill this</label>
                  <input
                    id="form-website"
                    v-model="form.website"
                    type="text"
                    tabindex="-1"
                    autocomplete="off"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <!-- Name input -->
                  <div class="space-y-2 text-left">
                    <label for="form-name" class="block text-sm font-semibold text-stone-800">
                      Your Name <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Ayesha Khan"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all text-sm text-stone-900"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email input -->
                  <div class="space-y-2 text-left">
                    <label for="form-email" class="block text-sm font-semibold text-stone-800">
                      Your Email <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="form-email"
                      v-model="form.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="name@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all text-sm text-stone-900"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>
                </div>

                <!-- Phone input -->
                <div class="space-y-2 text-left">
                  <label for="form-phone" class="block text-sm font-semibold text-stone-800">
                    Phone Number <span class="text-stone-400 font-normal">(Optional)</span>
                  </label>
                  <input
                    id="form-phone"
                    v-model="form.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 300 0000000"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all text-sm text-stone-900"
                  />
                </div>

                <!-- Message input -->
                <div class="space-y-2 text-left">
                  <label for="form-message" class="block text-sm font-semibold text-stone-800">
                    Message or Service Requested <span class="text-rose-600">*</span>
                  </label>
                  <textarea
                    id="form-message"
                    v-model="form.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about the service you require or preferred date..."
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:border-rose-500 focus:ring-2 focus:ring-rose-200 outline-hidden transition-all text-sm text-stone-900"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 font-medium">
                    {{ formErrors.message }}
                  </p>
                </div>

                <!-- Submit Button -->
                <div>
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) text-white font-semibold hover:bg-(--brand-dark) transition-colors text-sm shadow-xs flex items-center justify-center gap-2 disabled:opacity-60 cursor-pointer"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Open Email App to Send' }}</span>
                  </button>
                  <p class="text-xs text-stone-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <!-- Accessible Status Feedback -->
                <div
                  v-if="formFeedbackMessage"
                  aria-live="polite"
                  class="p-4 rounded-xl text-sm font-medium"
                  :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'"
                >
                  {{ formFeedbackMessage }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-stone-900 text-stone-400 py-12 border-t border-stone-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 mb-8 pb-8 border-b border-stone-800">
          
          <div class="space-y-3 md:col-span-2">
            <span class="font-serif font-bold text-xl text-white block">
              {{ businessTitle }}
            </span>
            <p class="text-stone-400 text-sm max-w-sm leading-relaxed">
              Premier beauty salon in Sector G-13/3, Islamabad. Managed by Yasmeen, offering bridal makeup, haircuts, facials, party glam, and skin care.
            </p>
          </div>

          <div class="space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-stone-300 block">Quick Links</span>
            <ul class="space-y-1.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-stone-300 block">Contact Info</span>
            <p v-if="businessPhone" class="text-sm text-stone-300 font-medium">
              Phone: {{ businessPhone }}
            </p>
            <p class="text-xs text-stone-400 leading-relaxed">
              Basement house no:1, Street no: 20, G-13/3, Islamabad, Pakistan
            </p>
          </div>
        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>
            © {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </div>
          <div class="flex items-center gap-4">
            <a v-if="googleMapsLink" :href="googleMapsLink" target="_blank" rel="noopener noreferrer" class="hover:underline">
              Google Maps Location
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-white border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg flex items-center gap-3">
      <a
        v-if="phoneTelLink"
        :href="phoneTelLink"
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-center text-sm flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        v-if="googleMapsLink"
        :href="googleMapsLink"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 py-3 px-4 rounded-xl bg-stone-900 text-white font-semibold text-center text-sm flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-map-pin" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
