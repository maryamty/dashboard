<template>
  <q-page class="page-container justify-center content-center">
    <div class="column q-gutter-md items-center"  >
      <div>
        <q-icon name="shopping_cart" color="white" size="120px"/>
      </div>
      <div>
        <q-input class="input" outlined label="Username" label-color="white" color="white"/>
      </div>
      <div>
        <q-input class="input" outlined label="Password" label-color="white" color="white"/>
      </div>
      <div>
        <q-btn class="button btn-fixed-width" push color="white" text-color="primary" label="LOGIN"/>
      </div>
      <div class="text" style="color: aliceblue;">
        Forgot password?
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { mdiWhiteBalanceAuto } from '@quasar/extras/mdi-v4';


//
</script>

<style scoped lang="scss">
.page-container{
  background: $primary;
}
.input{
width: 300px;
height: 45px;
}
.button{
width: 300px;
height: 45px;
margin-top: 30px;
box-shadow: 0px 4px 4px 0px #0000004D;
}
.text{
margin-left: 200px;
}
</style>
