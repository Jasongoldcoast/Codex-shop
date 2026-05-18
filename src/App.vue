<script setup>
const navItems = [
  { label: "菜单", href: "#menu" },
  { label: "体验", href: "#experience" },
  { label: "预订", href: "#booking" },
];

const stats = [
  { value: "18", label: "小时慢熬汤底" },
  { value: "26", label: "席晚餐座位" },
  { value: "4", label: "季更换菜单" },
];

const dishes = [
  {
    tag: "招牌",
    name: "慢炖牛腩汤面",
    description: "宽面、牛腩、萝卜、青蒜，汤头厚而清亮。",
    price: "¥68",
  },
  {
    tag: "时令",
    name: "炭火茄子配山椒油",
    description: "微焦茄肉、豆酱、山椒清香，适合先开胃。",
    price: "¥42",
  },
  {
    tag: "晚餐",
    name: "桂花酒酿烤梨",
    description: "温热甜点，配酸奶酪与少量乌龙糖浆。",
    price: "¥36",
  },
];

const features = [
  {
    title: "手作面点",
    description: "每日现揉面团，根据湿度调整醒发时间。",
  },
  {
    title: "小份分享",
    description: "菜量适合多点几道，味型从清爽到浓郁递进。",
  },
  {
    title: "茶与小酒",
    description: "提供冷泡茶、米酒和低度餐酒搭配。",
  },
];

function handleSubmit(event) {
  event.preventDefault();
}
</script>

<template>
  <header class="site-header">
    <a class="brand" href="#top" aria-label="岚亭小馆首页">
      <span class="brand-mark">岚</span>
      <span>岚亭小馆</span>
    </a>

    <nav class="nav" aria-label="主导航">
      <a v-for="item in navItems" :key="item.href" :href="item.href">
        {{ item.label }}
      </a>
    </nav>

    <a class="header-action" href="tel:+8613800000000">致电</a>
  </header>

  <main id="top">
    <section class="hero" aria-label="餐厅首页">
      <img
        class="hero-image"
        src="/assets/images/restaurant-hero.png"
        alt="温暖灯光下的中式餐桌，摆放着面条、蔬菜与陶瓷餐具"
      />
      <div class="hero-overlay"></div>
      <div class="hero-content">
        <p class="eyebrow">当代中式餐桌</p>
        <h1>一碗热汤面，也可以很隆重。</h1>
        <p class="hero-copy">
          岚亭小馆把手作面点、炭火小菜与时令食材放进一张安静的晚餐桌。
        </p>
        <div class="hero-actions">
          <a class="button primary" href="#booking">预约晚餐</a>
          <a class="button secondary" href="#menu">查看菜单</a>
        </div>
      </div>
    </section>

    <section class="intro section-band">
      <div class="intro-text">
        <p class="eyebrow">今日厨房</p>
        <h2>从清晨熬汤，到傍晚开席。</h2>
      </div>
      <div class="intro-stats" aria-label="餐厅亮点">
        <div v-for="stat in stats" :key="stat.label">
          <strong>{{ stat.value }}</strong>
          <span>{{ stat.label }}</span>
        </div>
      </div>
    </section>

    <section class="menu-section" id="menu">
      <div class="section-heading">
        <p class="eyebrow">招牌菜单</p>
        <h2 class="menu-title">熟悉的味道，新的层次。</h2>
      </div>
      <div class="menu-grid">
        <article v-for="dish in dishes" :key="dish.name" class="dish-card">
          <span class="dish-tag">{{ dish.tag }}</span>
          <h3>{{ dish.name }}</h3>
          <p>{{ dish.description }}</p>
          <strong>{{ dish.price }}</strong>
        </article>
      </div>
    </section>

    <section class="experience" id="experience">
      <div class="experience-copy">
        <p class="eyebrow">用餐体验</p>
        <h2>小馆不大，节奏刚好。</h2>
        <p>
          晚餐分两个时段入座。开放厨房保留火候的声响，桌距留出舒适的谈话空间，
          适合两三好友，也适合一个人认真吃饭。
        </p>
      </div>
      <div class="feature-list">
        <div v-for="feature in features" :key="feature.title">
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.description }}</p>
        </div>
      </div>
    </section>

    <section class="booking" id="booking">
      <div class="booking-copy">
        <p class="eyebrow">预订</p>
        <h2>今晚留一张桌。</h2>
        <p>营业时间：周二至周日 17:30-22:30</p>
        <p>地址：青石路 18 号一层</p>
      </div>
      <form class="booking-form" aria-label="预订表单" @submit="handleSubmit">
        <label>
          姓名
          <input type="text" name="name" placeholder="您的姓名" />
        </label>
        <label>
          人数
          <select name="party-size">
            <option>2 人</option>
            <option>3-4 人</option>
            <option>5-6 人</option>
          </select>
        </label>
        <label>
          日期
          <input type="date" name="date" />
        </label>
        <button class="button primary" type="submit">提交预订</button>
      </form>
    </section>
  </main>

  <footer class="site-footer">
    <span>岚亭小馆</span>
    <span>hello@lanting.example</span>
    <span>+86 138 0000 0000</span>
  </footer>
</template>
