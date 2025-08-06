<template>
  <div>
    <v-row>
      <v-col cols="6" class="top">
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          Do you have any Dinner
        </h1>
        <br />
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          Plan Today Reserve
        </h1>
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          Your table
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
          Make Reservation
        </v-btn>
      </v-col>
      <v-col cols="6">
        <v-img src="\7.png" contain class="mrtop"></v-img>
      </v-col>
    </v-row>
  </div>
</template>
<script>
export default {
  data: () => ({
    files: [
      {
        icon: "mdi mdi-account-badge-outline",
        title: "Online Order",
      },
      {
        icon: "mdi mdi-room-service-outline",
        title: "24/7 Service",
      },
      {
        icon: "mdi mdi-silverware-clean",
        title: "Clean Kitchen",
      },
    ],
    folders: [
      {
        icon: "mdi mdi-floor-plan",
        title: "Pre-Reservation",
      },
      {
        icon: "mdi mdi-leaf-circle-outline",
        title: "Organized Foodies Place",
      },
      {
        icon: "mdi mdi-chef-hat",
        title: "Super Chefs",
      },
    ],
  }),
};
</script>
<style scoped>
.top {
  margin-top: 200px;
}
</style>
