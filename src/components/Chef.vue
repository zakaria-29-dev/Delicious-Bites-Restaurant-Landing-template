<template>
  <div>
    <v-toolbar flat color="transparent">
            <v-toolbar-title class="text-h5" style="font-weight: 700; font-size: 35px">Meet Our Chefs</v-toolbar-title>
            <v-spacer></v-spacer>

             <v-btn icon="mdi mdi-chevron-left"   variant="outlined" class="x-small ml-4 text-black" color="orange"></v-btn>
             <v-btn icon="mdi mdi-chevron-right"   variant="outlined" class="x-small ml-4 text-black" color="orange"></v-btn>
          </v-toolbar>
          <v-row>
            <v-col cols="3" v-for="(chef, i) in chefs" :key="i" class="mt-4">
          <v-card>
            <v-img
              class="bg-grey-lighten-2"
              height="300"
              :src="chef.img"
              cover
            ></v-img>
            <v-card-title class="text-h6">
                   {{ chef.title }}
            </v-card-title>
          </v-card>

            </v-col>
          </v-row>

  </div>
</template>
<script>
export default {
  data: () => ({
  chefs : [
    { img: "8.png", title: "Savannah Nguyen"},
    { img: "6.webp", title: "Esther Howard"},
    { img: "9.png", title: "Marvin Mckinney"},
    { img: "10.png", title: "ALbert Flores"},
]

  }),
};
</script>
