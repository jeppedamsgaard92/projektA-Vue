<script setup>
import { ref, computed, watch } from 'vue'
import ScoreCounter from './ScoreCounter.vue'

const red = ref(0) //fire red's point
const green = ref(0) //leaf green's point
const viHarEnVinder = ref(false) //når der er en vinder, disables knapperne og man får en alert. Nice to have.

const diff = computed(() => red.value - green.value) //når diff er over 1, så kan der være en vinder, hvis én har over 5

const winner = computed(() => {
  if (Math.max(red.value, green.value) < 6) return null //hvis under 6, så er winner = null og wathcher logik kører ikke
  if (Math.abs(diff.value) < 2) return null //hvis forskel er mindre end 2, så er winner = null
  return diff.value > 0 ? 'red' : 'green' //ellers, hvis ingen af ovenstående returner, så kigger den om diff er positiv eller negativ, hvilket vil definere vinderen
})

const statusText = computed(() => { //vinder/uafgjort logik
  if (red.value === 11 && green.value === 11) return 'Kampen endte UAFGJORT'
  if (winner.value === 'red') return 'Team Fire Red har vundet!' 
  if (winner.value === 'green') return 'Team Leaf Green har vundet!' 
  if (diff.value > 0) return 'Status: Team Fire Red fører'
  if (diff.value < 0) return 'Status: Team Leaf Green fører'
  return 'Status: Uafgjort'
})

function reset() { //reset 
  red.value = 0
  green.value = 0
  viHarEnVinder.value = false
}

function addRed() { 
    if (!viHarEnVinder.value) red.value++ 
}
function addGreen() { 
    if (!viHarEnVinder.value) green.value++ 
}

watch(winner, (w) => { //watcher winner. når den er null, altså !w, så returner den. når w er red eller green, så køres alert og spillet resettes automatisk.
  if (!w) return
  viHarEnVinder.value = true
  setTimeout(() => {
    alert('Spillet er slut. Spil igen?')
    reset()
  }, 1000)
})
</script>

<template>
  <div class="board">
    <ScoreCounter team="Team Fire Red" :score="red" :disabled="viHarEnVinder" @add-point="addRed" bgColor="salmon"/>
    <ScoreCounter team="Team Leaf Green" :score="green" :disabled="viHarEnVinder" @add-point="addGreen" bgColor="lightGreen"/>
  </div>

  <p>{{ statusText }}</p>
  <button @click="reset">Reset</button>
</template>

<style scoped>
.board { display: flex; gap: 10px; align-items: flex-start; }
</style>