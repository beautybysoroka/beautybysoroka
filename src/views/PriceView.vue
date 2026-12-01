<script setup lang="ts">
import { ref, computed } from 'vue'
import {useDictionaryStore} from "@/utils/dictionary/dictionary";
import {storeToRefs} from "pinia";

type Currency = 'dkk' | 'euro'

const currentCurrency = ref<Currency>('dkk')

const dictStore = useDictionaryStore()
const { isDanish, dict } = storeToRefs(dictStore)

const bridalPackages = [
  { title: 'The Grace', en: 'Bridal makeup and hairstyling · up to 3 hours', da: 'Brudemakeup og hårstyling · op til 3 timer', dkk: 3200, euro: 430 },
  { title: 'The Atelier', en: 'Up to 3 hours on the wedding day + bridal trial', da: 'Op til 3 timer på bryllupsdagen + prøvemakeup og -hårstyling', dkk: 5500, euro: 730 },
  { title: 'The Harmony', en: 'Makeup and hairstyling for the bride and one guest · up to 5 hours', da: 'Makeup og hårstyling til bruden og én gæst · op til 5 timer', dkk: 4700, euro: 630 },
  { title: 'The Muses', en: 'Makeup and hairstyling for the bride and two guests · up to 7 hours', da: 'Makeup og hårstyling til bruden og to gæster · op til 7 timer', dkk: 6200, euro: 830 },
  { title: 'The Icon', en: 'Up to 6 hours on the wedding day, including 3 hours of assistance. Bridal trial included.', da: 'Op til 6 timer på bryllupsdagen, heraf 3 timers assistance. Prøvemakeup og -hårstyling er inkluderet.', dkk: 7300, euro: 980 },
  { title: 'The Couture', en: 'Up to 9 hours on the wedding day, including up to 6 hours of assistance and a look change. Bridal trial included.', da: 'Op til 9 timer på bryllupsdagen, heraf op til 6 timers assistance og et skift af look. Prøvemakeup og -hårstyling er inkluderet.', dkk: 9000, euro: 1200 },
  {
    title: 'The Voyage',
    en: 'Up to 9 hours on the wedding day, including up to 6 hours of assistance and a look change. Makeup and hairstyling for the welcome dinner included.',
    da: 'Op til 9 timer på bryllupsdagen, heraf op til 6 timers assistance og et skift af look. Makeup og hårstyling til velkomstmiddagen er inkluderet.',
    note: { en: 'Travel and accommodation quoted separately.', da: 'Transport og ophold beregnes separat.' },
    dkk: 9000,
    euro: 1200
  }
]

const bridalServices = [
  { en: 'Additional guest — makeup & hairstyling', da: 'Ekstra gæst — makeup og hårstyling', dkk: 1700, euro: 225 },
  { en: 'Additional guest — makeup', da: 'Ekstra gæst — makeup', dkk: 950, euro: 125 },
  { en: 'Additional guest — hairstyling', da: 'Ekstra gæst — hårstyling', dkk: 950, euro: 125 },
  { en: 'Groom makeup & hairstyling', da: 'Makeup og hårstyling til brudgommen', dkk: 600, euro: 80 },
  { en: 'Additional bridal assistance (per hour)', da: 'Ekstra assistance til bruden (pr. time)', dkk: 600, euro: 80 },
  { en: 'Bridal makeup & hair trial', da: 'Prøvemakeup og -hårstyling til bruden', dkk: 3200, euro: 430 },
  { en: 'Welcome dinner — makeup & hairstyling', da: 'Velkomstmiddag — makeup og hårstyling', dkk: 3200, euro: 430 },
  { en: 'Early start · 06:00–06:59', da: 'Tidlig start · kl. 06.00–06.59', dkk: 500, euro: 70 },
  { en: 'Early start · before 06:00', da: 'Tidlig start · før kl. 06.00', dkk: 750, euro: 100 }
]

const minimumOnLocationBooking = { dkk: 3200, euro: 430 }

const priceLanguage = computed(() => isDanish.value ? 'da' : 'en')
const currencyLabel = computed(() => currentCurrency.value === 'dkk' ? 'DKK' : '€')

const makeup = {
  dkk: [
    { title: 'Makeup', price: '1500 dkk' },
    { title: 'Hairstyle', price: '1500 dkk' },
    { title: 'Makeup & hairstyle', price: '2300 dkk' }
  ],
  euro: [
    { title: 'Makeup', price: '200 €' },
    { title: 'Hairstyle', price: '200 €' },
    { title: 'Makeup & hairstyle', price: '300 €' }
  ]
}
const specialOffer = {
  dkk: [
    { title: 'Makeup + Hair', price: '1500 dkk' },
    { title: 'Photoshoot', price: 'check on the website' },
  ],
  euro: [
    { title: 'Makeup + Hair', price: '200 euro' },
    { title: 'Photoshoot', price: 'check on the website' },
  ]
}

const specialOffer_dk = {
  dkk: [
    { title: 'Makeup + Hår', price: '1500 dkk' },
    { title: 'Fotoshoot', price: 'tjek på hjemmesiden' },
  ],
  euro: [
    { title: 'Makeup + Hår', price: '200 €' },
    { title: 'Fotoshoot', price: 'tjek på hjemmesiden' },
  ]
}

const other = {
  dkk: [
    { title: 'Brows', price: '350 dkk' }
    /*,
    { title: 'Eyelashes', price: '250 dkk' }*/
  ],
  euro: [
    { title: 'Brows', price: '45 €' }
    /*,
    { title: 'Eyelashes', price: '35 €' }*/
  ]
}

const makeup_dk = {
  dkk: [
    { title: 'Makeup', price: '1500 dkk' },
    { title: 'Hårstyling', price: '1500 dkk' },
    { title: 'Makeup og hår', price: '2300 dkk' }
  ],
  euro: [
    { title: 'Makeup', price: '200 €' },
    { title: 'Hårstyling', price: '200 €' },
    { title: 'Makeup og hår', price: '300 €' }
  ]
}

const other_dk = {
  dkk: [
    { title: 'Bryn', price: '350 dkk' }
    /*,
    { title: 'Øjenvipper', price: '250 dkk' }*/
  ],
  euro: [
    { title: 'Bryn', price: '45 €' }
    /*,
    { title: 'Øjenvipper', price: '35 €' }*/
  ]
}

const currentMakeup = computed(() => isDanish.value ? makeup_dk : makeup)
const currentOther = computed(() => isDanish.value ? other_dk : other)
const special = computed(() => isDanish.value ? specialOffer_dk : specialOffer)


const changeCurrency = (currency: Currency) => { currentCurrency.value = currency }

</script>

<template>
<div class="price__wrapper small-common-wrapper">
  <div class="price__currency">
    <p @click="changeCurrency('dkk')" :class="{'price__currency_active': currentCurrency === 'dkk'}">Dkk</p>
    <p>/</p>
    <p @click="changeCurrency('euro')" :class="{'price__currency_active': currentCurrency === 'euro'}">Euro</p>
  </div>
  <h2>{{ isDanish ? 'Brudekollektion 2027' : 'The Bridal Collection 2027' }}</h2>
  <div class="price-block price-block_package" v-for="item in bridalPackages" :key="item.title">
    <div>
      <p class="price-block__title">{{ item.title }}</p>
      <p>{{ item[priceLanguage] }}</p>
      <p v-if="item.note"><em>* {{ item.note[priceLanguage] }}</em></p>
    </div>
    <p class="price-block__price">{{ item[currentCurrency] }} {{ currencyLabel }}</p>
  </div>
  <p class="price__bridal-includes">{{ isDanish
    ? 'Alle pakker inkluderer videokonsultation, tidsplan for bryllupsmorgenen, The Bridal Prelude, brudemakeup, hårstyling, kunstige vipper, hårpynt, påsætning af slør og hårpynt, Body Glow, et touch-up-kit og et instantfoto. Service på din lokation i København er inkluderet. Med The Voyage foregår stylingen på bryllupsdestinationen.'
    : 'All packages include a video consultation, wedding morning beauty timeline, The Bridal Prelude, bridal makeup, hairstyling, false lashes, hair accessories, veil and hair accessory placement, Body Glow, a touch-up kit and an instant photograph. On-location service is included within Copenhagen or at your wedding destination with The Voyage.' }}</p>
  <h2>{{ isDanish ? 'Ekstra bryllupsydelser' : 'Additional Bridal Services' }}</h2>
  <div class="price-block" v-for="item in bridalServices" :key="item.en">
    <p class="price-block__title">{{ item[priceLanguage] }}</p>
    <p class="price-block__price">{{ item[currentCurrency] }} {{ currencyLabel }}</p>
  </div>
  <div class="price-block">
    <p class="price-block__title">{{ isDanish ? 'Transport og ophold' : 'Travel & accommodation' }}</p>
    <p class="price-block__price">{{ isDanish ? 'Individuelt tilbud' : 'Individual quote' }}</p>
  </div>
  <p>{{ isDanish
    ? 'Makeup og hårstyling til gæster kan kun bookes sammen med en brudepakke.'
    : 'Guest makeup and hairstyling are available exclusively with a bridal package.' }}</p>
  <p>{{ isDanish
    ? 'Minimumspris for en separat aftale på din lokation'
    : 'Minimum booking for a separate on-location appointment' }} — {{ minimumOnLocationBooking[currentCurrency] }} {{ currencyLabel }}.</p>
  <h2>{{dict.events}}</h2>
  <div class="price-block" v-for="(price, index) in currentMakeup[currentCurrency]" :key="index">
    <p class="price-block__title">{{price.title}}</p>
    <p class="price-block__price">{{price.price}}</p>
  </div>
  <h2>{{dict.offer}}</h2>
  <p class="price__about-V">{{dict.studio_photo_shoot_with}} <a href="https://www.victoriafotograf.dk/" target="_blank">Victoria fotograf</a>
    {{dict.there_is_a}}</p>
  <div class="price-block" v-for="(price, index) in special[currentCurrency]" :key="index">
    <p class="price-block__title">{{price.title}}</p>
    <a v-if="index === 1" href="https://www.victoriafotograf.dk/investment" target="_blank" class="price-block__price price-block__price_orange">{{price.price}}</a>
    <p v-else class="price-block__title">{{price.price}}</p>
  </div>
  <h2>{{ dict.other }}</h2>
  <div class="price-block" v-for="(price, index) in currentOther[currentCurrency]" :key="index">
    <p class="price-block__title">{{price.title}}</p>
    <p class="price-block__price">{{price.price}}</p>
  </div>
</div>
</template>

<style scoped lang="scss">
.price {
  &__bridal-includes {
    font-size: 12px;
  }
  &__about-V{
    margin-bottom: 20px;
    a {
      color: #efc79b;
    }
  }
  &__currency {
    display: flex;
    grid-gap: 4px;

    &:hover { cursor: pointer }

    &_active {
      transition: .5s;
      color: #efc79b;
    }
  }
  &__wrapper {
    h2 {
      font-size: 24px;
      margin-bottom: 8px;
      text-transform: uppercase;
      margin-top: 40px;
    }
    padding: 16px;
    text-align: left;

    .price-block {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 8px;
      &_package {
        margin-bottom: 24px;

        .price-block__title {
          font-size: 18px;
          font-weight: 500;
        }
      }
      &__price {
        flex-shrink: 0;
        &_orange {
          color: #efc79b !important;
        }
      }
    }
  }
}


</style>
