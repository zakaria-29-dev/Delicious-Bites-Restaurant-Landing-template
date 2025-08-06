<template>
  <div style="height: 400px; width: 100%">
    <v-row>
      <v-col cols="5" class="CG">
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          We Serve The Test
        </h1>
        <br />
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          You Love
        </h1>
        <p class="text-grey">
          Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet <br />
          velit. Aliquam vulputate velit imperdiet dolor tempor tristique.
        </p>
        <v-btn
          class="text-none mt-10 mr-5"
          color="orange"
          min-width="92"
          rounded
        >
          Explore food
        </v-btn>
        <v-btn
          prepend-icon="mdi mdi-magnify"
          class="text-none mt-10"
          color="grey"
          min-width="92"
          variant="outlined"
          rounded
        >
          Search
        </v-btn>
      </v-col>
      <v-col cols="7">
        <v-row>
          <v-col cols="5" class="ml-16">
            <v-img src="\1.webp" contain class="mrtop"></v-img>
          </v-col>
          <v-col cols="2">
            <v-card class="mx-auto mrtop" max-width="300" flat="" transparent>
              <v-list v-for="(item, i) in items" :key="i">
                <v-chip v-bind="props" link pill>
                  <v-avatar start>
                    <v-img :src="item.img"></v-img>
                  </v-avatar>

                  {{ item.name }}
                </v-chip>
              </v-list>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </div>
</template>
<script setup></script>
<script>
export default {
  data: () => ({
    tab: null,
    items: [
      {
        name: "Dishes",
        img: "1.png",
      },
      {
        name: "Dessert",
        img: "2.webp",
      },
      {
        name: "Drinks",
        img: "3.png",
      },
      {
        name: "Platter",
        img: "3.webp",
      },
      {
        name: "Snacks",
        img: "2.png",
      },
    ],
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
.mrtop {
  margin-top: 100px;
}
</style>
