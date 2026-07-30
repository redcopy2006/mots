<template>
  <h4 v-if="texte">
    {{ texte.length }}
  </h4>
</template>


<script setup>
import { onMounted, ref } from 'vue';

const texte=ref(null)

onMounted(()=>{
  fetch("french.txt").then(a=>a.text()).then(r=>{
    const list=ref(r.split("\n").filter(a=>!a.includes("-") && a.length>=3))
    texte.value =list.value.map((e,i)=>({id:i+1,contenu:e}))
  })
})
</script>