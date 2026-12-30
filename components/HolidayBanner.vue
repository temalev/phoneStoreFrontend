<template>
  <div
    class="holiday-banner"
    role="region"
    aria-label="Объявление о работе магазина"
  >
    <div class="holiday-banner__inner">
      <div class="holiday-banner__text">
        <p class="holiday-banner__title">Уважаемые покупатели!</p>
        <p class="holiday-banner__desc">
          Мы ушли на каникулы,
          <span class="holiday-banner__accent">заказы через сайт не принимаем</span>.
          Для уточнения возможности заказа обращайтесь в поддержку в Telegram, во время
          праздников отвечаем с большими задержками, спасибо за понимание.
        </p>
      </div>

      <a
        href="https://t.me/Rk_tech_support"
        target="_blank"
        rel="noopener noreferrer"
        class="holiday-banner__cta"
      >
        <svg
          class="holiday-banner__tg-icon"
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
        >
          <path
            d="M21.2 4.6L2.9 11.7c-.8.3-.8 1.4 0 1.7l4.5 1.4 1.7 5.4c.2.7 1.1.9 1.6.4l2.5-2.4
              4.6 3.4c.7.5 1.6.1 1.8-.7l3-15.1c.2-.9-.6-1.6-1.4-1.2zM8.5 14.2l9.2-5.7c.2-.1.4.2.2.3
              l-7.6 6.8-.3 3.2-1.5-4.6z"
            fill="currentColor"
          />
        </svg>
        <span>@Rk_tech_support</span>
        <svg
          class="holiday-banner__chevron"
          width="12"
          height="12"
          viewBox="0 0 12 12"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
        >
          <path
            d="M4.25 2.5L7.75 6L4.25 9.5"
            stroke="currentColor"
            stroke-width="1.6"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
      </a>
    </div>
  </div>
</template>

<style scoped lang="scss">
.holiday-banner {
  position: relative;
  z-index: 3;
  width: 100%;
  box-sizing: border-box;
  margin-top: 70px;
  margin-bottom: -70px;
  background: radial-gradient(
      60% 140% at 50% 0%,
      rgba(255, 255, 255, 0.06) 0%,
      rgba(255, 255, 255, 0) 70%
    ),
    linear-gradient(180deg, #1d1d1f 0%, #161618 100%);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  color: #f5f5f7;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.holiday-banner__inner {
  max-width: 1120px;
  margin: 0 auto;
  padding: 16px 28px;
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 28px;

  @media (min-width: 1301px) and (max-width: 1680px) {
    max-width: none;
    padding: 16px 265px 16px 48px;
  }

  @media (max-width: 768px) {
    flex-direction: column;
    align-items: stretch;
    gap: 14px;
    padding: 16px 18px;
  }
}

.holiday-banner__text {
  display: flex;
  flex-direction: column;
  gap: 4px;
  max-width: 740px;
  min-width: 0;
}

.holiday-banner__title {
  margin: 0;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: -0.015em;
  line-height: 1.3;
  color: #f5f5f7;

  @media (max-width: 768px) {
    font-size: 14px;
  }
}

.holiday-banner__desc {
  margin: 0;
  font-size: 13.5px;
  font-weight: 400;
  letter-spacing: -0.008em;
  line-height: 1.5;
  color: #a1a1a6;

  @media (max-width: 768px) {
    font-size: 13px;
    line-height: 1.48;
  }
}

.holiday-banner__accent {
  color: #f5f5f7;
  font-weight: 500;
}

.holiday-banner__cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  flex-shrink: 0;
  padding: 10px 18px;
  border-radius: 980px;
  background-color: #0071e3;
  color: #fff;
  font-size: 13.5px;
  font-weight: 500;
  letter-spacing: -0.01em;
  text-decoration: none;
  white-space: nowrap;
  transition: background-color 0.2s ease, transform 0.15s ease;

  &:hover {
    background-color: #0077ed;

    .holiday-banner__chevron {
      transform: translateX(2px);
    }
  }

  &:active {
    background-color: #0068d1;
    transform: scale(0.98);
  }

  @media (max-width: 768px) {
    width: 100%;
    box-sizing: border-box;
    padding: 11px 18px;
  }
}

.holiday-banner__chevron {
  opacity: 0.85;
  transition: transform 0.2s ease;
}
</style>
