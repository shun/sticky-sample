<template>
  <v-container class="d-flex flex-column align-center pt-10 px-6" style="min-height: 100%;">
    <div class="text-h6 mb-10">ようこそ、田中 一郎さん</div>

    <div class="w-100 mb-6">
      <div class="font-weight-bold mb-2 text-body-1">部門</div>
      <v-select
        variant="outlined"
        density="compact"
        hide-details
        bg-color="white"
        :items="['食品', '雑貨', '衣料']"
        menu-icon="mdi-chevron-down"
      ></v-select>
      <div class="text-red text-caption mt-1">部門を選択してください</div>
    </div>

    <div class="w-100 mb-10">
      <div class="font-weight-bold mb-2 text-body-1">店舗コード</div>
      <v-text-field
        variant="outlined"
        density="compact"
        hide-details
        bg-color="white"
      ></v-text-field>
      <div class="text-red text-caption mt-1">店舗コードを入力してください</div>
    </div>

    <v-btn
      block
      color="grey-darken-3"
      size="x-large"
      class="mb-10 font-weight-bold"
      rounded="0"
    >
      棚卸開始
    </v-btn>

    <!-- Dummy content for scrolling -->
    <div class="w-100 text-center text-grey-lighten-1">
      <p class="mb-4">▼ スクロール確認用 ▼</p>
      <p v-for="n in 15" :key="n" class="mb-4">サンプルテキスト {{ n }}</p>
    </div>
  </v-container>
</template>

<script lang="ts" setup>
  //
</script>
