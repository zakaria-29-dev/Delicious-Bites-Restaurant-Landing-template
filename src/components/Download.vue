<template>
  <div class="mt-16">
    <v-card
      flat
      color="#FFF6E7"
      class="rounded-xl mtop mbottom mx-10 pa-4"
      height="350"
    >
      <v-row>
        <v-col cols="12" xs="12" sm="6" md="7">
          <h1 class="text-black" style="font-weight: 700; font-size: 35px">
            Niver feel hungry !
          </h1>
          <br />
          <h1 class="text-black" style="font-weight: 700; font-size: 35px">
            Download our mobile app
          </h1>
          <h1 class="text-black" style="font-weight: 700; font-size: 35px">
            Enjoy delicious foods
          </h1>
          <p class="text-grey">
            Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet
            <br />
            velit. Aliquam vulputate velit imperdiet dolor tempor tristique.
          </p>
          <v-btn
            class="text-none mt-10 mb-10"
            color="orange"
            min-width="92"
            rounded
          >
            <v-icon>fab fa-apple</v-icon>
            Apple Store
          </v-btn>
          <v-btn
            class="text-none mt-10 mb-10 ml-5"
            color="orange"
            min-width="92"
            rounded
          >
            <v-icon>fab fa-google-play</v-icon>
            Google Play
          </v-btn>
        </v-col>
        <v-col cols="12" xs="12" sm="12" md="5">
          <v-card class="mt-n16 ml-16" variant="" flat height="450" width="200">
            <v-img src="\11.png" contain class="mrtop"></v-img>
          </v-card>
        </v-col>
      </v-row>
    </v-card>
  </div>
</template>
<style scoped></style>
