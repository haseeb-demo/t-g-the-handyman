<script setup lang="ts">
/**
 * T.G. The Handyman | Fresno, CA
 * Professionally designed landing page for local handyman services.
 */

definePageMeta({
  colorMode: 'light'
})

// Data source
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive data access
const b = computed(() => live.value || null)

// --- Helper Functions ---
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

function formatPhone(phone: string) {
  return phone.replace(/[^\d+]/g, '')
}

// --- Business Derived State ---
const businessName = computed(() => cleanString(b.value?.title) || 'T.G. The Handyman')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Handyman Services')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const addressString = computed(() => {
  const addr = b.value?.complete_address
  if (!addr) return cleanString(b.value?.address)
  return [addr.street, addr.city, addr.state, addr.postal_code].filter(Boolean).join(', ')
})

// --- Navigation ---
const isMenuOpen = ref(false)
const navLinks = [
  { name: 'Services', href: '#services' },
  { name: 'About', href: '#about' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// --- Opening Hours Logic ---
const today = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

// --- Reviews Logic ---
const allReviews = computed(() => {
  const main = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...main, ...ext]
  const unique = new Map()
  combined.forEach(r => {
    if (r?.review_id && !unique.has(r.review_id)) {
      unique.set(r.review_id, r)
    }
  })
  return Array.from(unique.values())
    .filter(r => cleanString(r?.Description || r?.text_original))
    .slice(0, 6)
})

// --- Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = cleanString(b.value?.emails?.[0]) || 'tgthehandyman@gmail.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name} - Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO & Metadata ---
const seoTitle = computed(() => `${businessName.value} | Reliable ${businessCategory.value} in ${city.value}`)
const seoDesc = computed(() => `Need professional home repairs? ${businessName.value} provides expert ${businessCategory.value.toLowerCase()} services in ${city.value}, CA. Prompt, knowledgeable, and fair pricing.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDesc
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

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, hours]) => ({
      dayOfWeek: day,
      opens: hours?.[0]?.split('–')?.[0],
      closes: hours?.[0]?.split('–')?.[1]
    }))
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--brand-soft) selection:text-(--brand-ink)"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex-shrink-0 flex items-center gap-2">
            <div class="bg-(--brand) p-2 rounded-lg text-white">
              <UIcon name="i-lucide-wrench" class="size-5 sm:size-6" />
            </div>
            <span class="text-lg sm:text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors"
            >
              {{ link.name }}
            </a>
            <UButton 
              v-if="b?.phone"
              :to="`tel:${formatPhone(b.phone)}`" 
              color="primary" 
              class="bg-(--brand) hover:bg-(--brand-dark)"
            >
              Call {{ b.phone }}
            </UButton>
          </nav>

          <!-- Mobile Toggle -->
          <button 
            @click="isMenuOpen = !isMenuOpen"
            class="md:hidden p-2 text-slate-600 outline-hidden"
            aria-label="Toggle menu"
            :aria-expanded="isMenuOpen"
          >
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Nav Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href"
              @click="isMenuOpen = false"
              class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md"
            >
              {{ link.name }}
            </a>
            <div class="pt-4">
              <UButton 
                v-if="b?.phone"
                :to="`tel:${formatPhone(b.phone)}`" 
                block 
                size="lg"
                class="bg-(--brand) hover:bg-(--brand-dark)"
              >
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 sm:pt-20 sm:pb-32 lg:pt-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-12 lg:gap-16 items-center">
            <div class="lg:col-span-7">
              <UBadge variant="subtle" class="mb-6 bg-(--brand-soft) text-(--brand-ink) border-(--brand-soft)">
                Trusted {{ businessCategory }} in {{ city }}
              </UBadge>
              <h1 class="text-4xl sm:text-6xl font-extrabold text-slate-900 tracking-tight text-pretty mb-6">
                Professional Home Repairs & <span class="text-(--brand-ink)">Maintenance</span>
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 leading-relaxed text-pretty mb-10 max-w-2xl">
                Providing prompt, knowledgeable, and reliable service to Fresno homeowners. From plumbing repairs to electrical installations, we get the job done right.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-10">
                <UButton 
                  size="xl" 
                  to="#contact" 
                  class="bg-(--brand) hover:bg-(--brand-dark) px-8"
                >
                  Get a Free Estimate
                </UButton>
                <UButton 
                  v-if="b?.phone"
                  size="xl" 
                  variant="outline" 
                  :to="`tel:${formatPhone(b.phone)}`" 
                  class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8"
                >
                  <UIcon name="i-lucide-phone" class="mr-2" />
                  {{ b.phone }}
                </UButton>
              </div>

              <div v-if="b?.review_rating" class="flex items-center gap-4">
                <div class="flex items-center text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.floor(b.review_rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5" />
                </div>
                <span class="text-sm text-slate-500">
                  <strong class="text-slate-900">{{ b.review_rating }} / 5</strong> based on {{ b.review_count }} reviews
                </span>
              </div>
            </div>

            <div class="mt-12 lg:mt-0 lg:col-span-5 relative">
              <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-slate-100 border-8 border-white">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail" 
                  :alt="businessName"
                  class="w-full h-full object-cover"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <img 
                  v-else
                  src="https://images.unsplash.com/photo-1581578731522-9b7d7b89751e?q=80&w=1000&auto=format&fit=crop"
                  alt="Handyman working"
                  class="w-full h-full object-cover"
                />
              </div>
              <!-- Floating Badge -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block">
                <div class="flex items-center gap-4">
                  <div class="bg-emerald-100 text-emerald-600 p-3 rounded-xl">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Guaranteed Service</p>
                    <p class="text-sm text-slate-500">Professional & Clean</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Decorative Background Element -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-96 bg-(--brand-soft) rounded-full blur-3xl opacity-50 -z-10"></div>
      </section>

      <!-- Highlights / Quick Facts -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-sm text-slate-500 mb-1">Service Area</p>
              <p class="font-bold text-slate-900">{{ city }}, CA</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-sm text-slate-500 mb-1">Availability</p>
              <p class="font-bold text-slate-900">Mon - Fri</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-sm text-slate-500 mb-1">Category</p>
              <p class="font-bold text-slate-900">Home Repairs</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-sm text-slate-500 mb-1">Customer Rating</p>
              <p class="font-bold text-slate-900">{{ b?.review_rating || '5.0' }} Stars</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">How We Can Help</h2>
            <p class="text-slate-600 max-w-2xl mx-auto">
              We specialize in the small to medium-sized repairs that keep your home functioning perfectly. No job is too small for professional attention.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service 1: Plumbing -->
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow group">
              <div class="bg-blue-50 text-blue-600 size-12 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-droplets" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Plumbing Repairs</h3>
              <p class="text-slate-600 leading-relaxed">
                Fixing leaky faucets, outdoor spigots, and basic plumbing maintenance. As noted by our customers, we provide reliable solutions for faucet replacements and leak prevention.
              </p>
            </div>

            <!-- Service 2: Electrical -->
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow group">
              <div class="bg-amber-50 text-amber-600 size-12 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-zap" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Electrical Installations</h3>
              <p class="text-slate-600 leading-relaxed">
                Professional installation of ceiling fans, light fixtures, and basic electrical upgrades. We ensure every installation is secure and functioning correctly.
              </p>
            </div>

            <!-- Service 3: Maintenance -->
            <div class="p-8 bg-white border border-slate-100 rounded-2xl shadow-xs hover:shadow-md transition-shadow group">
              <div class="bg-emerald-50 text-emerald-600 size-12 rounded-xl flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon name="i-lucide-home" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">Home Maintenance</h3>
              <p class="text-slate-600 leading-relaxed">
                Prompt and knowledgeable help with general home upkeep. Whether it's a holiday or a regular weekday, we strive to be there when you need repairs most.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-24 items-center">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold mb-8">Professional. Knowledgeable. <span class="text-(--brand-soft)/30 text-white/90">Reliable.</span></h2>
              <div class="space-y-6 text-slate-400 text-lg">
                <p>
                  At <strong class="text-white">{{ businessName }}</strong>, we understand that finding a trustworthy professional for home repairs can be challenging. Led by Travis, our team is committed to providing service that is both prompt and thorough.
                </p>
                <p>
                  We don't just fix the problem; we believe in educating our customers. Whether we're replacing a faucet or installing a fan, we take the time to show you how to maintain your home's components to prevent future issues.
                </p>
                <ul class="space-y-4 pt-4">
                  <li v-for="item in ['Prompt scheduling & communication', 'Knowledgeable & friendly service', 'Complete cleanup after every job', 'Fair and transparent pricing']" :key="item" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="text-emerald-400 size-5 shrink-0" />
                    <span class="text-slate-300">{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="mt-16 lg:mt-0 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl bg-slate-800 overflow-hidden">
                   <img src="https://images.unsplash.com/photo-1621905251918-48416bd8575a?q=80&w=500&auto=format&fit=crop" alt="Home Repair Detail" class="w-full h-full object-cover opacity-60" />
                </div>
                <div class="aspect-square rounded-2xl bg-(--brand) p-8 flex flex-col justify-end">
                  <p class="text-4xl font-bold mb-1">100%</p>
                  <p class="text-sm font-medium text-white/80">Service Satisfaction</p>
                </div>
              </div>
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl bg-slate-800 flex items-center justify-center border border-slate-700">
                  <div class="text-center">
                    <p class="text-4xl font-bold mb-1">4.1</p>
                    <p class="text-sm font-medium text-slate-500 uppercase tracking-widest">Rating</p>
                  </div>
                </div>
                <div class="aspect-square rounded-2xl bg-slate-800 overflow-hidden">
                  <img src="https://images.unsplash.com/photo-1595844414821-7096fb00877a?q=80&w=500&auto=format&fit=crop" alt="Tools" class="w-full h-full object-cover opacity-60" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 scroll-mt-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-16 gap-6">
            <div class="max-w-2xl">
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-4">What Our Clients Say</h2>
              <p class="text-slate-600">We take pride in our work and it shows in the feedback from the Fresno community.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-xs border border-slate-100 flex items-center gap-6">
              <div class="text-center">
                <p class="text-3xl font-bold text-slate-900">{{ b?.review_rating || '4.1' }}</p>
                <div class="flex text-amber-400 mt-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                </div>
              </div>
              <div class="h-10 w-px bg-slate-200"></div>
              <div>
                <p class="text-sm font-medium text-slate-900">{{ b?.review_count || '9' }} Total Reviews</p>
                <p class="text-xs text-slate-500">Verified Customer Feedback</p>
              </div>
            </div>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in allReviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs flex flex-col"
            >
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="md" 
                  class="bg-slate-100"
                />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="flex text-amber-400 mb-4">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star'" :class="['size-4', i <= review.Rating ? 'fill-current' : 'opacity-20']" />
              </div>
              <p class="text-slate-600 italic leading-relaxed line-clamp-6">
                "{{ review.Description || review.text_original }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
          </div>
          
          <div class="space-y-4">
            <details class="group bg-white border border-slate-200 rounded-xl overflow-hidden" open>
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold text-slate-900 hover:bg-slate-50 transition-colors">
                What kind of jobs do you handle?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We handle a wide variety of home maintenance and small repair tasks, including faucet replacements, outdoor leak repairs, ceiling fan installations, and general home upkeep.
              </div>
            </details>

            <details class="group bg-white border border-slate-200 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold text-slate-900 hover:bg-slate-50 transition-colors">
                What are your service hours?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                We are open Monday through Friday from 7:00 AM to 6:00 PM. We are closed on Saturdays and Sundays.
              </div>
            </details>

            <details class="group bg-white border border-slate-200 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold text-slate-900 hover:bg-slate-50 transition-colors">
                Where are you located?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Our home base is in Fresno, CA at 551 E El Paso Ave. We serve the greater Fresno area with prompt and reliable home services.
              </div>
            </details>

            <details class="group bg-white border border-slate-200 rounded-xl overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none font-bold text-slate-900 hover:bg-slate-50 transition-colors">
                Do you offer free estimates?
                <UIcon name="i-lucide-chevron-down" class="group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600">
                Yes! We encourage you to contact us via our phone or website form to discuss your project needs and receive a fair estimate for our services.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Form -->
            <div id="contact" class="scroll-mt-24">
              <h2 class="text-3xl font-bold text-slate-900 mb-4">Request a Service</h2>
              <p class="text-slate-600 mb-8">Send us your project details and we'll get back to you during our business hours.</p>
              
              <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm">
                <form @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                      <input 
                        id="name" 
                        type="text" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                      <input 
                        id="email" 
                        type="email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      type="tel" 
                      v-model="form.phone" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">How can we help?</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Please describe the repairs you need..."
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all resize-none"
                    ></textarea>
                  </div>

                  <div>
                    <UButton 
                      type="submit" 
                      size="xl" 
                      block 
                      class="bg-(--brand) hover:bg-(--brand-dark) py-4"
                      :loading="formStatus === 'sending'"
                    >
                      Prepare Email Enquiry
                    </UButton>
                    <p class="mt-4 text-xs text-slate-500 text-center">
                      <UIcon name="i-lucide-info" class="mr-1" />
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 bg-emerald-50 border border-emerald-100 rounded-xl text-emerald-800 text-sm animate-in fade-in slide-in-from-bottom-4" aria-live="polite">
                    <strong>Email application opened.</strong> If it did not open, please contact us directly at <a :href="`mailto:${b?.emails?.[0] || 'tgthehandyman@gmail.com'}`" class="underline font-bold">{{ b?.emails?.[0] || 'tgthehandyman@gmail.com' }}</a>.
                  </div>
                </form>
              </div>
            </div>

            <!-- Map & Contact Info -->
            <div class="flex flex-col">
              <div class="bg-white p-8 rounded-3xl border border-slate-100 shadow-sm mb-8">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Contact Information</h3>
                <div class="space-y-6">
                  <div class="flex gap-4">
                    <div class="bg-(--brand-soft) text-(--brand-ink) p-3 rounded-xl size-12 shrink-0 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Our Location</p>
                      <p class="text-slate-600">{{ addressString }}</p>
                      <UButton 
                        variant="link" 
                        size="xs" 
                        class="p-0 mt-1 text-(--brand-ink)"
                        :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressString)}`"
                        target="_blank"
                      >
                        Get Directions
                      </UButton>
                    </div>
                  </div>

                  <div class="flex gap-4" v-if="b?.phone">
                    <div class="bg-(--brand-soft) text-(--brand-ink) p-3 rounded-xl size-12 shrink-0 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-900">Phone</p>
                      <p class="text-slate-600">{{ b.phone }}</p>
                      <p class="text-xs text-slate-500">Available Mon-Fri, 7 AM - 6 PM</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Iframe -->
              <div class="grow min-h-[300px] rounded-3xl overflow-hidden border border-slate-200 shadow-sm relative grayscale">
                <iframe
                  class="absolute inset-0 w-full h-full"
                  frameborder="0"
                  scrolling="no"
                  marginheight="0"
                  marginwidth="0"
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(addressString)}&t=&z=14&ie=UTF8&iwloc=&output=embed`"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 pb-16 border-b border-white/10">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <UIcon name="i-lucide-wrench" class="size-6 text-(--brand-soft)" />
              <span class="text-2xl font-bold tracking-tight">{{ businessName }}</span>
            </div>
            <p class="text-slate-400 max-w-sm mb-6">
              Your reliable partner for home maintenance and small repairs in Fresno, California. Providing prompt, knowledgeable service with fair pricing since 2017.
            </p>
            <div class="flex gap-4">
              <!-- No socials in JSON, omit generic icons -->
            </div>
          </div>
          
          <div>
            <h4 class="font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6">Working Hours</h4>
            <ul class="space-y-2 text-slate-400 text-sm">
              <li v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between" :class="{ 'text-white font-bold': day === today }">
                <span>{{ day }}</span>
                <span>{{ hours?.[0] }}</span>
              </li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-slate-500 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>Fresno, California</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div 
      v-if="b?.phone"
      class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 z-40 pb-[calc(1rem+env(safe-area-inset-bottom))]"
    >
      <div class="flex gap-3">
        <UButton 
          block 
          size="xl" 
          class="bg-(--brand) hover:bg-(--brand-dark) grow flex-1"
          :to="`tel:${formatPhone(b.phone)}`"
        >
          <UIcon name="i-lucide-phone" class="mr-2" />
          Call Now
        </UButton>
        <UButton 
          size="xl" 
          variant="outline" 
          class="border-slate-200 text-slate-700 shrink-0"
          :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(addressString)}`"
          target="_blank"
          aria-label="Get Directions"
        >
          <UIcon name="i-lucide-navigation" />
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth focus rings */
:focus-visible {
  @apply outline-none ring-2 ring-(--brand) ring-offset-2;
}

/* Star visualization fallback */
.fill-current {
  fill: currentColor;
}
</style>
