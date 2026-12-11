<script setup lang="ts">
import { withBase } from "vuepress/client";

const ad = {
  title: "快搜 - Telegram 中文搜索必备工具",
  link: "https://t.me/kuai?start=a_3QI5RHZ",
  image: "/assets/ad/kuaisou.jpg",
};
</script>

<template>
  <div class="sidebar-top-ad">
    <a
      :href="ad.link"
      :title="ad.title"
      target="_blank"
      rel="sponsored noopener noreferrer"
      class="sidebar-top-ad-link"
    >
      <img
        :src="withBase(ad.image)"
        :alt="ad.title"
        class="sidebar-top-ad-img"
        width="1024"
        height="575"
        loading="lazy"
      />
    </a>
  </div>
</template>

<style scoped>
.sidebar-top-ad {
  padding: 1rem 1rem 0;
  box-sizing: border-box;
  width: 100%;
}

.sidebar-top-ad-link {
  display: block !important;
  width: 100%;
  border-radius: 10px;
  overflow: hidden;
  border: 1px solid var(--vp-c-border, rgba(0, 0, 0, 0.08));
  background-color: var(--vp-c-bg-alt, #f6f6f7);
  line-height: 0;
  transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
}

[data-theme="dark"] .sidebar-top-ad-link {
  border-color: rgba(255, 255, 255, 0.1);
  background-color: rgba(255, 255, 255, 0.04);
}

.sidebar-top-ad-link:hover {
  transform: translateY(-2px);
  border-color: var(--vp-c-accent-hover, #3eaf7c);
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.12);
}

[data-theme="dark"] .sidebar-top-ad-link:hover {
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.35);
  border-color: var(--vp-c-accent-hover, #3eaf7c);
}

.sidebar-top-ad-img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 1024 / 575;
  object-fit: cover;
}
</style>
