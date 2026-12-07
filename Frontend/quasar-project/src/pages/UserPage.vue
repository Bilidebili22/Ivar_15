<template>
  <q-page class="flex flex-center">
    <q-form class="q-gutter-md">
    <q-input
      filled
      v-model="name"
      label="Your name *"
      hint="Name"
      lazy-rules
      :rules="[val => (val && val.length > 0) || 'Please type something']"
    />
    <q-input
      filled
      v-model="surname"
      label="Your surname *"
      hint="Surname"
      lazy-rules
      :rules="[val => (val && val.length > 0) || 'Please type something']"
    />

    <div>
      <q-btn label="Submit" type="submit" color="primary" @click="onSubmit"/>
    </div>
  </q-form>
  </q-page>
</template>

<script setup>
import { useQuasar } from 'quasar'
import { ref } from 'vue'

const $q = useQuasar()

const name = ref(null)
const surname = ref(null)

function onSubmit() {
console.log('Uneseni podatci:')
console.log('ime:', name.value)
console.log('prezime:', surname.value)
}
</script>
