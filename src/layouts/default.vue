<template>
  <v-app-bar color="white" elevation="1" density="default">
    <v-spacer></v-spacer>
    <v-app-bar-title class="text-center font-weight-bold" style="min-width: 100px;">設定</v-app-bar-title>
    <v-spacer></v-spacer>
    <template v-slot:append>
      <v-btn color="red" variant="flat" size="small" class="text-white mr-2">サインアウト</v-btn>
    </template>
  </v-app-bar>

  <v-main class="bg-grey-lighten-5">
    <router-view />
  </v-main>
</template>

<script lang="ts" setup>
  //
</script>
