<script setup>
// Feature flag temporária: altere para false para reexibir o sistema normal.
const featureFlags = {
  sistemaDesabilitado: false,
};

import Cart from "./components/cart.vue";
import Footer from "./components/footer.vue";
</script>

<template>
  <main v-if="featureFlags.sistemaDesabilitado" class="system-paused" role="status">
    <section class="system-paused__content" aria-label="Mensagem de Natal">
      <div class="system-paused__card">
        <span class="system-paused__tree" aria-hidden="true">🎄</span>
        <h1>Feliz Natal!</h1>
        <p>Que seu Natal seja cheio de alegria, carinho e bons momentos ao lado de quem você ama.</p>
      </div>
      <p class="system-paused__thanks">Com carinho, Gold's Burger <span aria-hidden="true">♥</span></p>
    </section>
  </main>
  <!-- O sistema original permanece aqui e só fica oculto enquanto a flag estiver ativa. -->
  <template v-else>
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

.system-paused {
  box-sizing: border-box;
  position: relative;
  isolation: isolate;
  overflow: hidden;
  min-height: 100vh;
  padding: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  color: #fff;
  font-family: Barlow-SemiBold, sans-serif;
  background: radial-gradient(ellipse at 50% 42%, rgba(91, 25, 24, 0.55), transparent 58%);
}

.system-paused::before,
.system-paused::after {
  content: "";
  position: absolute;
  z-index: -1;
  width: 280px;
  height: 280px;
  border: 1px solid rgba(242, 203, 5, 0.12);
  border-radius: 50%;
}

.system-paused::before {
  top: -150px;
  left: -130px;
}

.system-paused::after {
  right: -160px;
  bottom: -160px;
}

.system-paused__logo {
  display: none;
}

.system-paused__content {
  box-sizing: border-box;
  position: relative;
  width: min(100%, 422px);
  animation: paused-card-enter 500ms ease-out both;
}

.system-paused__card {
  padding: 25px 34px 19px;
  border: 1px solid rgba(131, 91, 12, 0.65);
  border-radius: 17px;
  background: linear-gradient(135deg, rgba(57, 27, 24, 0.96), rgba(34, 29, 20, 0.96));
  box-shadow: 0 16px 45px rgba(0, 0, 0, 0.22);
}

.system-paused__card h1 {
  margin: 3px 0 7px;
  color: #ffd12f;
  font-family: Barlow-Black, sans-serif;
  font-size: 26px;
  line-height: 1.2;
}

.system-paused__tree {
  display: block;
  font-size: 28px;
}

.system-paused__card p {
  max-width: 360px;
  margin: 0 auto;
  color: #f5f0e8;
  font-size: 14px;
  line-height: 1.55;
}

.system-paused__thanks {
  margin: 20px 0 0;
  color: #e3ded7;
  font-size: 12px;
}

.system-paused__thanks span {
  color: #d85a4e;
}

@keyframes paused-card-enter {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (max-width: 480px) {
  .system-paused { padding: 20px; }
  .system-paused__card { padding: 23px 20px 19px; }
}

@media (prefers-reduced-motion: reduce) {
  .system-paused__content { animation: none; }
}
</style>
