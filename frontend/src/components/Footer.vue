
<template>
  <footer class="footer-wrapper">
    <div class="footer-content">
      <div class="footer-inner">
        <div class="footer-brand">
          <span class="footer-dot"></span>
          <span>Notizblock</span>
        </div>

        <div class="footer-links">
          <router-link class="footer-link" to="/imprint">
            Impressum
            <span class="link-arrow">↗</span>
          </router-link>

          <router-link class="footer-link" to="/privacy_policy">
            Datenschutz
            <span class="link-arrow">↗</span>
          </router-link>
        </div>

        <div class="footer-copyright">
          © {{ new Date().getFullYear() }} Notizblock
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer-wrapper {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  z-index: 40;
  padding: 0 16px;
}

.footer-content {
  max-width: 1920px;
  margin: 0 auto;
  background: #fffaf0;
  border-top: 1px solid rgba(12, 38, 66, 0.1);
  border-radius: 14px 14px 0 0;
  box-shadow: 0 -8px 30px rgba(0, 0, 0, 0.08);
}

.footer-inner {
  min-height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 32px;
  gap: 20px;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 9px;
  color: #0c2642;
  font-weight: 800;
  font-size: 15px;
  letter-spacing: -0.3px;
}

.footer-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #e9a23b;
  box-shadow: 0 0 12px rgba(233, 162, 59, 0.4);
}

.footer-links {
  display: flex;
  align-items: center;
  gap: 32px;
}

.footer-link {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  color: #64748b;
  font-size: 13px;
  font-weight: 600;
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-link:hover {
  color: #d18a25;
}

.link-arrow {
  opacity: 0;
  transform: translate(-3px, 3px);
  transition: all 0.2s ease;
}

.footer-link:hover .link-arrow {
  opacity: 1;
  transform: translate(0, 0);
}

.footer-copyright {
  color: #94a3b8;
  font-size: 12px;
}

@media (max-width: 600px) {
  .footer-inner {
    flex-direction: column;
    gap: 12px;
    padding: 16px;
  }

  .footer-links {
    gap: 24px;
  }
}
</style>
