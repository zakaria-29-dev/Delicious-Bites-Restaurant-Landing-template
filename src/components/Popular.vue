<template>
  <div>
    <v-toolbar flat color="transparent">
      <v-toolbar-title class="text-h5" style="font-weight: 700; font-size: 35px"
        >Popular Dishes</v-toolbar-title
      >
      <v-spacer></v-spacer>

      <v-btn
        icon="mdi mdi-chevron-left"
        variant="outlined"
        class="x-small ml-4 text-black"
        color="orange"
      ></v-btn>
      <v-btn
        icon="mdi mdi-chevron-right"
        variant="outlined"
        class="x-small ml-4 text-black"
        color="orange"
      ></v-btn>
    </v-toolbar>
    <v-row>
      <v-col cols="3" v-for="(dishe, i) in dishes" :key="i" class="mt-4">
        <v-card color="transparent">
          <v-img height="100" :src="dishe.image" class="imag"></v-img>

          <v-card-item class="text-center">
            <v-card-title class="mt-2">{{ dishe.name }}</v-card-title>

            <v-card-subtitle>
              <v-rating
                :model-value="4.5"
                color="amber"
                density="compact"
                size="small"
                half-increments
                readonly
              ></v-rating>
            </v-card-subtitle>
            <v-card-subtitle>
              <span class="me-1"
                >Pasta is a type of a food typical <br />
                from an unleavened dough.</span
              >
            </v-card-subtitle>
          </v-card-item>

          <v-card-text class="mt-4 mb-2">
            <v-row align="center" class="mx-0">
              {{ dishe.money }}
              <v-spacer></v-spacer>
              <v-btn
                class="text-none text-orange"
                color=""
                min-width="92"
                rounded
                variant="outlined"
              >
                Add to cart
              </v-btn>
            </v-row>
          </v-card-text>
        </v-card>
      </v-col>
    </v-row>
  </div>
</template>
<script>
export default {
  data: () => ({
    dishes: [
      { image: "4.webp", name: "Pasta", money: "$10.00", star: "4.5" },
      { image: "5.webp", name: "Frensh frites", money: "$25.00", star: "4.1" },
      {
        image: "4.png",
        name: "Chicken Shawarma",
        money: "$15.00",
        star: "4.3",
      },
      { image: "5.png", name: "Fish Curry", money: "$23.00", star: "4.9" },
    ],
  }),
};
</script>
