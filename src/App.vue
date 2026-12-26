<template>
  <Provider>
    <!-- background -->
    <Cover @loadComplete="loadComplete" @paletteReady="onPaletteReady" />
    <!-- main page -->
    <Transition name="fade" mode="out-in">
      <main
        v-if="status.imgLoadStatus"
        tabindex="0"
        id="main"
        :class="`main-${status.siteStatus}`"
        :style="{ pointerEvents: mainClickable ? 'auto' : 'none' }"
        @click="status.setSiteStatus('normal')"
        @contextmenu="mainContextmenu"
        @keydown="mainPressKeyboard"
      >
        <TimeDisplay />
        <SearchInp @contextmenu.stop />
        <AllFunc @contextmenu.stop />
        <Footer />
        <!-- transition -->
        <Transition name="fade">
          <div
            class="all-controls"
            v-show="status.siteStatus !== 'focus' && status.siteStatus !== 'normal'"
          >
            <div
              class="change-status"
              :title="status.mainBoxBig ? 'Close' : 'Open'"
              @click.stop="status.setMainBoxBig(!status.mainBoxBig)"
            >
              <Transition name="fade" mode="out-in">
                <SvgIcon
                  :iconName="`icon-${status.mainBoxBig ? 'packup' : 'unfold'}`"
                  :key="status.mainBoxBig ? 'packup' : 'unfold'"
                />
              </Transition>
            </div>
            <div
              class="change-status"
              :title="status.siteStatus !== 'set' ? 'Settings' : 'Home'"
              @click.stop="status.setSiteStatus(status.siteStatus !== 'set' ? 'set' : 'normal')"
            >
              <Transition name="fade" mode="out-in">
                <SvgIcon
                  :iconName="`icon-${status.siteStatus !== 'set' ? 'setting' : 'home'}`"
                  :key="status.siteStatus !== 'set' ? 'setting' : 'home'"
                />
              </Transition>
            </div>
          </div>
        </Transition>
      </main>
      <div v-else id="loading">
        <canvas id="loading-canvas" width="112" height="112"></canvas>
        <span class="tip">SuisoruIX</span>
      </div>
    </Transition>
  </Provider>
</template>

<script setup>
import { onMounted, onBeforeUnmount, nextTick, watch, ref, onUnmounted } from "vue";
import { statusStore, setStore } from "@/stores";
import { getGreetingKey } from "@/utils/timeTools";
import {
  applyThemePalette,
  getWallpaperSeed,
  resolveThemeType,
} from "@/utils/theme";
import { useI18n } from "@/i18n";
import Provider from "@/components/Provider.vue";
import Cover from "@/components/Cover.vue";
import TimeDisplay from "@/components/TimeDisplay.vue";
import SearchInp from "@/components/SearchInput/SearchInp.vue";
import AllFunc from "@/components/AllFunc/AllFunc.vue";
import Footer from "@/components/Footer.vue";

const set = setStore();
const status = statusStore();
const { t } = useI18n();
const mainClickable = ref(false);

// Loading indicator state
let animationFrameId = null;
let loadingIndicator = null;

// M3 Loading Indicator implementation (Contained variant)
class M3LoadingIndicator {
  constructor(canvas, options = {}) {
    this.canvas = canvas;
    this.ctx = canvas.getContext("2d");
    this.contained = Boolean(options.contained);
    this.stepDuration = options.stepDuration || 0.65;
    this.baseSpinSpeed = options.baseSpinSpeed || 1.25;
    this.rotPerStep = Math.PI / 2;
    this.morphStiffness = options.morphStiffness || 220;
    this.morphDamping = options.morphDamping || 0.58;

    const TAU = Math.PI * 2;
    const N = 160;

    // Shape definitions
    this.shapes = [
      this.samplePolarShape(() => 1.0, N),
      this.samplePolarShape(this.lobeFn(8, 0.14), N),
      this.samplePolarShape(this.roundedPolygonFn(4, 0.36), N),
      this.samplePolarShape(this.lobeFn(5, 0.22), N),
      this.samplePolarShape(this.roundedPolygonFn(6, 0.32), N),
      this.samplePolarShape(this.lobeFn(12, 0.11), N),
    ];

    this.startTime = performance.now();
  }

  springStep(x, stiffness = 200, dampingRatio = 0.6) {
    if (x <= 0) return 0;
    const w0 = Math.sqrt(stiffness);
    const zeta = dampingRatio;
    if (zeta < 1) {
      const wd = w0 * Math.sqrt(1 - zeta * zeta);
      const envelope = Math.exp(-zeta * w0 * x);
      return 1 - envelope * (Math.cos(wd * x) + (zeta / Math.sqrt(1 - zeta * zeta)) * Math.sin(wd * x));
    } else {
      const envelope = Math.exp(-w0 * x);
      return 1 - envelope * (1 + w0 * x);
    }
  }

  samplePolarShape(fn, segments = 160) {
    const pts = [];
    const TAU = Math.PI * 2;
    for (let i = 0; i < segments; i++) {
      const theta = (i / segments) * TAU;
      const r = fn(theta);
      pts.push({ x: Math.cos(theta) * r, y: Math.sin(theta) * r });
    }
    return pts;
  }

  lobeFn(lobes, amp = 0.18) {
    return (theta) => 0.92 + amp * Math.cos(lobes * theta);
  }

  roundedPolygonFn(sides, roundness = 0.3) {
    return (theta) => {
      const TAU = Math.PI * 2;
      const sector = TAU / sides;
      const local = ((theta % sector) + sector) % sector - sector / 2;
      const base = Math.cos(sector / 2) / Math.cos(local);
      return (1 - roundness) + Math.min(base, 1.38) * roundness;
    };
  }

  lerpShapes(a, b, t) {
    const out = new Array(a.length);
    for (let i = 0; i < a.length; i++) {
      out[i] = {
        x: a[i].x + (b[i].x - a[i].x) * t,
        y: a[i].y + (b[i].y - a[i].y) * t,
      };
    }
    return out;
  }

  drawPolygon(ctx, pts, cx, cy, radius, rotation) {
    const cosR = Math.cos(rotation);
    const sinR = Math.sin(rotation);
    ctx.beginPath();
    for (let i = 0; i < pts.length; i++) {
      const rx = pts[i].x * cosR - pts[i].y * sinR;
      const ry = pts[i].x * sinR + pts[i].y * cosR;
      const x = cx + rx * radius;
      const y = cy + ry * radius;
      if (i === 0) ctx.moveTo(x, y);
      else ctx.lineTo(x, y);
    }
    ctx.closePath();
    ctx.fill();
  }

  render(now) {
    // The first animation frame can carry a timestamp that predates the
    // instance's startTime: requestAnimationFrame is registered from a
    // setTimeout(0) task inside an already-latched frame. A negative delta
    // would make stepIndex -1 and index shapes[-1], so clamp the elapsed time
    // to zero and keep both shape indices non-negative.
    const elapsedSec = Math.max(0, now - this.startTime) / 1000;
    const totalSteps = this.shapes.length;
    const stepFloat = elapsedSec / this.stepDuration;
    const stepIndex = Math.floor(stepFloat);
    const stepTime = elapsedSec - stepIndex * this.stepDuration;

    const idxA = ((stepIndex % totalSteps) + totalSteps) % totalSteps;
    const idxB = (((stepIndex + 1) % totalSteps) + totalSteps) % totalSteps;

    const t = this.springStep(stepTime, this.morphStiffness, this.morphDamping);
    const morphed = this.lerpShapes(this.shapes[idxA], this.shapes[idxB], t);

    const rotSpring = this.springStep(stepTime, 180, 0.65);
    const rotation = elapsedSec * this.baseSpinSpeed + (stepIndex + rotSpring) * this.rotPerStep;

    const { width: w, height: h } = this.canvas;
    const cx = w / 2;
    const cy = h / 2;
    const ctx = this.ctx;

    ctx.clearRect(0, 0, w, h);

    if (this.contained) {
      ctx.fillStyle = this.containerColor;
      ctx.beginPath();
      ctx.arc(cx, cy, Math.min(w, h) * 0.45, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = this.indicatorColor;
      this.drawPolygon(ctx, morphed, cx, cy, Math.min(w, h) * 0.26, rotation);
    } else {
      ctx.fillStyle = this.indicatorColor;
      this.drawPolygon(ctx, morphed, cx, cy, Math.min(w, h) * 0.34, rotation);
    }
  }

  setColor(containerColor, indicatorColor) {
    this.containerColor = containerColor;
    this.indicatorColor = indicatorColor;
  }
}

const startLoadingIndicator = () => {
  const canvas = document.getElementById("loading-canvas");
  if (!canvas) return;

  // Get theme colors from CSS variables
  const computed = getComputedStyle(document.documentElement);
  const containerColor = computed.getPropertyValue("--md-sys-color-primary-container").trim();
  const indicatorColor = computed.getPropertyValue("--md-sys-color-on-primary-container").trim();

  loadingIndicator = new M3LoadingIndicator(canvas, { contained: true });
  loadingIndicator.setColor(containerColor, indicatorColor);

  const animate = (now) => {
    loadingIndicator.render(now);
    animationFrameId = requestAnimationFrame(animate);
  };
  animationFrameId = requestAnimationFrame(animate);
};

const stopLoadingIndicator = () => {
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId);
    animationFrameId = null;
  }
  loadingIndicator = null;
};

// Watch status.imgLoadStatus to start/stop the indicator
watch(
  () => status.imgLoadStatus,
  (newVal) => {
    if (newVal) {
      stopLoadingIndicator();
    } else {
      // Loading view is about to show. With mode="out-in" Transition,
      // the #loading element (containing the canvas) is inserted after
      // the current DOM update cycle. We use a short timeout to ensure
      // the canvas exists in the DOM before starting the indicator.
      setTimeout(() => {
        startLoadingIndicator();
      }, 0);
    }
  },
  { immediate: true }
);

const welcomeText = import.meta.env.VITE_WELCOME_TEXT ?? "Ciallo～(∠・ω< )⌒☆";

let systemThemeQuery = null;

const applyCurrentTheme = (seedOverride) => {
  const htmlElement = document.documentElement;
  htmlElement.setAttribute("lang", set.language === "ja" ? "ja" : set.language === "zh" ? "zh-CN" : "en");
  const surfaceMode = set.backgroundType === "m3" ? "solid" : "wallpaper";
  const seed =
    seedOverride ?? (surfaceMode === "solid" ? set.seedColor : getWallpaperSeed());
  applyThemePalette({
    seedColor: seed,
    themeType: set.themeType,
    surfaceMode,
  });
};

const onPaletteReady = (seed) => {
  applyCurrentTheme(seed);
};

const mainContextmenu = (event) => {
  event.preventDefault();
  status.setSiteStatus("box");
};

const loadComplete = () => {
  nextTick().then(() => {
    mainClickable.value = true;
    $message.info(`${t(`app.greeting.${getGreetingKey()}`)}, ${welcomeText}`, {
      showIcon: false,
      duration: 3000,
    });
  });
};

const mainPressKeyboard = (event) => {
  const keyCode = event.keyCode;

  if (keyCode === 13) {
    const mainInput = document.getElementById("main-input");
    status.setSiteStatus("focus");
    mainInput?.focus();
  }
};

const onSystemThemeChange = () => {
  if (set.themeType === "system") {
    applyCurrentTheme();
  }
};

watch(
  () => [set.themeType, set.backgroundType, set.seedColor, set.language],
  () => applyCurrentTheme(),
);

onMounted(() => {
  set.migrate();
  applyCurrentTheme();
  if (typeof window !== "undefined" && window.matchMedia) {
    systemThemeQuery = window.matchMedia("(prefers-color-scheme: dark)");
    systemThemeQuery.addEventListener("change", onSystemThemeChange);
  }
  // Touch the resolver so the html[theme] attribute matches the OS on first paint
  // when the user has chosen "system".
  resolveThemeType(set.themeType);
});

onBeforeUnmount(() => {
  systemThemeQuery?.removeEventListener("change", onSystemThemeChange);
  stopLoadingIndicator();
});
</script>

<style lang="scss" scoped>
#main,
#loading {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  &.main-normal,
  &.main-focus {
    .main-box {
      opacity: 0;
      margin-top: 0;
      transform: scale(0.35);
      pointer-events: none;
    }
  }
  &.main-box,
  &.main-set {
    .main-box {
      opacity: 1;
      margin-top: 20vh;
      transform: scale(1);
      visibility: visible;
      @media (max-width: 599.98px) {
        margin-top: 0;
      }
    }
    .search-input {
      :deep(.all) {
        opacity: 0;
        width: 0;
        visibility: hidden;
      }
    }
  }
  @media (max-width: 599.98px) {
    &.main-normal,
    &.main-focus {
      .main-box {
        transform: translateY(110%);
        opacity: 1;
      }
    }
    &.main-box,
    &.main-set {
      .main-box {
        transform: translateY(0);
      }
    }
  }
  .all-controls {
    position: fixed;
    width: 100%;
    top: 0;
    padding: var(--md-sys-spacing-2);
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: space-between;
    box-sizing: border-box;
    .change-status {
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      width: 48px;
      height: 48px;
      font-size: var(--md-sys-icon-size-medium);
      border-radius: var(--md-sys-shape-corner-full);
      color: var(--md-sys-color-on-surface);
      z-index: 1;
      transition:
        background-color var(--md-sys-motion-duration-short4) var(--md-sys-motion-easing-standard),
        transform var(--md-sys-motion-duration-short4) var(--md-sys-motion-easing-standard);
      &:hover {
        background-color: var(--md-sys-color-surface-container);
      }
      &:active {
        transform: scale(0.92);
      }
    }
  }
}
#loading {
  color: var(--md-sys-color-on-surface);
  background-color: var(--md-sys-color-surface);
  .tip {
    font-size: var(--md-sys-typescale-title-large-size);
    line-height: var(--md-sys-typescale-title-large-line);
  }
}
</style>
