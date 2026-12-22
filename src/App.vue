<script setup>
import PlaceCard from './components/PlaceCard.vue'
</script>

<template>
  <div class="page">
    <main class="container">
      <header class="hero">
        <p class="subtitle">NAN THAILAND</p>
        <h1>ที่เที่ยวในจังหวัดน่าน</h1>
        <p class="author">จัดทำโดย จักรพงศ์ ไชยา</p>
      </header>

      <section class="places-grid">
        <div class="place-item">
          <div class="icon">🛕</div>
          <div>
            <h2>วัดภูมินทร์</h2>
            <p>ชมภาพจิตรกรรมฝาผนัง "ปู่ม่านย่าม่าน" กระซิบรักบันลือโลก</p>
          </div>
        </div>

        <div class="place-item">
          <div class="icon">🌌</div>
          <div>
            <h2>ดอยเสมอดาว</h2>
            <p>จุดชมทะเลหมอกยามเช้าและดูดาวเต็มฟ้าในตอนกลางคืน</p>
          </div>
        </div>

        <div class="place-item">
          <div class="icon">🧂</div>
          <div>
            <h2>บ่อเกลือ</h2>
            <p>เรียนรู้ภูมิปัญญาการต้มเกลือสินเธาว์บนภูเขาหนึ่งเดียวในโลก</p>
          </div>
        </div>
      </section>

      <PlaceCard />
    </main>
  </div>
</template>

<style scoped>
.page {
  min-height: 100vh;
  background: linear-gradient(180deg, #f0f7f4 0%, #e4efe9 100%);
  padding: 3rem 1.25rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #1f2937;
  box-sizing: border-box;
}

.container {
  max-width: 680px;
  margin: 0 auto;
  background: #ffffff;
  border-radius: 24px;
  padding: 2.5rem 2rem;
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.06);
}

.hero {
  text-align: center;
  margin-bottom: 2rem;
}

.subtitle {
  margin: 0 0 0.5rem;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 2px;
  color: #2d6a4f;
}

.hero h1 {
  margin: 0;
  font-size: 2.2rem;
  color: #1b4332;
}

.author {
  display: inline-block;
  margin: 0.75rem 0 0;
  padding: 0.35rem 1rem;
  border-radius: 999px;
  background: #edf6f1;
  color: #2d6a4f;
  font-size: 0.9rem;
  font-weight: 500;
}

.places-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.place-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1.1rem 1.25rem;
  border-radius: 14px;
  background: #f8faf9;
  border: 1px solid #e2ece7;
  transition: transform 0.2s ease, border-color 0.2s ease;
}

.place-item:hover {
  transform: translateX(4px);
  border-color: #52b788;
}

.icon {
  font-size: 2rem;
  width: 52px;
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  flex-shrink: 0;
}

.place-item h2 {
  margin: 0 0 0.25rem;
  font-size: 1.15rem;
  color: #1b4332;
}

.place-item p {
  margin: 0;
  font-size: 0.9rem;
  color: #4b5563;
  line-height: 1.5;
}

@media (max-width: 480px) {
  .container {
    padding: 1.75rem 1.25rem;
  }
  .hero h1 {
    font-size: 1.75rem;
  }
}
</style>