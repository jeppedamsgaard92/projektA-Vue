<script setup>

const props = defineProps({
    team: {
        type: String,
        required: true
    },
    score: {
        type: Number,
        required: true
    },
    bgColor: {
        type: String
    },
    disabled: { //tilføjes af UI hensyn. Det er lidt nice at spillet bare afsluttes af sig selv, når det er slut.
        type: Boolean,
        default: false
    }
})

const emit = defineEmits(['add-point']) //emitter onClick til parent, så den kan holde styr på spil-logik
</script>

<template>
    <div class="card" :style="{ '--bg': props.bgColor }">
        <p>{{ props.team }}</p>
        <p>{{ props.score }}</p>

        <button :disabled="props.disabled" @click="emit('add-point')">Tildel +1 point</button>
    </div>
</template>

<style scoped>
.card {
    border: 1px solid #000;
    display: flex;
    flex-direction: column;
    align-items: center;
    padding: 10px;
    background-color: var(--bg);
    width: 10rem;
}
</style>