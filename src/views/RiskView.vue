<script setup lang="ts">
import { ref } from 'vue'
import { RouterLink } from 'vue-router'

const players = ref<any[]>([])
const show = ref<boolean>(false)

// { name: 'name', territory: 14, color: 'black' },
// { name: 'blue', territory: 14, color: 'blue' },
// { name: 'name', territory: 14, color: 'red' },
// { name: 'name', territory: 14, color: 'green' },
// { name: 'name', territory: 14, color: 'orange' },

const plus = (player: undefined | {name: string, territory: number, color: 'black' | 'blue' | 'red' | 'green' | 'orange' }) => {
  if (player != undefined) {
    player.territory++
  }
}
const minus = (player: undefined | {name: string, territory: number, color: 'black' | 'blue' | 'red' | 'green' | 'orange' }) => {
  if (player != undefined && player.territory > 0) {
    player.territory--
  }
}
const addAPlayer = (name: string = 'new player', color: string = 'black') => {
  players.value.push({ name: name, territory: 0, color: color })
  show.value = true
}
</script>

<template>
  <div class="main flex flex-col gap-8 justify-center items-center">
    <RouterLink to="/" class="back uppercase">< Home</RouterLink>
    <div class="h-[82svh] flex gap-4 justify-center items-center">
      <div
        v-if="players.length > 0"
        v-for="(player, index) in players"
        class="player text-6xl"
        :class="`${player.color}`"
      >
        <div class="flex flex-col justify-center items-center gap-1">
          <input class="input w-[90%] h-12 text-4xl" type="text" :id="`${index}-name-input`" :value="player.name" @input="e => player.name = e.target?.value">
          <select class="input w-[88%] h-12 text-3xl" name="color" :id="`${index}-color-select`" :value="player.color" @change="e => player.color = e.target?.value">
            <option value="black">black</option>
            <option value="blue">blue</option>
            <option value="red">red</option>
            <option value="green">green</option>
            <option value="orange">orange</option>
          </select>
        </div>
        <div class="flex flex-col justify-center items-center gap-16">
          <div class="flex">
            <button class="button text-4xl" @click="minus(player)">
              <font-awesome-icon icon="fa-solid fa-minus" />
            </button>
            <div class="flex flex-col h-16">
              <font-awesome-icon icon="fa-solid fa-pentagon" class="iconBackground move-icon-up" />
              <p class="relative-t-minus-24 flex justify-center items-center text-center">{{ player.territory }}</p>
            </div>
            <button class="button text-4xl" @click="plus(player)">
              <font-awesome-icon icon="fa-solid fa-plus" />
            </button>
          </div>
          <div class="flex flex-col">
            <font-awesome-icon icon="fa-solid fa-person-military-rifle" class="iconBackground" />
            <p class="relative-t-minus-15 flex justify-center items-center text-center">{{ Math.max(3, Math.floor(player.territory / 3)) }}</p>
          </div>
        </div>
      </div>
      <div v-if="players.length < 5"
        class="player special text-zinc-300 text-6xl"
        @click="addAPlayer()"
      >
        <button>
          <font-awesome-icon icon="fa-solid fa-plus" />
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
html,
body {
  margin: 0;
  padding: 0;
}

.back {
  position: absolute;
  top: calc(var(--spacing) * 4);
  left: calc(var(--spacing) * 4);
}

.player {
  height: 80svh;
  width: 16rem;
  border-radius: 2rem;
  display: flex;
  flex-direction: column;
  gap: 2rem;
  justify-content: space-around;
  align-items: center;
  background-color: var(--color-zinc-900);
}

.special:hover {
  background-color: var(--color-zinc-800);
  cursor: pointer;
}

.blue {
  color: color-mix(in srgb, var(--color-blue-500) 100%, #fff 5%);
}
.green {
  color: color-mix(in srgb, var(--color-green-500) 100%, #fff 5%);
}
.red {
  color: color-mix(in srgb, var(--color-red-500) 100%, #fff 5%);
}
.black {
  color: color-mix(in srgb, var(--color-zinc-950) 100%, #fff 0%);
}
.orange {
  color: color-mix(in srgb, var(--color-orange-500) 100%, #fff 5%);
}

.input {
  text-align: center;
  background-color: var(--color-zinc-800);
  border-radius: var(--radius-xl);
}

.input:hover {
  background-color: var(--color-zinc-700);
}

.button {
  aspect-ratio: 1/1;
  border-radius: calc(infinity * 1px);
}

.button:hover {
  background-color: color-mix(in srgb, var(--color-zinc-900) 100%, #ffffff 2%);
  cursor: pointer;
}

.btn {
  padding: calc(var(--spacing) * 4);
  color: var(--color-zinc-300);
  background-color: var(--color-zinc-800);
  width: fit-content;
  border-radius: var(--radius-xl);
}

.btn:disabled {
  color: var(--color-zinc-800);
  background-color: var(--color-zinc-900);
}

.btn:disabled:hover {
  color: var(--color-zinc-800);
  background-color: var(--color-zinc-900);
  cursor: not-allowed;
}

.btn:hover {
  background-color: var(--color-zinc-700);
  cursor: pointer;
}

.iconBackground {
  width: fit-content;
  border-radius: var(--radius-xl);
  color: var(--color-zinc-800);
  font-size: var(--text-8xl);
  line-height: var(--text-8xl--line-height);
}

.move-icon-up {
  position: relative;
  top: calc(var(--spacing) * -5);
}

.relative-t-minus-24 {
  position: relative;
  top: calc(var(--spacing) * -24);
}

.relative-t-minus-15 {
  position: relative;
  top: calc(var(--spacing) * -15);
}
</style>
