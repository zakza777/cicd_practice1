<template>
  <div class="featured-card">
    <span class="badge">✨ แนะนำห้ามพลาด</span>
    <h3>อุทยานแห่งชาติดอยภูคา</h3>
    <p>
      สัมผัสทะเลหมอก ชมดอกชมพูภูคา และขับรถชมวิวโค้งเลข 3 กับถนนลอยฟ้าที่สวยที่สุดแห่งหนึ่งของไทย
    </p>
  </div>
</template>

<style scoped>
.featured-card {
  margin-top: 2rem;
  padding: 1.5rem;
  border-radius: 16px;
  background: linear-gradient(135deg, #1b4332 0%, #2d6a4f 100%);
  color: #ffffff;
  box-shadow: 0 10px 25px rgba(27, 67, 50, 0.2);
  text-align: left;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.featured-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 14px 30px rgba(27, 67, 50, 0.28);
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.2);
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 0.75rem;
}

.featured-card h3 {
  margin: 0 0 0.5rem;
  font-size: 1.4rem;
}

.featured-card p {
  margin: 0;
  font-size: 0.95rem;
  line-height: 1.6;
  color: #e9f5ee;
}
</style>