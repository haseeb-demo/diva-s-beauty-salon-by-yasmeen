<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  longitude: 72.96296749999999,
  input_id: "f56852cd-755a-4a92-a0e5-cb24dab882d4",
  link: "https://www.google.com/maps/place/Diva%27s+beauty+salon+by+Yasmeen/data=!4m7!3m6!1s0x38df970046241b89:0x7f816da2d30d69a5!8m2!3d33.6520251!4d72.9629675!16s%2Fg%2F11nr350syn!19sChIJiRskRgCX3zgRpWkN06JtgX8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  cid: "9187745260905523621",
  title: "Diva's beauty salon by Yasmeen",
  categories: ["Beauty salon"],
  category: "Beauty salon",
  address: "Basement house no:1, Street no: 20, G-13/3 G 13/3 G-13, Islamabad, Pakistan",
  open_hours: {
    Friday: ["11 AM–9 PM"],
    Monday: ["11 AM–9 PM"],
    Saturday: ["11 AM–9 PM"],
    Sunday: ["11 AM–9 PM"],
    Thursday: ["11 AM–9 PM"],
    Tuesday: ["11 AM–9 PM"],
    Wednesday: ["11 AM–9 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 51 2300725",
  plus_code: "MX27+R5 Islamabad, Pakistan",
  review_count: 49,
  review_rating: 4.9,
  reviews_per_rating: { "1": 1, "2": 0, "3": 0, "4": 2, "5": 46 },
  latitude: 33.652025099999996,
  longtitude: 72.96296749999999,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeSF_dSo1smBO7wi9GA9QaWSk5oIYBGq-3-jOpLMxI4FDPoLnUFDHt1MniD21mR9CAVo80eCPPkliP3LqBZM0YinKAHs7essvo4GnhcsVRTI4axHSbofue0xlaEMBw_DD3bPqt9dKm4eB3l=w408-h306-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38df970046241b89:0x7f816da2d30d69a5",
  street_view_url: "",
  place_id: "ChIJiRskRgCX3zgRpWkN06JtgX8",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  owner: { id: "107094152024492351831", name: "Diva's beauty salon by Yasmeen (Owner)", link: "https://www.google.com/maps/contrib/107094152024492351831" },
  complete_address: { borough: "G-13/3 G 13/3 G-13", street: "Basement house no:1, Street no: 20", city: "Islamabad", postal_code: "", state: "", country: "PK" },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "zerochasefatimaj",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLI1EIa2ZIGcxA5TE6lf8YA-ZyCpLR38ywgQYtmY5z6S_CKEQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "⭐⭐⭐⭐⭐ Absolutely AMAZING experience! I can’t recommend this salon enough! The staff was incredibly friendly, welcoming, and professional, and the service was beyond my expectations. Everything was beautifully maintained, and the attention to detail was exceptional. I was genuinely SO happy with the results! 💕✨ You can tell they truly care about their clients and take pride in what they do. This is definitely going to be my go-to salon from now on! 10/10 experience! 💯💇‍♀️✨",
      Images: null,
      When: "2 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2psaVZGVndUV1o0WDNSVmVubHRXbTFCZUZjMGVFRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/117668662168623630642/reviews?hl=en-US",
      published_at: "2026-09-20T05:11:17.171856Z"
    },
    {
      Name: "Aleeza Chouhan",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIwrvIi6zOvNk0Z7lDqfJQU2OjfCcAe8rqEx7pPDWjag-r7og=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Absolutely loved my time here! 10/10 for sure. They’re so skilled and they really pay attention to every small detail. Plus everything was super hygienic.  The service is amazing, the staff is friendly, and the quality of work is excellent. If you want a place where you feel comfortable and get great results, this is the one.....",
      Images: null,
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tOMGJHRk1NVmRNUVVzelUyTlhTMFUxTVVnM1JFRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/107952439899642892821/reviews?hl=en-US",
      published_at: "2026-08-06T18:07:12.025006Z"
    },
    {
      Name: "Mishal Fazil",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKkGSM7wHDX2d1S39iUgrIC8T6OMsQo3nCMeFTNWTj9zMsLdQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Great service and staff! I got party makeup done from them twice and got so many compliments! Their staff is very cooperative and the owner is such a sweet lady!♥️Highly recommended👍",
      Images: null,
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25ORGFtNHRjVGN6T1V4dFNUTnRkV1E0VlU1V1lYYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/112855171235225363986/reviews?hl=en-US",
      published_at: "2026-08-14T12:11:09.434078Z"
    },
    {
      Name: "Beaconhouse Margalla Came",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocI3aEILjZnZ4sMjogdVQ4WNmUERWkOo22sjSQjAr8JvS0betg=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "⭐⭐⭐⭐⭐\n\nI’ve visited this salon five times, and I’ve always had a great experience. The bridal makeup, loose curls, blow-dry, threading, waxing, facial, lip hair removal, and haircut are all done beautifully. The staff are friendly, professional, and make you feel comfortable. Highly recommend this salon for quality services!",
      Images: null,
      When: "3 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21OWFRrSmtVRzVpV1hSb1ZsTjBjakpxT1ZSU1ZFRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/103236397022054326771/reviews?hl=en-US",
      published_at: "2026-08-07T11:21:15.225428Z"
    },
    {
      Name: "Sobia Asghar",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXEpwVeLFFTMvqDlgaOd6sdD9Tqowu96jiWrmZD_o00WSd-8tFUww=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Services taken: keratin, Jensen facial and meni pedi.\n\nVery professional staff and friendly. Highly recommended",
      Images: null,
      When: "4 days ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2tzMFMzQjNTRkV0T0VWeFRWRlBiRmt0TVV4NVVHYxAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/118049050577695633735/reviews?hl=en-US",
      published_at: "2026-11-29T10:43:25.089058Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

const b = computed(() => rawData.value || fallbackData)

const title = computed(() => b.value?.title || "Diva's beauty salon by Yasmeen")
const category = computed(() => b.value?.category || "Beauty salon")
const addressStr = computed(() => b.value?.address || "Islamabad, Pakistan")
const phone = computed(() => b.value?.phone || "+92 51 2300725")
const rating = computed(() => b.value?.review_rating || 4.9)
const reviewCount = computed(() => b.value?.review_count || 49)
const city = computed(() => b.value?.complete_address?.city || "Islamabad")

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | ${category.value} in ${city.value}`,
  description: `Experience professional beauty care, bridal makeup, skincare, and hair styling at ${title.value} in ${city.value}. Rated ${rating.value}/5 by ${reviewCount.value}+ clients. Book your appointment today.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional beauty care and styling services in ${city.value}. Rated ${rating.value} stars.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional beauty services in ${city.value}.`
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
    name: title.value,
    image: b.value?.thumbnail || undefined,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 33.6520251,
      longitude: b.value?.longitude || 72.9629675
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

const servicesList = [
  { name: 'Bridal & Party Makeup', desc: 'Expert makeup styling for weddings, receptions, and special occasions tailored to perfection.' },
  { name: 'Hair Styling & Treatments', desc: 'Keratin treatments, blow-drys, loose curls, haircuts, and professional hair care.' },
  { name: 'Facials & Skincare', desc: 'Jensen facials and advanced skin rejuvenating treatments for a radiant glow.' },
  { name: 'Manicure & Pedicure', desc: 'Relaxing and hygienic nail care services to keep your hands and feet pristine.' },
  { name: 'Threading & Waxing', desc: 'Precise and gentle facial and body hair removal with utmost attention to hygiene.' }
]

const highlights = computed(() => [
  { label: 'Rating', value: `${rating.value} / 5.0`, icon: 'i-lucide-star' },
  { label: 'Client Reviews', value: `${reviewCount.value}+ Verified`, icon: 'i-lucide-message-square' },
  { label: 'Specialty', value: category.value, icon: 'i-lucide-sparkles' },
  { label: 'Location', value: city.value, icon: 'i-lucide-map-pin' }
])

const faqs = [
  { q: 'What are your operating hours?', a: 'We are open every day of the week from 11:00 AM to 9:00 PM to serve you.' },
  { q: 'Do I need to book an appointment in advance?', a: 'While walk-ins are welcome depending on availability, we highly recommend booking in advance via phone or visiting our salon to secure your preferred slot.' },
  { q: 'What services are most popular?', a: 'Our clients frequently praise our bridal and party makeup, keratin hair treatments, Jensen facials, and luxury manicures/pedicures.' },
  { q: 'Where are you located?', a: 'We are conveniently located at Basement House No: 1, Street No: 20, G-13/3, Islamabad.' }
]

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formError = ref('')

function handleContactSubmit() {
  formError.value = ''
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }
  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()
  const phoneVal = form.value.phone.trim()

  if (!name || name.length > 100) {
    formError.value = 'Please provide a valid name (max 100 characters).'
    formStatus.value = 'error'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formError.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (!message || message.length > 2000) {
    formError.value = 'Please provide a message (max 2000 characters).'
    formStatus.value = 'error'
    return
  }

  const recipient = 'info@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${message}`)

  formStatus.value = 'success'
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
}
</script>

<template>
  <div class="min-h-dvh bg-stone-50 text-stone-800 font-sans selection:bg-rose-100 selection:text-rose-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #881337;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-700">Skip to content</a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand)">
            <UIcon name="i-lucide-sparkles" class="w-5 h-5" />
          </div>
          <span class="font-serif text-xl sm:text-2xl font-semibold tracking-tight text-stone-900">{{ title }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 text-sm font-medium text-stone-700 hover:text-(--brand)">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-full bg-(--brand) text-white text-sm font-medium hover:bg-(--brand-dark) transition-colors shadow-xs">
            Book Appointment
          </a>
        </div>

        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-stone-700 font-medium">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-stone-700 font-medium">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-stone-700 font-medium">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-stone-700 font-medium">Hours</a>
        <a @click="mobileMenuOpen = false" href="#contact" class="block py-2 text-stone-700 font-medium">Contact</a>
        <div class="pt-2 flex flex-col gap-3">
          <a v-if="phone" :href="`tel:${phone}`" class="flex items-center gap-2 text-stone-800 font-medium py-2">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ phone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="w-full text-center py-3 rounded-full bg-(--brand) text-white font-medium">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden py-20 lg:py-32 bg-stone-100/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs sm:text-sm font-medium">
                <UIcon name="i-lucide-award" class="w-4 h-4 text-(--brand)" />
                <span>Top-Rated {{ category }} in {{ city }}</span>
              </div>
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-normal tracking-tight text-stone-950 text-balance">
                {{ title }}
              </h1>
              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-pretty leading-relaxed">
                Experience exceptional beauty care, professional styling, and meticulous attention to detail in a welcoming, hygienic environment. Rated {{ rating }}/5 by over {{ reviewCount }} satisfied clients.
              </p>
              
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6.5 py-3.5 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm">
                  Book an Appointment
                </a>
                <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center justify-center gap-2 px-6.5 py-3.5 rounded-full border border-stone-300 text-stone-800 font-medium hover:bg-stone-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-stone-200 grid grid-cols-2 sm:grid-cols-3 gap-6">
                <div>
                  <div class="flex items-center gap-1 text-amber-500 mb-1">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                  <p class="text-sm font-semibold text-stone-900">{{ rating }} / 5.0 Rating</p>
                  <p class="text-xs text-stone-500">{{ reviewCount }} verified Google reviews</p>
                </div>
                <div>
                  <div class="flex items-center gap-1 text-(--brand) mb-1">
                    <UIcon name="i-lucide-shield-check" class="w-5 h-5" />
                  </div>
                  <p class="text-sm font-semibold text-stone-900">100% Hygienic</p>
                  <p class="text-xs text-stone-500">Premium maintained equipment</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-stone-200 relative">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    :alt="title" 
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="$event.target.style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-(--brand-soft) text-stone-700">
                    <UIcon name="i-lucide-sparkles" class="w-16 h-16 text-(--brand) mb-4" />
                    <span class="font-serif text-2xl text-stone-900 text-center">{{ title }}</span>
                  </div>
                  <div class="absolute inset-0 ring-1 ring-inset ring-black/10 rounded-3xl pointer-events-none"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-stone-200 bg-white py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 lg:gap-8">
            <div v-for="item in highlights" :key="item.label" class="flex items-start gap-4">
              <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) shrink-0">
                <UIcon :name="item.icon" class="w-6 h-6" />
              </div>
              <div>
                <p class="text-xs uppercase tracking-wider text-stone-500 font-medium">{{ item.label }}</p>
                <p class="text-base sm:text-lg font-semibold text-stone-900 mt-0.5">{{ item.value }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-(--brand) text-sm font-semibold tracking-wider uppercase">
                <span>Welcome to our studio</span>
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight text-stone-950 text-balance">
                Dedicated to your beauty, comfort, and confidence
              </h2>
              <p class="text-stone-600 text-base sm:text-lg leading-relaxed">
                Located in the heart of {{ city }}, {{ title }} provides a relaxing sanctuary where professional expertise meets meticulous personal care. Whether you are preparing for a special event or enjoying regular upkeep, our skilled team ensures a wonderful experience every time.
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Professional & Friendly Staff</h3>
                    <p class="text-sm text-stone-600">Clients consistently highlight our warm hospitality and skilled craftsmanship.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Immaculate Hygiene Standards</h3>
                    <p class="text-sm text-stone-600">Every treatment space and tool is meticulously maintained for your safety.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-check" class="w-4 h-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-stone-900">Attention to Detail</h3>
                    <p class="text-sm text-stone-600">We listen closely to your preferences to deliver results that exceed expectations.</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-8">
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-stone-100 shadow-lg">
                  <img src="https://images.unsplash.com/photo-1560066984-138dadb4c035?auto=format&fit=crop&w=600&q=80" alt="Salon interior" class="w-full h-full object-cover" loading="lazy" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-4/5 rounded-2xl overflow-hidden bg-stone-100 shadow-lg">
                  <img src="https://images.unsplash.com/photo-1522337360788-8b13dee7a37e?auto=format&fit=crop&w=600&q=80" alt="Beauty treatment" class="w-full h-full object-cover" loading="lazy" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 lg:py-28 bg-stone-100/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold">Our Offerings</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight text-stone-950">Professional Beauty Services</h2>
            <p class="text-stone-600 text-base sm:text-lg">Discover our range of expert treatments designed to help you look and feel your absolute best.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="service in servicesList" :key="service.name" class="bg-white p-8 rounded-3xl border border-stone-200 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="w-12 h-12 rounded-2xl bg-(--brand-soft) flex items-center justify-center text-(--brand) mb-6">
                  <UIcon name="i-lucide-sparkles" class="w-6 h-6" />
                </div>
                <h3 class="font-serif text-xl font-semibold text-stone-900 mb-2">{{ service.name }}</h3>
                <p class="text-stone-600 text-sm leading-relaxed mb-6">{{ service.desc }}</p>
              </div>
              <a href="#contact" class="inline-flex items-center gap-2 text-sm font-medium text-(--brand) hover:text-(--brand-dark)">
                <span>Inquire & Book</span>
                <UIcon name="i-lucide-arrow-right" class="w-4 h-4" />
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-stone-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center max-w-3xl space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight">Ready for your transformation?</h2>
          <p class="text-stone-300 text-lg text-balance">Join our many delighted clients in {{ city }}. Book your appointment today and enjoy a personalized salon experience.</p>
          <div class="pt-4 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a href="#contact" class="w-full sm:w-auto px-8 py-4 rounded-full bg-(--brand) text-white font-medium hover:bg-rose-600 transition-colors shadow-lg">
              Book Appointment Now
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="w-full sm:w-auto px-8 py-4 rounded-full border border-stone-700 text-white font-medium hover:bg-stone-800 transition-colors">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-16">
            <div class="space-y-3">
              <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold">Testimonials</span>
              <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight text-stone-950">Selected reviews</h2>
              <p class="text-stone-600 text-base">Read what our clients have to say about their experiences with us.</p>
            </div>
            <div class="mt-6 md:mt-0 flex items-center gap-4 bg-stone-50 p-4 rounded-2xl border border-stone-200">
              <div class="text-3xl font-serif font-bold text-stone-900">{{ rating }}</div>
              <div>
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                </div>
                <p class="text-xs text-stone-500 mt-0.5">Based on {{ reviewCount }} Google reviews</p>
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in b?.user_reviews" :key="review.review_id" class="bg-stone-50 p-8 rounded-3xl border border-stone-200 flex flex-col justify-between">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img v-if="review.ProfilePicture" :src="review.ProfilePicture" :alt="review.Name" class="w-10 h-10 rounded-full object-cover" referrerpolicy="no-referrer" @error="$event.target.style.display = 'none'" />
                    <div v-else class="w-10 h-10 rounded-full bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-sm">
                      {{ review.Name?.charAt(0) || 'C' }}
                    </div>
                    <div>
                      <h3 class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Client' }}</h3>
                      <p class="text-xs text-stone-500">{{ review.When || 'Recently' }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-0.5 text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-3.5 h-3.5 fill-amber-500" />
                  </div>
                </div>
                <p class="text-stone-600 text-sm leading-relaxed italic">"{{ review.Description || review.text_original }}"</p>
              </div>
              <div v-if="review.reply_text_original" class="mt-6 pt-4 border-t border-stone-200 text-xs text-stone-500">
                <span class="font-semibold text-stone-700">Owner reply:</span> {{ review.reply_text_original }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Section -->
      <section id="hours" class="py-20 lg:py-28 bg-stone-100/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Opening Hours -->
            <div class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs">
              <div class="flex items-center gap-3 mb-6">
                <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                  <UIcon name="i-lucide-clock" class="w-5 h-5" />
                </div>
                <div>
                  <h2 class="font-serif text-2xl font-semibold text-stone-900">Opening Hours</h2>
                  <p class="text-xs text-stone-500">Timezone: {{ b?.timezone || 'Asia/Karachi' }}</p>
                </div>
              </div>

              <div class="space-y-3">
                <div v-for="(times, day) in b?.open_hours" :key="day" :class="['flex items-center justify-between py-3 border-b border-stone-100 text-sm', currentDay === day ? 'font-semibold text-(--brand)' : 'text-stone-600']">
                  <span>{{ day }}</span>
                  <span class="font-medium">{{ Array.isArray(times) ? times.join(', ') : times }}</span>
                </div>
              </div>
            </div>

            <!-- Location & Contact Details -->
            <div id="contact" class="lg:col-span-6 bg-white p-8 sm:p-10 rounded-3xl border border-stone-200 shadow-xs flex flex-col justify-between">
              <div>
                <div class="flex items-center gap-3 mb-6">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                  </div>
                  <div>
                    <h2 class="font-serif text-2xl font-semibold text-stone-900">Visit & Contact</h2>
                    <p class="text-xs text-stone-500">We look forward to welcoming you</p>
                  </div>
                </div>

                <div class="space-y-4 mb-8">
                  <div class="flex items-start gap-3 text-stone-600 text-sm">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5 text-(--brand) shrink-0 mt-0.5" />
                    <span>{{ addressStr }}</span>
                  </div>
                  <div v-if="phone" class="flex items-center gap-3 text-stone-600 text-sm">
                    <UIcon name="i-lucide-phone" class="w-5 h-5 text-(--brand) shrink-0" />
                    <a :href="`tel:${phone}`" class="hover:text-(--brand) font-medium">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="space-y-4">
                <a 
                  v-if="b?.latitude && b?.longitude"
                  :href="`https://www.google.com/maps/search/?api=1&query=${b.latitude},${b.longitude}`" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-xs text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold">Common Questions</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight text-stone-950">Frequently Asked Questions</h2>
            <p class="text-stone-600 text-base">Find quick answers about our services, opening hours, and location.</p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, index) in faqs" :key="index" class="group bg-stone-50 rounded-2xl border border-stone-200 p-6 [&_summary::-webkit-details-marker]:hidden">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-stone-900 text-base">
                <span>{{ faq.q }}</span>
                <span class="ml-6 flex-shrink-0 text-stone-400 group-open:rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-stone-600 text-sm leading-relaxed">{{ faq.a }}</p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section class="py-20 lg:py-28 bg-stone-100/50 border-t border-stone-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-12">
            <span class="text-xs uppercase tracking-wider text-(--brand) font-semibold">Get in Touch</span>
            <h2 class="font-serif text-3xl sm:text-4xl font-normal tracking-tight text-stone-950">Send us a message</h2>
            <p class="text-stone-600 text-base">Have a question or want to book an appointment? Fill out the form below.</p>
          </div>

          <div class="bg-white p-8 sm:p-12 rounded-3xl border border-stone-200 shadow-sm">
            <form @submit.prevent="handleContactSubmit" class="space-y-6" novalidate>
              <!-- Honeypot -->
              <div class="hidden" aria-hidden="true">
                <label for="website">Website</label>
                <input type="text" id="website" v-model="form.website" tabindex="-1" autocomplete="off" />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                <div>
                  <label for="name" class="block text-sm font-medium text-stone-700 mb-2">Your Name <span class="text-rose-600">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="form.name" 
                    required 
                    maxlength="100"
                    placeholder="Jane Doe"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm" 
                  />
                </div>
                <div>
                  <label for="email" class="block text-sm font-medium text-stone-700 mb-2">Email Address <span class="text-rose-600">*</span></label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="form.email" 
                    required 
                    maxlength="254"
                    placeholder="jane@example.com"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm" 
                  />
                </div>
              </div>

              <div>
                <label for="phone-input" class="block text-sm font-medium text-stone-700 mb-2">Phone Number (Optional)</label>
                <input 
                  type="tel" 
                  id="phone-input" 
                  v-model="form.phone" 
                  maxlength="30"
                  placeholder="+92 ..."
                  autocomplete="tel"
                  class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm" 
                />
              </div>

              <div>
                <label for="message" class="block text-sm font-medium text-stone-700 mb-2">Message <span class="text-rose-600">*</span></label>
                <textarea 
                  id="message" 
                  v-model="form.message" 
                  required 
                  rows="4" 
                  maxlength="2000"
                  placeholder="Tell us what service you are interested in..."
                  class="w-full px-4 py-3 rounded-xl border border-stone-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-stone-900 text-sm"
                ></textarea>
              </div>

              <div v-if="formError" aria-live="polite" class="p-4 rounded-xl bg-rose-50 text-rose-800 text-sm font-medium">
                {{ formError }}
              </div>

              <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-emerald-50 text-emerald-800 text-sm font-medium">
                Your email app should have opened with your message ready. If it did not, please contact us directly at <span class="underline">info@example.com</span> or call {{ phone }}.
              </div>

              <div>
                <button 
                  type="submit" 
                  class="w-full py-4 px-8 rounded-full bg-(--brand) text-white font-medium hover:bg-(--brand-dark) transition-colors shadow-sm text-base"
                >
                  Send Enquiry via Email App
                </button>
                <p class="text-xs text-stone-500 text-center mt-3">This form opens your email app with your message ready to send.</p>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="space-y-4">
            <span class="font-serif text-xl font-semibold text-white">{{ title }}</span>
            <p class="text-sm text-stone-400 leading-relaxed">Providing top-quality {{ category.toLowerCase() }} services in {{ city }}.</p>
          </div>
          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Quick Links</h3>
            <ul class="space-y-2.5 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours & Location</a></li>
            </ul>
          </div>
          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Contact Info</h3>
            <ul class="space-y-2.5 text-sm">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li><span>{{ addressStr }}</span></li>
            </ul>
          </div>
          <div>
            <h3 class="text-white font-semibold text-sm mb-4 tracking-wider uppercase">Hours</h3>
            <p class="text-sm">Open Daily: 11:00 AM – 9:00 PM</p>
          </div>
        </div>
        <div class="pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-4 mt-4 sm:mt-0">
            <a href="#" class="hover:text-stone-400 transition-colors">Privacy Policy</a>
            <a href="#" class="hover:text-stone-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-stone-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-4 shadow-lg">
      <a v-if="phone" :href="`tel:${phone}`" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full border border-stone-300 text-stone-800 font-medium text-sm">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-full bg-(--brand) text-white font-medium text-sm shadow-xs">
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Appointment</span>
      </a>
    </div>
  </div>
</template>
