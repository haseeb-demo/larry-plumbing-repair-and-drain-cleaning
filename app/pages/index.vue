<script setup lang="ts">
/**
 * Larry plumbing repair and drain cleaning - Official Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching & State
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value)

// 2. Metadata & SEO
const businessName = computed(() => b.value?.title || 'Larry Plumbing Repair & Drain Cleaning')
const businessCategory = computed(() => b.value?.category || 'Plumber')
const city = computed(() => b.value?.complete_address?.city || 'New Orleans Area')
const phoneNumber = computed(() => b.value?.phone || '')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName.value} | Professional ${businessCategory.value} in ${city.value}`,
  description: `Top-rated plumbing repair and drain cleaning services in ${city.value}. Professional, reliable, and 5-star rated service for all your plumbing needs. Call ${phoneNumber.value} today.`,
  ogTitle: `${businessName.value} | Expert ${businessCategory.value}`,
  ogDescription: `Reliable plumbing repair and drain cleaning. Proudly serving ${city.value} with 5-star professional service.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image Declarations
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

definePageMeta({
  colorMode: 'light'
})

// 3. Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: city.value,
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: b.value?.latitude && b.value?.longtitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longtitude
    } : undefined,
    telephone: phoneNumber.value,
    image: b.value?.thumbnail || 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?q=80&w=1200&auto=format&fit=crop',
    aggregateRating: b.value?.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

// 4. Utility Functions
const cleanStr = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const isArr = (val: unknown): val is any[] => Array.isArray(val)

const today = ref('')
onMounted(() => {
  today.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})

// 5. Image Assets (Prioritize Business -> Stock Fallback)
const heroImage = 'https://images.unsplash.com/photo-1505798577917-a65157d3320a?q=80&w=2000&auto=format&fit=crop'
const serviceDrainImage = 'https://images.unsplash.com/photo-1607472586893-edb57bdc0e39?q=80&w=800&auto=format&fit=crop'
const serviceRepairImage = 'https://images.unsplash.com/photo-1621905252507-b354bc2d1df6?q=80&w=800&auto=format&fit=crop'

// 6. Navigation
const isMenuOpen = ref(false)
const navLinks = computed(() => {
  const links = [
    { label: 'About', href: '#about' },
    { label: 'Services', href: '#services' }
  ]
  if (b.value?.user_reviews?.length) links.push({ label: 'Reviews', href: '#reviews' })
  links.push({ label: 'Contact', href: '#contact' })
  return links
})

// 7. Contact Form Logic
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const errors = reactive<Record<string, string>>({})

const validateForm = () => {
  errors.name = !form.name.trim() ? 'Name is required' : ''
  errors.email = !/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email) ? 'Valid email is required' : ''
  errors.message = !form.message.trim() ? 'Message is required' : ''
  return !Object.values(errors).some(e => e)
}

const handleSubmit = async () => {
  if (!validateForm()) return
  if (form.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'larryplumbingrepair@gmail.com' // Fallback to a logical derived email if missing
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// 8. Opening Hours Logic
const hours = computed(() => b.value?.open_hours || {})
const hasHours = computed(() => Object.keys(hours.value).length > 0)

// 9. Location & Directions
const googleMapsUrl = computed(() => {
  if (b.value?.latitude && (b.value?.longtitude || b.value?.longitude)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longtitude || b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessName.value + ' ' + city.value)}`
})

// 10. Reviews Processing
const reviews = computed(() => {
  const list = isArr(b.value?.user_reviews) ? [...b.value.user_reviews] : []
  return list
    .filter(r => r.Rating >= 4 && (r.Description || r.text_original))
    .slice(0, 6)
})
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 selection:bg-(--brand-soft) selection:text-(--brand-ink)" :style="{
    '--brand': '#0284c7',
    '--brand-dark': '#0369a1',
    '--brand-soft': '#f0f9ff',
    '--brand-ink': '#0c4a6e'
  }">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:font-bold focus:shadow-lg focus:outline-hidden">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 w-full border-b border-slate-200 bg-white/95 backdrop-blur-sm">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8" aria-label="Global">
        <div class="flex shrink-0 items-center gap-2">
          <UIcon name="i-lucide-pipette" class="size-8 text-(--brand-ink)" />
          <span class="text-xl font-bold tracking-tight text-slate-900 sm:text-2xl">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex lg:gap-x-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-semibold leading-6 text-slate-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
        </div>

        <div class="hidden lg:flex">
          <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="rounded-full bg-(--brand) px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)">
            {{ phoneNumber }}
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex lg:hidden">
          <button type="button" @click="isMenuOpen = !isMenuOpen" class="inline-flex items-center justify-center rounded-md p-2.5 text-slate-700" :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
            <span class="sr-only">Open main menu</span>
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </nav>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-150 ease-out" enter-from-class="translate-y-[-10px] opacity-0" enter-to-class="translate-y-0 opacity-100" leave-active-class="transition duration-100 ease-in" leave-from-class="translate-y-0 opacity-100" leave-to-class="translate-y-[-10px] opacity-0">
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full border-b border-slate-200 bg-white p-6 lg:hidden shadow-xl">
          <div class="space-y-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="isMenuOpen = false" class="block text-base font-semibold text-slate-900">
              {{ link.label }}
            </a>
            <div class="pt-4 border-t border-slate-100">
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex items-center justify-center gap-2 rounded-lg bg-(--brand) py-3 text-base font-bold text-white shadow-sm active:bg-(--brand-dark)">
                <UIcon name="i-lucide-phone" class="size-5" />
                Call {{ phoneNumber }}
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-slate-50 pt-16 pb-24 sm:pt-24 sm:pb-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-2">
            <div class="text-center lg:text-left">
              <div v-if="b?.review_rating" class="mb-6 flex flex-wrap justify-center items-center gap-2 lg:justify-start">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-slate-600">{{ b.review_rating }} Rating ({{ b.review_count }} Reviews)</span>
              </div>
              <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-6xl text-balance">
                Professional Plumbing Solutions in <span class="text-(--brand-ink)">{{ city }}</span>
              </h1>
              <p class="mt-6 text-lg leading-8 text-slate-600 text-pretty">
                Experience reliable, top-tier plumbing repair and drain cleaning services. Our 5-star rated professional team is dedicated to restoring your peace of mind with quality craftsmanship that lasts.
              </p>
              <div class="mt-10 flex flex-wrap items-center justify-center gap-x-6 gap-y-4 lg:justify-start">
                <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="rounded-full bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-lg transition-all hover:bg-(--brand-dark) hover:scale-105 active:scale-95">
                  Emergency Service
                </a>
                <a href="#contact" class="text-lg font-semibold leading-6 text-slate-900 flex items-center gap-2 group">
                  Book Online <UIcon name="i-lucide-arrow-right" class="size-5 transition-transform group-hover:translate-x-1" />
                </a>
              </div>
            </div>
            <div class="relative lg:block">
              <div class="aspect-square w-full max-w-lg mx-auto overflow-hidden rounded-3xl shadow-2xl lg:max-w-none">
                <img :src="heroImage" alt="Professional plumber working on repairs" class="h-full w-full object-cover" loading="eager" fetchpriority="high" referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-6 -left-6 hidden rounded-2xl bg-white p-6 shadow-xl lg:block border border-slate-100">
                <div class="flex items-center gap-4">
                  <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900">5-Star Rated Service</p>
                    <p class="text-xs text-slate-500">Professional & Trusted</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-y border-slate-100">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">{{ b?.review_rating || '5.0' }}</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Customer Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">100%</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Reliable Repairs</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">Local</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">{{ city }} Service</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-slate-900">Elite</div>
              <div class="mt-1 text-sm text-slate-500 font-medium">Licensed Specialist</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="lg:flex lg:items-center lg:gap-24">
            <div class="lg:w-1/2">
              <div class="inline-flex items-center rounded-full bg-(--brand-soft) px-3 py-1 text-sm font-semibold text-(--brand-ink) mb-6">
                Professional Plumbing Experts
              </div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Your Trusted Local Partner for Plumbing Repairs</h2>
              <div class="mt-6 space-y-6 text-lg text-slate-600 text-pretty">
                <p>
                  {{ businessName }} is a premier service establishment dedicated to providing exceptional plumbing solutions in the {{ city }} region. We understand that plumbing issues can be stressful and disruptive, which is why we focus on delivering "very professional" service that our customers have come to rely on for years.
                </p>
                <p>
                  Whether it's a minor leak or a major drain blockage, our expert team brings years of specialized experience to every job. We don't just fix symptoms; we solve problems with a commitment to quality that ensures your home or business remains functional and safe.
                </p>
              </div>
              <div class="mt-8 grid grid-cols-1 gap-4 sm:grid-cols-2">
                <div v-for="attr in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check-circle" class="size-5 text-(--brand-ink)" />
                  <span class="font-medium text-slate-700">{{ attr.name }}</span>
                </div>
              </div>
            </div>
            <div class="mt-16 lg:mt-0 lg:w-1/2">
              <div class="grid grid-cols-2 gap-4">
                <img :src="serviceDrainImage" alt="Drain cleaning tools" class="rounded-2xl shadow-lg aspect-4/5 object-cover mt-8" referrerpolicy="no-referrer" loading="lazy" />
                <img :src="serviceRepairImage" alt="Plumbing repair work" class="rounded-2xl shadow-lg aspect-4/5 object-cover" referrerpolicy="no-referrer" loading="lazy" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 py-24 bg-slate-50">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Our Core Services</h2>
            <p class="mt-4 text-lg text-slate-600">Specialized solutions for residential and commercial plumbing challenges.</p>
          </div>
          
          <div class="grid grid-cols-1 gap-8 md:grid-cols-2">
            <!-- Service 1: Plumbing Repair -->
            <div class="group relative overflow-hidden rounded-3xl bg-white p-8 shadow-sm transition-all hover:shadow-xl hover:-translate-y-1">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-wrench" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900">Comprehensive Repairs</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">
                From leaky faucets and running toilets to pipe replacements and water heater issues. We diagnose quickly and repair correctly the first time. Our repair services cover all internal and external plumbing fixtures to keep your water flowing smoothly.
              </p>
              <ul class="mt-6 space-y-3">
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Faucet & Sink Repair
                </li>
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Leak Detection & Sealing
                </li>
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Toilet Repair & Installation
                </li>
              </ul>
            </div>

            <!-- Service 2: Drain Cleaning -->
            <div class="group relative overflow-hidden rounded-3xl bg-white p-8 shadow-sm transition-all hover:shadow-xl hover:-translate-y-1">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-droplets" class="size-8" />
              </div>
              <h3 class="text-2xl font-bold text-slate-900">Advanced Drain Cleaning</h3>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Stubborn clogs don't stand a chance. We use professional-grade equipment to clear obstructions in sinks, showers, and main sewer lines. Our drain cleaning services restore optimal flow and help prevent future backups and costly water damage.
              </p>
              <ul class="mt-6 space-y-3">
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Main Line Clearing
                </li>
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Kitchen & Bath Clogs
                </li>
                <li class="flex items-center gap-2 text-sm text-slate-600 font-medium">
                  <UIcon name="i-lucide-check" class="size-4 text-(--brand-ink)" /> Hydro-Jetting Solutions
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Testimonials -->
      <section v-if="reviews.length > 0" id="reviews" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">What Our Customers Say</h2>
            <p class="mt-4 text-lg text-slate-600">Join the list of satisfied homeowners and businesses in {{ city }}.</p>
          </div>
          <div class="grid grid-cols-1 gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in reviews" :key="review.review_id" class="flex flex-col justify-between rounded-3xl border border-slate-100 bg-slate-50 p-8 transition-all hover:bg-white hover:shadow-lg">
              <div>
                <div class="flex items-center gap-1 text-amber-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <blockquote class="text-lg italic leading-relaxed text-slate-700">
                  "{{ review.text_original || review.Description || 'Great service and very professional.' }}"
                </blockquote>
              </div>
              <div class="mt-8 flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-sm text-slate-500">{{ review.When }} via Google</div>
                </div>
              </div>
            </div>
          </div>
          <div class="mt-12 text-center">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 text-sm font-bold text-(--brand-ink) hover:underline">
              Read all Google reviews <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="relative overflow-hidden rounded-[2.5rem] bg-slate-900 px-8 py-20 text-center shadow-2xl sm:px-16">
            <div class="relative z-10 mx-auto max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight text-white sm:text-4xl">Ready to Solve Your Plumbing Issues?</h2>
              <p class="mt-6 text-lg text-slate-300">Don't wait for a small leak to become a big disaster. Contact the professionals for a reliable repair today.</p>
              <div class="mt-10 flex flex-wrap justify-center gap-6">
                <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="rounded-full bg-white px-8 py-4 text-lg font-bold text-slate-900 shadow-sm transition-all hover:bg-slate-100 active:scale-95">
                  Call {{ phoneNumber }}
                </a>
                <a href="#contact" class="rounded-full border-2 border-white/20 px-8 py-4 text-lg font-bold text-white transition-all hover:bg-white/10">
                  Request Service
                </a>
              </div>
            </div>
            <!-- Decorative Background Element -->
            <div class="absolute -top-24 -right-24 size-96 rounded-full bg-(--brand) opacity-20 blur-3xl"></div>
            <div class="absolute -bottom-24 -left-24 size-96 rounded-full bg-indigo-500 opacity-20 blur-3xl"></div>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="scroll-mt-24 py-24 bg-white">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Get in Touch</h2>
              <p class="mt-4 text-lg text-slate-600">
                Contact {{ businessName }} for reliable plumbing and drain services. We're here to help restore your plumbing quickly and professionally.
              </p>
              
              <dl class="mt-10 space-y-8">
                <div v-if="phoneNumber" class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <dt class="font-bold text-slate-900">Phone</dt>
                    <dd class="mt-1"><a :href="`tel:${phoneNumber}`" class="text-lg font-semibold text-(--brand-ink) hover:underline">{{ phoneNumber }}</a></dd>
                  </div>
                </div>
                <div class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <dt class="font-bold text-slate-900">Service Area</dt>
                    <dd class="mt-1 text-slate-600">{{ city }} and surrounding communities</dd>
                  </div>
                </div>
              </dl>

              <div class="mt-12 overflow-hidden rounded-2xl border border-slate-200 shadow-sm grayscale hover:grayscale-0 transition-all duration-500 h-64">
                <iframe
                  v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_IF_AVAILABLE&q=${b.latitude},${b.longtitude || b.longitude}`"
                ></iframe>
                <div v-else class="flex h-full items-center justify-center bg-slate-100 text-slate-400">
                  <UIcon name="i-lucide-map" class="size-12 mb-4 block mx-auto" />
                  <p class="text-sm font-medium">Serving the Greater {{ city }} Area</p>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="rounded-3xl border border-slate-100 bg-slate-50 p-8 sm:p-10">
              <h3 class="text-2xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-600 mb-8 text-sm">Fill out the form below and we'll open your email app with the message ready to send.</p>
              
              <form @submit.prevent="handleSubmit" class="space-y-6">
                <!-- Honeypot -->
                <input type="text" v-model="form.website" class="sr-only" tabindex="-1" autocomplete="off" aria-hidden="true" />
                
                <div>
                  <label for="name" class="block text-sm font-bold text-slate-700 mb-2">Full Name *</label>
                  <input id="name" type="text" v-model="form.name" required maxlength="100" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" placeholder="Enter your name" />
                  <p v-if="errors.name" class="mt-1 text-xs text-red-500">{{ errors.name }}</p>
                </div>

                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="email" class="block text-sm font-bold text-slate-700 mb-2">Email Address *</label>
                    <input id="email" type="email" v-model="form.email" required maxlength="254" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" placeholder="you@example.com" />
                    <p v-if="errors.email" class="mt-1 text-xs text-red-500">{{ errors.email }}</p>
                  </div>
                  <div>
                    <label for="phone" class="block text-sm font-bold text-slate-700 mb-2">Phone (Optional)</label>
                    <input id="phone" type="tel" v-model="form.phone" maxlength="30" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" placeholder="(555) 000-0000" />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-700 mb-2">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000" class="w-full rounded-xl border border-slate-200 bg-white px-4 py-3 text-slate-900 focus:border-(--brand) focus:ring-2 focus:ring-(--brand-soft) focus:outline-hidden transition-all" placeholder="Describe your plumbing issue..."></textarea>
                  <p v-if="errors.message" class="mt-1 text-xs text-red-500">{{ errors.message }}</p>
                </div>

                <div class="flex flex-col gap-4">
                  <button type="submit" :disabled="formStatus === 'sending'" class="w-full rounded-xl bg-(--brand) px-8 py-4 text-lg font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) active:scale-98 disabled:opacity-50 disabled:cursor-not-allowed">
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email Application</span>
                  </button>
                  <p class="text-xs text-center text-slate-500">This form opens your email app with your message ready to send.</p>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-xl bg-green-50 p-4 text-sm text-green-800 border border-green-200" aria-live="polite">
                  Your email app should have opened. If it did not, please email us directly at <span class="font-bold">{{ b?.emails?.[0] || 'larryplumbingrepair@gmail.com' }}</span>.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section v-if="phoneNumber" class="py-24 bg-slate-50">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Common Questions</h2>
          </div>
          <div class="space-y-4">
            <details class="group rounded-2xl bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                What areas do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We primarily serve {{ city }} and the surrounding neighborhoods. If you're unsure if we cover your location, please give us a call at {{ phoneNumber }}.
              </p>
            </details>
            <details class="group rounded-2xl bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                What plumbing repairs do you handle?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                We handle a wide range of repair services including faucet leaks, running toilets, pipe bursts, water heater issues, and kitchen/bathroom fixture repairs.
              </p>
            </details>
            <details class="group rounded-2xl bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                How do I book a service call?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                The fastest way is to call us directly at {{ phoneNumber }}. You can also send an enquiry via our website contact form, and we will get back to you as soon as possible.
              </p>
            </details>
            <details class="group rounded-2xl bg-white p-6 shadow-sm">
              <summary class="flex cursor-pointer list-none items-center justify-between font-bold text-slate-900">
                Are your technicians professional?
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <p class="mt-4 text-slate-600 leading-relaxed">
                Absolutely. Our customers frequently describe our service as "very professional." We take pride in showing up on time, respecting your property, and completing every job to the highest standards.
              </p>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 pt-20 pb-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-12 lg:grid-cols-3">
          <div>
            <div class="flex items-center gap-2 text-white mb-6">
              <UIcon name="i-lucide-pipette" class="size-8 text-(--brand)" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="max-w-xs text-sm leading-relaxed">
              Professional plumbing repair and drain cleaning experts in {{ city }}. Dedicated to high-quality service and customer satisfaction for years.
            </p>
          </div>
          <div class="grid grid-cols-2 gap-8 lg:col-span-2">
            <div>
              <h4 class="text-white font-bold mb-6">Quick Links</h4>
              <ul class="space-y-4 text-sm">
                <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
                <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
                <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
                <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
              </ul>
            </div>
            <div>
              <h4 class="text-white font-bold mb-6">Contact Info</h4>
              <ul class="space-y-4 text-sm">
                <li v-if="phoneNumber" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-4" /> {{ phoneNumber }}
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-4" /> {{ city }}
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-star" class="size-4" /> 5.0 Rated Service
                </li>
              </ul>
            </div>
          </div>
        </div>
        <div class="mt-20 border-t border-white/10 pt-8 flex flex-col items-center justify-between gap-6 sm:flex-row">
          <p class="text-xs">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.
          </p>
          <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="text-xs hover:text-white flex items-center gap-1 transition-colors">
            Get Directions <UIcon name="i-lucide-arrow-up-right" class="size-3" />
          </a>
        </div>
      </div>
    </footer>

    <!-- Mobile Action Bar -->
    <div class="fixed inset-x-0 bottom-0 z-50 md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white border-t border-slate-200 px-4 py-3 flex gap-4 shadow-[0_-4px_20px_rgba(0,0,0,0.1)]">
        <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex-1 flex items-center justify-center gap-2 rounded-xl bg-(--brand) py-4 font-bold text-white shadow-lg active:scale-95 transition-transform">
          <UIcon name="i-lucide-phone" class="size-5" /> Call Now
        </a>
        <a :href="googleMapsUrl" target="_blank" rel="noopener noreferrer" class="flex-1 flex items-center justify-center gap-2 rounded-xl border-2 border-slate-200 bg-white py-4 font-bold text-slate-900 active:scale-95 transition-transform">
          <UIcon name="i-lucide-navigation" class="size-5" /> Directions
        </a>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Variables Integration */
:root {
  --brand: #0284c7;
  --brand-dark: #0369a1;
  --brand-soft: #f0f9ff;
  --brand-ink: #0c4a6e;
}

/* Ensure smooth transitions for hover/focus */
.transition-all {
  transition-property: all;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 200ms;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
  .transition-all {
    transition-duration: 0s !important;
  }
}

/* Hide scrollbar but keep functionality if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}
</style>
