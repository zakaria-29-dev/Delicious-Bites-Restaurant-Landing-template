<template>
  <div>
    <v-row>
      <v-col cols="6">
        <v-img src="\6.png" contain class="mrtop"></v-img>
      </v-col>
      <v-col cols="6" class="top">
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          We Are More Than
        </h1>
        <br />
        <h1 class="text-black" style="font-weight: 700; font-size: 35px">
          Multiple Service
        </h1>
        <p class="text-grey">
          Donec vitae odio quis nisl dapibus malesuada. Nullam ac aliquet <br />
          velit. Aliquam vulputate velit imperdiet dolor tempor tristique.
        </p>
        <v-row>
          <v-col cols="6">
            <v-list lines="two">
              <v-list-item
                v-for="file in files"
                :key="file.title"
                :title="file.title"
              >
                <template v-slot:prepend>
                  <v-avatar variant="outlined">
                    <v-icon color="">{{ file.icon }}</v-icon>
                  </v-avatar>
                </template>
              </v-list-item>
            </v-list>
          </v-col>
          <v-col cols="6">
            <v-list lines="two">
              <v-list-item
                v-for="folder in folders"
                :key="folder.title"
                :title="folder.title"
              >
                <template v-slot:prepend>
                  <v-avatar variant="outlined">
                    <v-icon color="">{{ folder.icon }}</v-icon>
                  </v-avatar>
                </template>
              </v-list-item>
            </v-list>
          </v-col>
        </v-row>
        <v-btn
          class="text-none mt-10 mr-5"
          color="orange"
          min-width="92"
          rounded
        >
          About US
        </v-btn>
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
  margin-top: 140px;
}
</style>
