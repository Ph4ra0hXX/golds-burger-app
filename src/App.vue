<script setup>
import Cart from "./components/cart.vue";
import Footer from "./components/footer.vue";
</script>

<template>
  <router-link to="/">
    <img src="/logo.webp" id="logo" alt="logo" />
  </router-link>
  <aside class="delivery-notice" aria-label="Bairros sem entrega">
    <p class="delivery-notice__title">Um recadinho sobre as entregas 💛</p>
    <p>No momento, ainda não fazemos entregas nestes bairros:</p>
    <p class="delivery-notice__neighborhoods">
      Antônio Holanda, Arraial, São Raimundo, Zona Rural, Córrego de Areia,
      Canafístula, Ilha, Loteamento Conviver e Morros.
    </p>
    <p class="delivery-notice__thanks">Agradecemos a compreensão!</p>
  </aside>
  <Cart />
  <router-view />
  <Footer />
</template>

<style>
body {
  background-color: #141414;
  background-image: url(/fundo.webp);
  margin: 0;
}

.delivery-notice {
  box-sizing: border-box;
  width: min(90%, 560px);
  margin: -15px auto 30px;
  padding: 16px 20px;
  border: 1px solid rgba(242, 203, 5, 0.55);
  border-radius: 12px;
  background: rgba(20, 20, 20, 0.9);
  color: #fff;
  font-family: Barlow-SemiBold, sans-serif;
  text-align: center;
}

.delivery-notice p {
  margin: 5px 0;
}

.delivery-notice__title {
  color: #f2cb05;
  font-size: 18px;
}

.delivery-notice__neighborhoods {
  font-size: 14px;
  line-height: 1.5;
}

.delivery-notice__thanks {
  font-size: 14px;
}
</style>
