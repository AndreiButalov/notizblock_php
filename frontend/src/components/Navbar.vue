
<template>
  <header class="header-wrapper">
    <div class="header-content">
      <div class="header-inner">
        <router-link to="/" class="brand-link">
          <div class="brand-icon">
            <img
              src="../assets/img/keep_2020q4_48dp.png"
              alt="Notizblock Logo"
            />
          </div>

          <span class="brand-name">Notizblock</span>
          <span class="brand-dot"></span>
        </router-link>

        <div class="header-label">
          Deine Gedanken. Deine Notizen.
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.header-wrapper {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 40;
  padding: 0 16px;
}

.header-content {
  max-width: 1920px;
  margin: 0 auto;
  background: #fffaf0;
  border-bottom: 1px solid rgba(12, 38, 66, 0.1);
  border-radius: 0 0 14px 14px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
}

.header-inner {
  min-height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 10px 32px;
}

.brand-link {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  transition: opacity 0.2s ease;
}

.brand-link:hover {
  opacity: 0.8;
}

.brand-icon {
  width: 38px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #f5e5ce;
  border-radius: 11px;
  transition: transform 0.2s ease;
}

.brand-link:hover .brand-icon {
  transform: rotate(-5deg) scale(1.05);
}

.brand-icon img {
  width: 27px;
  height: 27px;
  object-fit: contain;
}

.brand-name {
  color: #0c2642;
  font-size: 19px;
  font-weight: 800;
  letter-spacing: -0.6px;
}

.brand-dot {
  width: 7px;
  height: 7px;
  background: #e9a23b;
  border-radius: 50%;
  align-self: flex-start;
  margin-top: 8px;
}

.header-label {
  color: #94a3b8;
  font-size: 13px;
  font-weight: 500;
  letter-spacing: 0.2px;
}

@media (max-width: 600px) {
  .header-inner {
    padding: 10px 18px;
  }

  .header-label {
    display: none;
  }
}
</style>
