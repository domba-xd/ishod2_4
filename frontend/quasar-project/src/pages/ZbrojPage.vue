<template>
  <div class="q-pa-md">
    <div class="q-gutter-md" style="max-width: 300px">

      <q-input v-model="broj1" label="Unesite prvi broj" />
      <q-input v-model="broj2" label="Unesite drugi broj" />

      <q-btn @click="zbroji" color="white" text-color="black" label="Zbroji" />

    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const broj1 = ref('')
const broj2 = ref('')

function zbroji() {

  console.log("Zbroj unesenih brojeva: ",Number(broj1.value)+Number(broj2.value))

}

</script>