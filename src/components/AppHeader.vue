<template>
  <v-app-bar flat class="px-16" color="transparent" scroll-behavior="hide">
    <v-icon class="mdi mdi-food-fork-drink" color="orange"></v-icon>
    <v-app-bar-title>Bites</v-app-bar-title>
    <v-spacer></v-spacer>
    <v-tabs
      v-model="tab"
      align-tabs="center"
      color="orange"
      v-for="(link, i) in links"
      :key="i"
    >
      <v-tab :value="i + 1" class="text-none">{{ link }}</v-tab>
    </v-tabs>
    <v-btn
      icon="mdi mdi-shopping-outline"
      variant="outlined"
      class="x-small ml-4 text-black"
      color="orange"
    ></v-btn>
    <v-btn
      class="text-none ml-2 text-black"
      style="background-color: orange"
      min-width="92"
      rounded
      variant="outlined"
    >
      Reserve Table
    </v-btn>
  </v-app-bar>
</template>
<script setup>
const links = ["About US", "Menu", "Reviews", "Blog", "Contacts"];
</script>
<script>
export default {
  data: () => ({
    tab: null,
  }),
};
</script>
<style>
.CG {
  margin-top: 100px;
}
.CT {
  margin-left: 150px;
}
</style>
