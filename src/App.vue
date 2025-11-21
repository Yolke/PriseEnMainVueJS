<template>
  <div>
    <HelloWorld :user="user" />

    <div
      v-if="user.age > 15"
    > 
      Mon âge 
    </div> 
    <div
      v-else>
      else
    </div>


    <input type="text" v-model="user.name" @input="display" />
    <input type="text" v-model="user.age" @change="display" />
  </div>
</template>

<script setup>
import HelloWorld from "./components/HelloWorld.vue";
import { reactive } from 'vue';

const user = reactive({
  name:"Jérémy",
  age:12
});

const display = () => {
  console.log(user);
}

display()
</script>




<style scoped>

</style>
