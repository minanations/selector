<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Project Bubble Launcher</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-white: #ffffff;
      --ink-dark: #141416;
      --ink-muted: #5f6368;
      --orange-start: #ff7a00;
      --red-end: #e11d48;
      --purple-start: #7c3aed;
      --purple-end: #a855f7;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow-x: hidden;
      overflow-y: auto;
      background-color: var(--bg-white);
      color: var(--ink-dark);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    /* Crisp modern white backdrop */
    .canvas-bg {
      position: fixed;
      inset: 0;
      background-color: #ffffff;
      background-image:
        linear-gradient(to right, rgba(20, 20, 22, 0.035) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(20, 20, 22, 0.035) 1px, transparent 1px);
      background-size: 32px 32px;
      z-index: 0;
      transition: transform 0.85s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.55s ease;
    }

    #ambient-dots-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      pointer-events: none;
    }

    /* Background tap ripple layer */
    #tap-ripple-layer {
      position: fixed;
      inset: 0;
      z-index: 4;
      pointer-events: none;
      overflow: hidden;
    }

    .bg-tap-ripple {
      position: absolute;
      width: 24px;
      height: 24px;
      margin-left: -12px;
      margin-top: -12px;
      border-radius: 9999px;
      border: 1.5px solid rgba(255, 122, 0, 0.72);
      background: transparent;
      transform: scale(0.25);
      opacity: 0.95;
      pointer-events: none;
      will-change: transform, opacity;
      animation: bgRippleExpand 0.78s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .bg-tap-ripple.purple-ripple {
      border-color: rgba(147, 51, 234, 0.78);
      background: transparent;
    }

    .bg-drag-water-ripple {
      position: absolute;
      width: 18px;
      height: 18px;
      margin-left: -9px;
      margin-top: -9px;
      border-radius: 9999px;
      border: 1.25px solid rgba(255, 122, 0, 0.58);
      background: transparent;
      transform: scale(0.2);
      opacity: 0.85;
      pointer-events: none;
      will-change: transform, opacity;
      animation: bgWaterDragExpand 0.62s cubic-bezier(0.12, 0.85, 0.28, 1) forwards;
    }

    .bg-drag-water-ripple.purple-ripple {
      border-color: rgba(147, 51, 234, 0.65);
      background: transparent;
    }

    @keyframes bgRippleExpand {
      0% {
        transform: scale(0.2);
        opacity: 0.92;
      }
      70% {
        opacity: 0.42;
      }
      100% {
        transform: scale(11.5);
        opacity: 0;
      }
    }

    @keyframes bgWaterDragExpand {
      0% {
        transform: scale(0.2);
        opacity: 0.85;
      }
      100% {
        transform: scale(6.4);
        opacity: 0;
      }
    }

    /* Stationary project selection stage */
    #project-stage {
      position: relative;
      z-index: 10;
      min-height: 100vh;
      padding: 6rem 1.25rem 3.5rem;
      transform-origin: center center;
      perspective: 1200px;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.45s ease;
    }

    @media (min-width: 640px) {
      #project-stage {
        padding: 6.75rem 2rem 4rem;
      }
    }

    /* Stationary square profile card with 3D hover pop-out */
    .square-profile {
      position: relative;
      aspect-ratio: 1 / 1;
      width: 100%;
      border-radius: 1.25rem;
      background: #ffffff;
      border: 2px solid transparent;
      padding: 1.35rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      text-align: left;
      cursor: pointer;
      transform-style: preserve-3d;
      box-shadow: 0 12px 28px -14px rgba(20, 20, 22, 0.12);
      transition: transform 0.32s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.32s ease;
    }

    .square-profile:hover,
    .square-profile:focus-visible {
      outline: none;
      transform: translate3d(0, -6px, 36px) rotateX(6deg) rotateY(-5deg) scale(1.03);
      box-shadow: 0 28px 46px -14px rgba(225, 29, 72, 0.24);
    }

    .square-profile.purple-card:hover,
    .square-profile.purple-card:focus-visible {
      box-shadow: 0 30px 52px -12px rgba(88, 28, 135, 0.42);
    }

    /* Hinged glass preview above the zoomed focus card (no laggy iframes) */
    .focus-hinge-header {
      position: relative;
      width: 100%;
      margin-bottom: 1rem;
      perspective: 900px;
      z-index: 12;
    }

    /* Attached CRT monitor sitting on top of the selected card */
    .attached-crt-unit {
      position: relative;
      width: 100%;
      max-width: 22rem;
      margin: 0 auto 1.15rem;
      perspective: 950px;
      z-index: 12;
    }

    .attached-crt-bezel {
      position: relative;
      width: 100%;
      padding: 0.65rem 0.65rem 0.85rem;
      border-radius: 1.15rem;
      background: linear-gradient(155deg, #e2e8f0 0%, #cbd5e1 48%, #94a3b8 100%);
      border: 2px solid rgba(255, 255, 255, 0.85);
      box-shadow:
        inset 0 2px 3px rgba(255, 255, 255, 0.9),
        inset 0 -3px 6px rgba(15, 23, 42, 0.35),
        0 16px 32px -12px rgba(15, 23, 42, 0.38);
      transform-origin: bottom center;
      transform: rotateX(78deg) translateZ(-70px) scale(0.84);
      opacity: 0;
      transition:
        transform 0.52s cubic-bezier(0.22, 1.16, 0.36, 1),
        opacity 0.32s ease;
    }

    #focus-overlay.active .attached-crt-bezel {
      transform: rotateX(0deg) translateZ(0px) scale(1);
      opacity: 1;
    }

    /* Perspective white fog veil over the flipping CRT monitor */
    .attached-crt-bezel::after {
      content: "";
      position: absolute;
      inset: -2px;
      border-radius: inherit;
      pointer-events: none;
      z-index: 6;
      background: linear-gradient(
        to top,
        rgba(255, 255, 255, 0.94) 0%,
        rgba(255, 255, 255, 0.72) 55%,
        rgba(255, 255, 255, 0.42) 100%
      );
      opacity: 1;
      transition: opacity 0.56s cubic-bezier(0.22, 1, 0.36, 1);
    }

    #focus-overlay.active .attached-crt-bezel::after {
      opacity: 0;
    }

    .crt-curved-screen {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      border-radius: 0.72rem;
      overflow: hidden;
      background: #090d16;
      border: 2px solid #1e293b;
      box-shadow: inset 0 0 18px rgba(0, 0, 0, 0.85);
    }

    /* Frosted glass overlay that clears as the screen fades in */
    .crt-frosted-glass {
      position: absolute;
      inset: 0;
      z-index: 3;
      pointer-events: none;
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.52) 0%, rgba(226, 232, 240, 0.36) 100%);
      backdrop-filter: blur(16px) saturate(135%);
      -webkit-backdrop-filter: blur(16px) saturate(135%);
      opacity: 1;
      transition: opacity 0.65s ease, backdrop-filter 0.65s ease;
    }

    .crt-frosted-glass.cleared {
      opacity: 0;
      backdrop-filter: blur(0px) saturate(100%);
      -webkit-backdrop-filter: blur(0px) saturate(100%);
    }

    .crt-bezel-footer {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-top: 0.45rem;
      height: 10px;
    }

    .crt-green-led {
      position: absolute;
      right: 0.35rem;
      width: 7px;
      height: 7px;
      border-radius: 9999px;
      background: #334155;
      border: 1px solid rgba(15, 23, 42, 0.45);
      box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.25);
      transition: background-color 0.08s ease, box-shadow 0.08s ease;
    }

    .crt-green-led.led-on {
      background: #22c55e;
      box-shadow:
        0 0 8px 2px rgba(34, 197, 94, 0.85),
        inset 0 1px 1px rgba(255, 255, 255, 0.8);
    }

    .crt-live-iframe {
      width: 100%;
      height: 100%;
      border: 0;
      opacity: 0;
      transition: opacity 0.55s ease;
      background: #ffffff;
      pointer-events: none;
      user-select: none;
    }

    /* Transparent glass shield so nothing inside the CRT screen can be clicked or pressed */
    .crt-input-blocker {
      position: absolute;
      inset: 0;
      z-index: 4;
      background: transparent;
      cursor: default;
      pointer-events: auto;
      user-select: none;
    }

    .crt-live-iframe.loaded-ready {
      opacity: 1;
    }

    .crt-reflection-strip {
      position: relative;
      height: 4px;
      width: 48%;
      margin: 0;
      border-radius: 9999px;
      background: rgba(255, 255, 255, 0.65);
    }

    .attached-crt-mount-bracket {
      width: 38%;
      height: 8px;
      margin: 0 auto;
      border-radius: 0 0 0.6rem 0.6rem;
      background: linear-gradient(90deg, #64748b, #cbd5e1, #64748b);
      box-shadow: 0 4px 10px -3px rgba(15, 23, 42, 0.35);
    }

    .hinge-bar {
      width: 34%;
      height: 4px;
      margin: 0 auto 3px;
      border-radius: 9999px;
      background: linear-gradient(90deg, rgba(148, 163, 184, 0.35), rgba(255, 255, 255, 0.92), rgba(148, 163, 184, 0.35));
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.14);
    }

    .glass-title-monitor {
      position: relative;
      width: 100%;
      height: 7.2rem;
      border-radius: 0.85rem;
      background: linear-gradient(155deg, rgba(255, 255, 255, 0.62) 0%, rgba(226, 232, 240, 0.28) 100%);
      backdrop-filter: blur(10px) saturate(145%);
      -webkit-backdrop-filter: blur(10px) saturate(145%);
      border: 1px solid rgba(255, 255, 255, 0.82);
      box-shadow:
        inset 1px 1px 0px rgba(255, 255, 255, 0.92),
        inset -1px -1px 0px rgba(148, 163, 184, 0.45),
        0 14px 28px -12px rgba(15, 23, 42, 0.28);
      transform-origin: bottom center;
      transform: rotateX(88deg) scaleY(0.08);
      opacity: 0;
      overflow: hidden;
      transition:
        transform 0.46s cubic-bezier(0.22, 1.18, 0.36, 1),
        opacity 0.24s ease;
    }

    #focus-overlay.active .glass-title-monitor {
      transform: rotateX(0deg) scaleY(1);
      opacity: 1;
    }

    /* Glass reflection sheen across the glass monitor */
    .glass-title-monitor::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(
        118deg,
        rgba(255, 255, 255, 0.72) 0%,
        rgba(255, 255, 255, 0.24) 28%,
        rgba(255, 255, 255, 0) 52%,
        rgba(255, 255, 255, 0.36) 86%,
        rgba(255, 255, 255, 0.05) 100%
      );
      z-index: 4;
      pointer-events: none;
    }

    .glass-page-frame {
      position: relative;
      width: 100%;
      height: calc(100% - 1.55rem);
      background: linear-gradient(145deg, #1e1b4b 0%, #312e81 55%, #0f172a 100%);
      overflow: hidden;
      z-index: 1;
    }

    .glass-start-badge {
      position: absolute;
      right: 0.6rem;
      bottom: 0.55rem;
      z-index: 5;
      padding: 0.24rem 0.65rem;
      border-radius: 0.45rem;
      font-size: 10px;
      font-weight: 800;
      letter-spacing: 0.05em;
      color: #ffffff;
      background: rgba(17, 24, 39, 0.82);
      border: 1px solid rgba(255, 255, 255, 0.5);
      backdrop-filter: blur(4px);
      transition: transform 0.22s ease, background-color 0.22s ease;
    }

    .glass-start-badge.auto-selected {
      background: #7c3aed;
      transform: scale(1.08);
    }

    /* Reflection below the hinged glass monitor */
    .monitor-reflection {
      width: 92%;
      height: 0.9rem;
      margin: 0.14rem auto 0;
      border-radius: 9999px;
      background: linear-gradient(
        to bottom,
        rgba(147, 51, 234, 0.26),
        rgba(255, 255, 255, 0)
      );
      filter: blur(3px);
      opacity: 0;
      transform: scaleX(0.7);
      transition: opacity 0.35s ease, transform 0.35s ease;
    }
    /* Stationary square profile card with 3D hover pop-out and corner depth distortion */
    .square-profile {
      position: relative;
      aspect-ratio: 1 / 1;
      width: 100%;
      border-radius: 1.25rem;
      background: #ffffff;
      border: 2px solid transparent;
      padding: 1.35rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      text-align: left;
      cursor: pointer;
      transform-style: preserve-3d;
      --tilt-x: 0deg;
      --tilt-y: 0deg;
      --lift-z: 0px;
      --lift-y: 0px;
      --scale-card: 1;
      --selected-scale: 1;
      box-shadow: 0 12px 28px -14px rgba(20, 20, 22, 0.12);
      transform: perspective(700px) translate3d(0, var(--lift-y), var(--lift-z)) rotateX(var(--tilt-x)) rotateY(var(--tilt-y)) scale(calc(var(--scale-card) * var(--selected-scale)));
      transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.28s ease;
      will-change: transform;
    }

    .square-profile.is-selected {
      --selected-scale: 1.06;
    }

    .square-profile:hover,
    .square-profile:focus-visible {
      outline: none;
      --lift-y: -7px;
      --lift-z: 36px;
      --scale-card: 1.035;
      transition: transform 0.04s linear, box-shadow 0.28s ease;
      box-shadow: 0 28px 46px -14px rgba(225, 29, 72, 0.24);
    }

    .square-profile.purple-card:hover,
    .square-profile.purple-card:focus-visible {
      box-shadow: 0 30px 52px -12px rgba(88, 28, 135, 0.42);
    }

    .square-profile.flip-reveal {
      --tilt-x: 0deg;
      --tilt-y: 0deg;
      --lift-z: 0px;
      --lift-y: 0px;
      --scale-card: 1;
      --selected-scale: 1;
      animation: cardFlipReveal 0.65s cubic-bezier(0.22, 1.22, 0.36, 1) both;
    }

    @keyframes cardFlipReveal {
      0% {
        opacity: 0;
        transform: perspective(1000px) rotateY(-165deg) scale(0.88);
      }
      100% {
        opacity: 1;
        transform: perspective(1000px) rotateY(0deg) scale(1);
      }
    }

    @keyframes individualTabCardSpin {
      0% {
        opacity: 0;
        transform: perspective(900px) rotateY(-88deg) scale(0.94);
      }
      60% {
        opacity: 1;
        transform: perspective(900px) rotateY(8deg) scale(1.02);
      }
      100% {
        opacity: 1;
        transform: perspective(900px) rotateY(0deg) scale(1);
      }
    }

    .square-profile.tab-card-spin {
      animation: individualTabCardSpin 0.44s cubic-bezier(0.22, 1, 0.36, 1) both;
      animation-delay: var(--ripple-delay, 0ms);
      will-change: transform, opacity;
    }

    /* Gently waving border overlay while on the select screen */
    .wave-border {
      position: absolute;
      inset: -3px;
      border-radius: 1.4rem;
      padding: 3px;
      background: linear-gradient(135deg, #ff7a00, #ff4500, #e11d48, #ff9900);
      background-size: 260% 260%;
      -webkit-mask:
        linear-gradient(#fff 0 0) content-box,
        linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      pointer-events: none;
      animation: borderWaveShift 5.5s ease-in-out infinite, borderEdgeUndulate 4.2s ease-in-out infinite;
    }

    .square-profile.purple-card .wave-border {
      background: linear-gradient(135deg, #4c1d95, #9333ea, #c026d3, #581c87, #7e22ce);
      background-size: 280% 280%;
      animation-delay: -1.8s, -1.1s;
    }

    @keyframes borderWaveShift {
      0%, 100% {
        background-position: 0% 50%;
      }
      50% {
        background-position: 100% 50%;
      }
    }

    @keyframes borderEdgeUndulate {
      0%, 100% {
        border-radius: 1.25rem 1.55rem 1.2rem 1.5rem;
      }
      33% {
        border-radius: 1.55rem 1.2rem 1.5rem 1.25rem;
      }
      66% {
        border-radius: 1.3rem 1.45rem 1.55rem 1.2rem;
      }
    }

    /* Simple orange-to-red gradient button with opposite-direction rim-light outline */
    .rim-action-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.55rem;
      border: none;
      border-radius: 0.85rem;
      cursor: pointer;
      color: #ffffff;
      font-weight: 700;
      letter-spacing: 0.01em;
      background: linear-gradient(135deg, #ff7a00 0%, #f43f5e 55%, #dc2626 100%);
      box-shadow:
        inset -2px -2px 0px rgba(255, 232, 204, 0.92),
        inset -4px -4px 10px rgba(255, 195, 130, 0.45),
        inset 2px 2px 6px rgba(127, 17, 29, 0.35),
        0 10px 22px -8px rgba(225, 29, 72, 0.45);
      transition: transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease;
    }

    .rim-action-btn:hover,
    .rim-action-btn:focus-visible {
      outline: none;
      filter: brightness(1.05);
      transform: translateY(-1px);
      box-shadow:
        inset -2px -2px 0px #ffffff,
        inset -5px -5px 12px rgba(255, 210, 155, 0.65),
        inset 2px 2px 6px rgba(127, 17, 29, 0.4),
        0 14px 26px -8px rgba(225, 29, 72, 0.58);
    }

    .rim-action-btn:active {
      transform: scale(0.98);
    }

    .rim-action-btn.purple-btn {
      background: linear-gradient(135deg, #9333ea 0%, #6d28d9 48%, #3b0764 100%);
      box-shadow:
        inset -2px -2px 0px rgba(243, 232, 255, 0.92),
        inset -4px -4px 12px rgba(216, 180, 254, 0.5),
        inset 2px 2px 7px rgba(24, 6, 46, 0.55),
        0 12px 26px -8px rgba(88, 28, 135, 0.58);
    }

    .rim-action-btn.wavy-launch-btn {
      background: transparent;
      box-shadow: none;
      overflow: visible;
    }

    .wavy-launch-svg {
      position: absolute;
      inset: -4px -6px;
      width: calc(100% + 12px);
      height: calc(100% + 8px);
      pointer-events: none;
      z-index: 0;
      filter: drop-shadow(0 10px 20px rgba(225, 29, 72, 0.38));
    }

    .wavy-launch-content {
      position: relative;
      z-index: 1;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.55rem;
    }

    /* Top-centered damped Apple-style slider */
    .top-slider-dock {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.22rem;
      padding: 0.35rem 0.75rem;
      border-radius: 1rem;
      background: rgba(255, 255, 255, 0.92);
      border: 1px solid rgba(255, 122, 0, 0.32);
      box-shadow: 0 6px 18px -8px rgba(225, 29, 72, 0.22);
      transition: border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .top-slider-controls {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .apple-slider-track {
      position: relative;
      width: 11.5rem;
      height: 1.65rem;
      border-radius: 9999px;
      background: rgba(255, 122, 0, 0.16);
      padding: 0.2rem;
      display: flex;
      align-items: center;
      user-select: none;
      touch-action: none;
      overflow: hidden;
      box-shadow: inset 0 1px 3px rgba(20, 20, 22, 0.14);
      transition: background-color 0.3s ease;
    }

    .apple-slider-fill {
      position: absolute;
      left: 0.2rem;
      top: 0.2rem;
      bottom: 0.2rem;
      border-radius: 9999px;
      background: linear-gradient(90deg, #ff7a00 0%, #e11d48 100%);
      pointer-events: none;
      transition: width 0.22s cubic-bezier(0.22, 1, 0.36, 1), background 0.3s ease;
    }

    .apple-slider-thumb {
      position: relative;
      z-index: 2;
      width: 2.3rem;
      height: 1.25rem;
      border-radius: 9999px;
      background: #ffffff;
      border: 2px solid #ff7a00;
      box-shadow: 0 4px 10px rgba(225, 29, 72, 0.24);
      cursor: grab;
      will-change: transform;
      transition: transform 0.26s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease, border-color 0.25s ease;
    }

    .apple-slider-thumb.dragging {
      cursor: grabbing;
    }

    /* Zoomed project detail modal overlay */
    #focus-overlay {
      position: fixed;
      inset: 0;
      z-index: 40;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 1.25rem;
      background: rgba(255, 255, 255, 0.68);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.32s ease;
    }

    #focus-overlay.active {
      opacity: 1;
      pointer-events: auto;
    }

    .focus-card {
      position: relative;
      width: 100%;
      max-width: 28rem;
      border-radius: 1.65rem;
      background: #ffffff;
      padding: 1.5rem;
      border: 1px solid rgba(20, 20, 22, 0.08);
      box-shadow: 0 32px 64px -18px rgba(15, 23, 42, 0.28);
      transform: scale(0.9) translateY(14px);
      opacity: 0;
      transition: transform 0.38s cubic-bezier(0.22, 1.15, 0.36, 1), opacity 0.28s ease;
    }

    #focus-overlay.active .focus-card {
      transform: scale(1) translateY(0);
      opacity: 1;
    }

    /* Zoom-into-black launch transition overlay */
    #blackout-zoom {
      position: fixed;
      inset: 0;
      z-index: 60;
      background: #09090b;
      border-radius: 50%;
      opacity: 0;
      transform: scale(0.15);
      pointer-events: none;
      transition: transform 0.65s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.35s ease, border-radius 0.55s ease;
    }

    #blackout-zoom.launching {
      pointer-events: auto;
      opacity: 1;
      transform: scale(3.5);
      border-radius: 0%;
    }

    /* Status toast / notification banner (never using alert()) */
    #status-toast {
      position: fixed;
      bottom: 1.25rem;
      left: 50%;
      transform: translate(-50%, 24px);
      z-index: 70;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease, transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    #status-toast.show {
      opacity: 1;
      transform: translate(-50%, 0);
    }
  </style>
</head>
<body>
  <!-- Crisp White Background Layer -->
  <div id="bg-layer" class="canvas-bg" aria-hidden="true"></div>
  <canvas id="ambient-dots-canvas" aria-hidden="true"></canvas>
  <div id="tap-ripple-layer" aria-hidden="true"></div>

  <!-- Top Header Bar -->
  <header id="top-header" class="fixed top-0 left-0 right-0 z-20 px-4 py-3 sm:px-8 sm:py-4 flex items-center justify-between gap-3 bg-white/85 backdrop-blur-md border-b border-neutral-200/70">
    <div id="brand-title-card" class="turnaround-card flex items-center gap-2.5 px-3 py-1.5 rounded-xl bg-white border border-neutral-200/80 shadow-sm">
      <span class="w-3 h-3 rounded-sm bg-gradient-to-br from-orange-500 to-rose-600"></span>
      <span id="brand-title-text" class="text-sm sm:text-base font-bold tracking-tight text-neutral-900">Projects</span>
    </div>

    <!-- Top-centered Apple-style damped snapping slider -->
    <div id="top-slider-dock" class="top-slider-dock" aria-label="Git source slider">
      <span id="lavinog-git-label" class="text-[10px] font-bold tracking-wide text-rose-700 whitespace-nowrap leading-none">minanations.github.io</span>
      <div class="top-slider-controls">
        <div
          id="lavinog-slider-track"
          class="apple-slider-track"
          role="slider"
          tabindex="0"
          aria-label="Git source slider"
          aria-valuemin="0"
          aria-valuemax="100"
          aria-valuenow="0"
        >
          <div id="lavinog-slider-fill" class="apple-slider-fill" style="width: 0%;"></div>
          <div id="lavinog-slider-thumb" class="apple-slider-thumb" style="transform: translateX(0px);"></div>
        </div>
        <button
          id="sound-toggle-btn"
          type="button"
          class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-neutral-100 hover:bg-neutral-200 text-neutral-700 cursor-pointer transition"
          aria-pressed="true"
          title="Toggle ambient and UI sounds"
        >
          Sound: On
        </button>
      </div>
    </div>

    <span class="hidden md:inline text-xs font-medium text-neutral-500">Select a square profile</span>
  </header>

  <!-- Stationary Square Project Selection Grid -->
  <main id="project-stage" aria-label="Project Selection Screen">
    <div class="max-w-5xl mx-auto space-y-12">
      <div>
        <div id="main-heading-card" class="turnaround-card inline-block rounded-2xl px-4 py-3 mb-7 sm:mb-9 bg-white/80 border border-transparent">
          <p id="main-heading-eyebrow" class="text-xs font-bold uppercase tracking-[0.16em] text-rose-600 mb-1.5">Project Directory</p>
          <h1 id="main-heading-title" class="text-2xl sm:text-4xl font-extrabold tracking-tight text-neutral-900">
            Choose a Project
          </h1>
        </div>

        <div id="square-grid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-5 sm:gap-6"></div>
      </div>
    </div>
  </main>

  <!-- Zoomed Project Detail View -->
  <section id="focus-overlay" aria-live="polite" aria-label="Selected Project View">
    <div class="focus-card">
      <!-- CRT monitor attached onto the top of the card displaying the live webpage -->
      <div class="attached-crt-unit" aria-hidden="true">
        <div class="attached-crt-bezel">
          <div class="crt-curved-screen">
            <iframe
              id="focus-crt-iframe"
              class="crt-live-iframe"
              title="Live CRT Project Preview"
              loading="lazy"
              allow="autoplay; fullscreen"
              sandbox="allow-scripts allow-same-origin"
              tabindex="-1"
              aria-hidden="true"
            ></iframe>
            <div id="crt-frosted-glass" class="crt-frosted-glass"></div>
            <div id="crt-input-blocker" class="crt-input-blocker" aria-hidden="true"></div>
          </div>
          <div class="crt-bezel-footer">
            <div class="crt-reflection-strip"></div>
            <span id="crt-green-led" class="crt-green-led" title="CRT Power Indicator"></span>
          </div>
        </div>
        <div class="attached-crt-mount-bracket"></div>
      </div>

      <div class="flex items-center justify-between gap-3 mb-5">
        <span id="focus-tag" class="inline-flex items-center px-3 py-1 rounded-md text-xs font-bold uppercase tracking-wider bg-orange-50 text-rose-700 border border-orange-200">
          Project #1
        </span>
        <button
          id="back-btn"
          type="button"
          class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold text-neutral-700 bg-neutral-100 hover:bg-neutral-200 transition cursor-pointer"
        >
          <span aria-hidden="true">&larr;</span>
          <span>Back</span>
        </button>
      </div>

      <!-- Stationary Square Emblem -->
      <div class="flex items-center gap-4 mb-5">
        <div
          id="focus-square-badge"
          class="w-16 h-16 rounded-xl shrink-0 flex items-center justify-center text-white font-extrabold text-xl"
          style="background: linear-gradient(135deg, #ff7a00 0%, #e11d48 100%); box-shadow: inset -2px -2px 0px rgba(255,232,204,0.85);"
        >
          GM
        </div>
        <div>
          <h2 id="focus-title" class="text-xl sm:text-2xl font-extrabold tracking-tight text-neutral-900">
            Google Map Explorer
          </h2>
          <p id="focus-url-preview" class="text-xs sm:text-sm font-medium text-rose-600 break-all mt-0.5">
            https://googlymapexplorer.ai.studio/
          </p>
        </div>
      </div>

      <p id="focus-description" class="text-sm sm:text-base text-neutral-600 leading-relaxed mb-7">
        Explore maps and geographic views in Google Map Explorer. Clicking Launch zooms into black and opens the project link.
      </p>

      <!-- Wavy Orange-to-Red Gradient Launch Button with Multi-Segmented Wiggly Sides & Opposite-Direction Rim Light -->
      <button id="launch-btn" type="button" class="rim-action-btn wavy-launch-btn w-full py-3.5 px-6 text-sm sm:text-base">
        <svg class="wavy-launch-svg" viewBox="0 0 360 64" preserveAspectRatio="none" aria-hidden="true">
          <defs>
            <linearGradient id="launch-grad-orange" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#ff7a00" />
              <stop offset="55%" stop-color="#f43f5e" />
              <stop offset="100%" stop-color="#dc2626" />
            </linearGradient>
            <linearGradient id="launch-grad-purple" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stop-color="#9333ea" />
              <stop offset="48%" stop-color="#6d28d9" />
              <stop offset="100%" stop-color="#3b0764" />
            </linearGradient>
            <linearGradient id="launch-rim-orange" x1="100%" y1="100%" x2="0%" y2="0%">
              <stop offset="0%" stop-color="rgba(255, 240, 220, 0.96)" />
              <stop offset="45%" stop-color="rgba(255, 195, 130, 0.52)" />
              <stop offset="100%" stop-color="rgba(127, 17, 29, 0.35)" />
            </linearGradient>
            <linearGradient id="launch-rim-purple" x1="100%" y1="100%" x2="0%" y2="0%">
              <stop offset="0%" stop-color="rgba(243, 232, 255, 0.96)" />
              <stop offset="45%" stop-color="rgba(216, 180, 254, 0.55)" />
              <stop offset="100%" stop-color="rgba(24, 6, 46, 0.52)" />
            </linearGradient>
          </defs>
          <path
            id="wavy-launch-shape"
            d="M 18,6 L 342,6 L 342,58 L 18,58 Z"
            fill="url(#launch-grad-orange)"
            stroke="url(#launch-rim-orange)"
            stroke-width="2.4"
            stroke-linejoin="round"
          />
        </svg>
        <span class="wavy-launch-content">
          <span id="launch-btn-label">Launch</span>
          <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M14 5l7 7m0 0l-7 7m7-7H3" />
          </svg>
        </span>
      </button>
    </div>
  </section>

  <!-- Zoom-Into-Black Transition Layer -->
  <div id="blackout-zoom" aria-hidden="true">
    <div class="w-full h-full flex flex-col items-center justify-center text-center px-6">
      <p id="blackout-title" class="text-white text-xl sm:text-2xl font-bold tracking-tight">
        Launching Google Map Explorer...
      </p>
      <p id="blackout-sub" class="text-orange-400/90 text-xs sm:text-sm mt-1.5 break-all max-w-md">
        https://googlymapexplorer.ai.studio/
      </p>
    </div>
  </div>

  <!-- Non-blocking Status Notification -->
  <div id="status-toast" role="status" aria-live="polite" class="px-4 py-2.5 rounded-lg bg-neutral-900 text-white text-xs sm:text-sm font-medium shadow-xl flex items-center gap-2.5">
    <span class="w-2 h-2 rounded-full bg-orange-500"></span>
    <span id="status-toast-text">Opening project...</span>
  </div>

  <script>
    // Project and Lavinog item definitions
    const PROJECTS = [
      {
        code: 'GM',
        category: 'Maps & Navigation',
        name: 'Google Map Explorer',
        url: 'https://googlymapexplorer.ai.studio/',
        description: 'Explore maps and geographic views in Google Map Explorer. Clicking Launch zooms into black and opens the project link.',
        theme: 'orange'
      }
    ];

    const LAVINOG_ITEMS = [
      {
        code: 'LW',
        category: 'Lavinog Arcade',
        name: 'Liquid Wars',
        url: 'https://lavinog.github.io/liquidwar',
        description: 'Command flowing liquid armies in Liquid Wars. Clicking Launch zooms into black and opens the project link.',
        theme: 'purple'
      },
      {
        code: 'M1',
        category: 'Lavinog Racing',
        name: 'Maxicart',
        url: 'https://lavinog.github.io/maxicart',
        description: 'Race across tracks in Maxicart. Clicking Launch zooms into black and opens the project link.',
        theme: 'purple'
      },
      {
        code: 'M2',
        category: 'Lavinog Racing',
        name: 'Maxicart2',
        url: 'https://lavinog.github.io/maxicart2',
        description: 'Jump into the sequel Maxicart2. Clicking Launch zooms into black and opens the project link.',
        theme: 'purple'
      }
    ];

    // DOM element references
    const bgLayer = document.getElementById('bg-layer');
    const tapRippleLayer = document.getElementById('tap-ripple-layer');
    const stage = document.getElementById('project-stage');
    const squareGrid = document.getElementById('square-grid');
    const lavinogGrid = document.getElementById('lavinog-grid');
    const brandTitleCard = document.getElementById('brand-title-card');
    const brandTitleText = document.getElementById('brand-title-text');
    const mainHeadingCard = document.getElementById('main-heading-card');
    const mainHeadingEyebrow = document.getElementById('main-heading-eyebrow');
    const mainHeadingTitle = document.getElementById('main-heading-title');
    const lavinogHeadingCard = document.getElementById('lavinog-heading-card');
    const sliderDock = document.getElementById('top-slider-dock');
    const sliderTrack = document.getElementById('lavinog-slider-track');
    const sliderFill = document.getElementById('lavinog-slider-fill');
    const sliderThumb = document.getElementById('lavinog-slider-thumb');
    const sliderGitLabel = document.getElementById('lavinog-git-label');

    const focusOverlay = document.getElementById('focus-overlay');
    const focusCrtIframe = document.getElementById('focus-crt-iframe');
    const crtFrostedGlass = document.getElementById('crt-frosted-glass');
    const crtInputBlocker = document.getElementById('crt-input-blocker');
    const crtGreenLed = document.getElementById('crt-green-led');
    const focusTag = document.getElementById('focus-tag');
    const focusSquareBadge = document.getElementById('focus-square-badge');
    const focusTitle = document.getElementById('focus-title');
    const focusUrlPreview = document.getElementById('focus-url-preview');
    const focusDescription = document.getElementById('focus-description');
    const backBtn = document.getElementById('back-btn');
    const launchBtn = document.getElementById('launch-btn');
    const launchBtnLabel = document.getElementById('launch-btn-label');
    const wavyLaunchShape = document.getElementById('wavy-launch-shape');

    const blackoutZoom = document.getElementById('blackout-zoom');
    const blackoutTitle = document.getElementById('blackout-title');
    const blackoutSub = document.getElementById('blackout-sub');

    const statusToast = document.getElementById('status-toast');
    const statusToastText = document.getElementById('status-toast-text');

    // Application state
    let selectedProject = null;
    let selectedCardEl = null;
    let isZoomedIn = false;
    let isLaunching = false;
    let isPurpleTurnaround = false;
    let soundEnabled = true;
    let toastTimer = null;
    let crtLoadTimer = null;
    let crtFadeTimer = null;
    let ledTimers = [];
    let tabSpinRafId = null;
    let tabSpinClearTimer = null;
    let audioCtx = null;
    let ambientStarted = false;
    let ambientMasterGain = null;

    function initAmbientDots() {
      const canvas = document.getElementById('ambient-dots-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      if (!ctx) return;

      let width = 0;
      let height = 0;
      const dots = [];
      const DOT_COUNT = 26;

      function resizeCanvas() {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
      }

      resizeCanvas();
      for (let i = 0; i < DOT_COUNT; i++) {
        dots.push({
          x: Math.random() * width,
          y: Math.random() * height,
          r: 1.6 + Math.random() * 2.4,
          vx: (Math.random() - 0.5) * 0.24,
          vy: (Math.random() - 0.5) * 0.24,
          alpha: 0.14 + Math.random() * 0.2
        });
      }

      window.addEventListener('resize', resizeCanvas);

      function stepDots() {
        ctx.clearRect(0, 0, width, height);
        const dotColor = isPurpleTurnaround ? '126, 34, 206' : '234, 88, 12';
        for (let i = 0; i < dots.length; i++) {
          const d = dots[i];
          d.x += d.vx;
          d.y += d.vy;

          if (d.x < -10) d.x = width + 10;
          if (d.x > width + 10) d.x = -10;
          if (d.y < -10) d.y = height + 10;
          if (d.y > height + 10) d.y = -10;

          ctx.beginPath();
          ctx.arc(d.x, d.y, d.r, 0, Math.PI * 2);
          ctx.fillStyle = `rgba(${dotColor}, ${d.alpha})`;
          ctx.fill();
        }
        requestAnimationFrame(stepDots);
      }

      requestAnimationFrame(stepDots);
    }

    function clearLedTimers() {
      ledTimers.forEach((id) => clearTimeout(id));
      ledTimers = [];
      if (crtGreenLed) {
        crtGreenLed.classList.remove('led-on');
      }
    }

    function flashCrtGreenLed(delayMs) {
      clearLedTimers();
      [0, 110].forEach((offset, idx) => {
        const onTimer = setTimeout(() => {
          if (isZoomedIn && crtGreenLed) {
            crtGreenLed.classList.add('led-on');
          }
        }, delayMs + offset);
        ledTimers.push(onTimer);

        if (idx === 0) {
          const offTimer = setTimeout(() => {
            if (crtGreenLed) {
              crtGreenLed.classList.remove('led-on');
            }
          }, delayMs + offset + 75);
          ledTimers.push(offTimer);
        }
      });
    }

    function playMonitorFlipAndBeepSound(foldDurationMs = 460) {
      flashCrtGreenLed(foldDurationMs);
      if (!soundEnabled) return;
      startAmbientSound();
      const ctx = ensureAudioContext();
      if (!ctx) return;

      try {
        const now = ctx.currentTime;
        const flipDuration = 0.14;
        const buffer = ctx.createBuffer(1, Math.floor(ctx.sampleRate * flipDuration), ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
          data[i] = Math.random() * 2 - 1;
        }

        const noise = ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.Q.setValueAtTime(3.0, now);
        filter.frequency.setValueAtTime(420, now);
        filter.frequency.exponentialRampToValueAtTime(1650, now + flipDuration);

        const flipGain = ctx.createGain();
        flipGain.gain.setValueAtTime(0.001, now);
        flipGain.gain.linearRampToValueAtTime(0.065, now + 0.02);
        flipGain.gain.exponentialRampToValueAtTime(0.0008, now + flipDuration);

        noise.connect(filter);
        filter.connect(flipGain);
        flipGain.connect(ctx.destination);
        noise.start(now);
        noise.stop(now + flipDuration + 0.01);

        const beepStart = now + foldDurationMs / 1000;
        [0, 0.11].forEach((offset) => {
          const beepOsc = ctx.createOscillator();
          const beepGain = ctx.createGain();
          beepOsc.type = 'sine';
          beepOsc.frequency.setValueAtTime(1480, beepStart + offset);

          beepGain.gain.setValueAtTime(0.0001, beepStart + offset);
          beepGain.gain.linearRampToValueAtTime(0.045, beepStart + offset + 0.01);
          beepGain.gain.exponentialRampToValueAtTime(0.0008, beepStart + offset + 0.075);

          beepOsc.connect(beepGain);
          beepGain.connect(ctx.destination);
          beepOsc.start(beepStart + offset);
          beepOsc.stop(beepStart + offset + 0.08);
        });
      } catch (e) {}
    }

    function ensureAudioContext() {
      if (!soundEnabled) return null;
      try {
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (!AudioContextClass) return null;
          audioCtx = new AudioContextClass();
        }
        if (audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
        return audioCtx;
      } catch (e) {
        return null;
      }
    }

    function startAmbientSound() {
      if (!soundEnabled) return;
      const ctx = ensureAudioContext();
      if (!ctx) return;

      if (ambientStarted && ambientMasterGain) {
        try {
          ambientMasterGain.gain.setTargetAtTime(0.03, ctx.currentTime, 0.4);
        } catch (e) {}
        return;
      }

      try {
        ambientStarted = true;
        const now = ctx.currentTime;
        ambientMasterGain = ctx.createGain();
        ambientMasterGain.gain.setValueAtTime(0.0001, now);
        ambientMasterGain.gain.linearRampToValueAtTime(0.03, now + 3.2);

        const lowpass = ctx.createBiquadFilter();
        lowpass.type = 'lowpass';
        lowpass.frequency.setValueAtTime(620, now);

        const harmonicRatios = [1, 1.5, 2, 2.5];
        const baseFreq = 146.83; // D3

        harmonicRatios.forEach((ratio, idx) => {
          const osc = ctx.createOscillator();
          const harmGain = ctx.createGain();
          osc.type = idx % 2 === 0 ? 'sine' : 'triangle';
          osc.frequency.setValueAtTime(baseFreq * ratio, now);
          osc.detune.setValueAtTime((idx - 1.5) * 4, now);

          harmGain.gain.setValueAtTime(0.28 / (idx + 1), now);
          osc.connect(harmGain);
          harmGain.connect(lowpass);
          osc.start(now);
        });

        lowpass.connect(ambientMasterGain);
        ambientMasterGain.connect(ctx.destination);
      } catch (e) {
        ambientStarted = false;
      }
    }

    function playClickSound() {
      if (!soundEnabled) return;
      startAmbientSound();
      const ctx = ensureAudioContext();
      if (!ctx) return;

      try {
        const now = ctx.currentTime;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();
        osc.type = 'sine';
        osc.frequency.setValueAtTime(760, now);
        osc.frequency.exponentialRampToValueAtTime(240, now + 0.035);

        gain.gain.setValueAtTime(0.06, now);
        gain.gain.exponentialRampToValueAtTime(0.0008, now + 0.04);

        osc.connect(gain);
        gain.connect(ctx.destination);
        osc.start(now);
        osc.stop(now + 0.045);
      } catch (e) {}
    }

    function playFlipSound(toPurple = true) {
      if (!soundEnabled) return;
      startAmbientSound();
      const ctx = ensureAudioContext();
      if (!ctx) return;

      try {
        const now = ctx.currentTime;
        const duration = 0.18;
        const buffer = ctx.createBuffer(1, Math.floor(ctx.sampleRate * duration), ctx.sampleRate);
        const data = buffer.getChannelData(0);
        for (let i = 0; i < data.length; i++) {
          data[i] = Math.random() * 2 - 1;
        }

        const noise = ctx.createBufferSource();
        noise.buffer = buffer;

        const filter = ctx.createBiquadFilter();
        filter.type = 'bandpass';
        filter.Q.setValueAtTime(2.6, now);
        if (toPurple) {
          filter.frequency.setValueAtTime(340, now);
          filter.frequency.exponentialRampToValueAtTime(1450, now + duration);
        } else {
          filter.frequency.setValueAtTime(1350, now);
          filter.frequency.exponentialRampToValueAtTime(280, now + duration);
        }

        const gain = ctx.createGain();
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.linearRampToValueAtTime(0.08, now + 0.025);
        gain.gain.exponentialRampToValueAtTime(0.0008, now + duration);

        noise.connect(filter);
        filter.connect(gain);
        gain.connect(ctx.destination);
        noise.start(now);
        noise.stop(now + duration + 0.01);
      } catch (e) {}
    }

    /**
     * Turn title cards around when switching between orange and purple, and spin individual cards quickly.
     */
    function runTabSwitchSpin(enablePurple) {
      if (tabSpinRafId) {
        cancelAnimationFrame(tabSpinRafId);
        tabSpinRafId = null;
      }
      if (tabSpinClearTimer) {
        clearTimeout(tabSpinClearTimer);
        tabSpinClearTimer = null;
      }

      stage.style.transform = '';
      stage.classList.remove('tab-multi-spinning');

      const cards = Array.from(squareGrid.querySelectorAll('.square-profile'));
      let maxDelayMs = 0;

      if (cards.length > 0) {
        const rects = cards.map((card) => card.getBoundingClientRect());
        const minSum = Math.min(...rects.map((r) => r.left + r.top));
        const maxSum = Math.max(...rects.map((r) => r.left + r.top));
        const span = Math.max(1, maxSum - minSum);

        cards.forEach((card, idx) => {
          const rect = rects[idx];
          const diagProgress = (rect.left + rect.top - minSum) / span;
          const delayMs = Math.round(diagProgress * 220 + idx * 18);
          if (delayMs > maxDelayMs) maxDelayMs = delayMs;

          card.classList.remove('flip-reveal');
          card.classList.remove('tab-card-spin');
          card.style.setProperty('--ripple-delay', `${delayMs}ms`);
          void card.offsetWidth;
          card.classList.add('tab-card-spin');
        });
      }

      tabSpinClearTimer = setTimeout(() => {
        squareGrid.querySelectorAll('.square-profile').forEach((card) => {
          card.classList.remove('tab-card-spin');
          card.style.removeProperty('--ripple-delay');
        });
      }, 460 + maxDelayMs);
    }

    function setTitleCardsPurple(enablePurple) {
      if (isPurpleTurnaround === enablePurple) return;
      isPurpleTurnaround = enablePurple;
      playFlipSound(enablePurple);

      const cards = [brandTitleCard, mainHeadingCard];
      cards.forEach((card) => {
        if (!card) return;
        if (enablePurple) {
          card.classList.add('purple-mode');
        } else {
          card.classList.remove('purple-mode');
        }
      });

      if (enablePurple) {
        brandTitleText.className = 'text-sm sm:text-base font-bold tracking-tight text-purple-900';
        mainHeadingEyebrow.className = 'text-xs font-bold uppercase tracking-[0.16em] text-purple-700 mb-1.5';
        mainHeadingTitle.textContent = 'Lavinog';
        mainHeadingTitle.className = 'text-2xl sm:text-4xl font-extrabold tracking-tight text-purple-950';
      } else {
        brandTitleText.className = 'text-sm sm:text-base font-bold tracking-tight text-neutral-900';
        mainHeadingEyebrow.className = 'text-xs font-bold uppercase tracking-[0.16em] text-rose-600 mb-1.5';
        mainHeadingTitle.textContent = 'Choose a Project';
        mainHeadingTitle.className = 'text-2xl sm:text-4xl font-extrabold tracking-tight text-neutral-900';
      }

      renderSquareProfiles(enablePurple, false);
      runTabSwitchSpin(enablePurple);
    }

    function createSquareCard(item, indexLabel, shouldFlip = false) {
      const isPurple = item.theme === 'purple';
      const card = document.createElement('button');
      card.type = 'button';
      card.className = `square-profile ${isPurple ? 'purple-card' : ''} ${shouldFlip ? 'flip-reveal' : ''}`;
      card.setAttribute('aria-label', `${item.name}, ${item.category}`);

      const waveBorder = document.createElement('span');
      waveBorder.className = 'wave-border';
      waveBorder.setAttribute('aria-hidden', 'true');
      card.appendChild(waveBorder);

      const windLines = document.createElement('span');
      windLines.className = 'card-wind-lines';
      windLines.setAttribute('aria-hidden', 'true');
      for (let i = 0; i < 4; i++) {
        windLines.appendChild(document.createElement('span'));
      }
      card.appendChild(windLines);

      const topRow = document.createElement('div');
      topRow.className = 'flex items-center justify-between gap-2';

      const codeBadge = document.createElement('span');
      codeBadge.className = isPurple
        ? 'w-11 h-11 rounded-xl flex items-center justify-center text-white font-extrabold text-sm shadow-sm'
        : 'w-11 h-11 rounded-xl flex items-center justify-center text-white font-extrabold text-sm shadow-sm';
      codeBadge.style.background = isPurple
        ? 'linear-gradient(135deg, #9333ea 0%, #3b0764 100%)'
        : 'linear-gradient(135deg, #ff7a00 0%, #e11d48 100%)';
      codeBadge.textContent = item.code;

      const idxTag = document.createElement('span');
      idxTag.className = isPurple
        ? 'text-xs font-bold uppercase tracking-wider text-purple-700 bg-purple-100 px-2.5 py-1 rounded-md'
        : 'text-xs font-bold uppercase tracking-wider text-rose-700 bg-orange-50 px-2.5 py-1 rounded-md';
      idxTag.textContent = indexLabel;

      topRow.appendChild(codeBadge);
      topRow.appendChild(idxTag);

      const body = document.createElement('div');
      body.className = 'my-auto pt-3';

      const titleEl = document.createElement('h3');
      titleEl.className = isPurple
        ? 'text-lg sm:text-xl font-extrabold tracking-tight text-purple-950'
        : 'text-lg sm:text-xl font-extrabold tracking-tight text-neutral-900';
      titleEl.textContent = item.name;

      const catEl = document.createElement('p');
      catEl.className = isPurple
        ? 'text-xs sm:text-sm font-medium text-purple-700/80 mt-1'
        : 'text-xs sm:text-sm font-medium text-neutral-500 mt-1';
      catEl.textContent = item.category;

      body.appendChild(titleEl);
      body.appendChild(catEl);

      const footer = document.createElement('div');
      footer.className = 'flex items-center justify-between pt-2';

      const actionPill = document.createElement('span');
      actionPill.className = isPurple
        ? 'rim-action-btn purple-btn px-3.5 py-1.5 text-xs'
        : 'rim-action-btn px-3.5 py-1.5 text-xs';
      actionPill.textContent = 'Inspect';

      const arrowEl = document.createElement('span');
      arrowEl.className = isPurple ? 'text-sm font-bold text-purple-700' : 'text-sm font-bold text-rose-600';
      arrowEl.textContent = '→';
      arrowEl.setAttribute('aria-hidden', 'true');

      footer.appendChild(actionPill);
      footer.appendChild(arrowEl);

      card.appendChild(topRow);
      card.appendChild(body);
      card.appendChild(footer);

      // Smoothly orient inflated pillow toward the pointer without fighting hover state
      let targetTiltX = 0;
      let targetTiltY = 0;
      let targetLiftZ = 0;
      let currentTiltX = 0;
      let currentTiltY = 0;
      let currentLiftZ = 0;
      let tiltRafId = null;

      function animateCardTilt() {
        const lerpFactor = 0.18;
        currentTiltX += (targetTiltX - currentTiltX) * lerpFactor;
        currentTiltY += (targetTiltY - currentTiltY) * lerpFactor;
        currentLiftZ += (targetLiftZ - currentLiftZ) * lerpFactor;

        card.style.setProperty('--tilt-x', `${currentTiltX.toFixed(2)}deg`);
        card.style.setProperty('--tilt-y', `${currentTiltY.toFixed(2)}deg`);
        card.style.setProperty('--lift-z', `${currentLiftZ.toFixed(1)}px`);

        const stillMoving =
          Math.abs(targetTiltX - currentTiltX) > 0.03 ||
          Math.abs(targetTiltY - currentTiltY) > 0.03 ||
          Math.abs(targetLiftZ - currentLiftZ) > 0.1;

        if (stillMoving) {
          tiltRafId = requestAnimationFrame(animateCardTilt);
        } else {
          tiltRafId = null;
        }
      }

      function scheduleTiltFrame() {
        if (!tiltRafId) {
          tiltRafId = requestAnimationFrame(animateCardTilt);
        }
      }

      function pointPillowToward(clientX, clientY) {
        const rect = card.getBoundingClientRect();
        if (!rect.width || !rect.height) return;

        // Point the pillow front surface toward the cursor using clamped angular limits
        const centerX = rect.left + rect.width * 0.5;
        const centerY = rect.top + rect.height * 0.5;
        const normX = Math.max(-1, Math.min(1, (clientX - centerX) / (rect.width * 0.5)));
        const normY = Math.max(-1, Math.min(1, (clientY - centerY) / (rect.height * 0.5)));

        const MAX_POINT_Y_DEG = 16;
        const MAX_POINT_X_DEG = 14;

        targetTiltY = normX * MAX_POINT_Y_DEG;
        targetTiltX = -normY * MAX_POINT_X_DEG;
        targetLiftZ = 42;
        scheduleTiltFrame();
      }

      card.addEventListener('pointerenter', (e) => {
        if (e.pointerType === 'touch') return;
        card.classList.add('pillow-active');
        pointPillowToward(e.clientX, e.clientY);
      });

      card.addEventListener('pointermove', (e) => {
        if (e.pointerType === 'touch') return;
        card.classList.add('pillow-active');
        pointPillowToward(e.clientX, e.clientY);
      });

      card.addEventListener('pointerleave', () => {
        card.classList.remove('pillow-active');
        targetTiltX = 0;
        targetTiltY = 0;
        targetLiftZ = 0;
        scheduleTiltFrame();
      });

      card.addEventListener('click', () => {
        if (isLaunching) return;
        if (tiltRafId) {
          cancelAnimationFrame(tiltRafId);
          tiltRafId = null;
        }
        targetTiltX = 0;
        targetTiltY = 0;
        targetLiftZ = 0;
        currentTiltX = 0;
        currentTiltY = 0;
        currentLiftZ = 0;
        card.style.setProperty('--tilt-x', '0deg');
        card.style.setProperty('--tilt-y', '0deg');
        card.style.setProperty('--lift-z', '0px');
        playClickSound();
        zoomIntoProject(item, indexLabel, card);
      });

      return card;
    }

    function renderSquareProfiles(showPurple = false, shouldFlip = false) {
      squareGrid.innerHTML = '';
      const activeList = showPurple ? LAVINOG_ITEMS : PROJECTS;
      activeList.forEach((item, idx) => {
        const indexLabel = showPurple ? `Lavinog #${idx + 1}` : `Project #${idx + 1}`;
        const card = createSquareCard(item, indexLabel, shouldFlip);
        squareGrid.appendChild(card);
      });
    }

    /**
     * Zoom and spin into the selected project to display the detail view and attached CRT main menu.
     */
    function zoomIntoProject(project, indexLabel, cardEl = null) {
      if (isLaunching) return;
      if (selectedCardEl) {
        selectedCardEl.classList.remove('is-selected');
      }
      selectedProject = project;
      selectedCardEl = cardEl;
      if (selectedCardEl) {
        selectedCardEl.classList.add('is-selected');
      }
      isZoomedIn = true;

      const isPurple = project.theme === 'purple';
      if (crtLoadTimer) clearTimeout(crtLoadTimer);
      if (crtFadeTimer) clearTimeout(crtFadeTimer);
      if (crtFrostedGlass) {
        crtFrostedGlass.classList.remove('cleared');
      }
      if (focusCrtIframe) {
        focusCrtIframe.classList.remove('loaded-ready');
        focusCrtIframe.src = 'about:blank';
        crtLoadTimer = setTimeout(() => {
          if (!isZoomedIn || !selectedProject || selectedProject.url !== project.url) return;
          focusCrtIframe.src = project.url;
          crtFadeTimer = setTimeout(() => {
            if (isZoomedIn && focusCrtIframe) {
              focusCrtIframe.classList.add('loaded-ready');
              if (crtFrostedGlass) {
                crtFrostedGlass.classList.add('cleared');
              }
            }
          }, 420);
        }, 620);
      }
      focusTag.textContent = `${indexLabel} • ${project.category}`;
      focusSquareBadge.textContent = project.code;
      focusSquareBadge.style.background = isPurple
        ? 'linear-gradient(135deg, #9333ea 0%, #3b0764 100%)'
        : 'linear-gradient(135deg, #ff7a00 0%, #e11d48 100%)';
      focusTitle.textContent = project.name;
      focusUrlPreview.textContent = project.url;
      focusDescription.textContent = project.description;
      launchBtnLabel.textContent = `Launch ${project.name}`;
      launchBtn.className = isPurple
        ? 'rim-action-btn purple-btn wavy-launch-btn w-full py-3.5 px-6 text-sm sm:text-base'
        : 'rim-action-btn wavy-launch-btn w-full py-3.5 px-6 text-sm sm:text-base';
      if (wavyLaunchShape) {
        wavyLaunchShape.setAttribute('fill', isPurple ? 'url(#launch-grad-purple)' : 'url(#launch-grad-orange)');
        wavyLaunchShape.setAttribute('stroke', isPurple ? 'url(#launch-rim-purple)' : 'url(#launch-rim-orange)');
      }

      stage.style.transform = 'scale(1.28) rotateY(14deg)';
      stage.style.opacity = '0.12';
      stage.style.pointerEvents = 'none';

      bgLayer.style.transform = 'scale(1.12)';
      playMonitorFlipAndBeepSound(460);
      focusOverlay.classList.add('active');
    }

    /**
     * Return to the stationary square select screen.
     */
    function unzoomProject() {
      if (isLaunching || !isZoomedIn) return;
      isZoomedIn = false;
      selectedProject = null;
      if (selectedCardEl) {
        selectedCardEl.classList.remove('is-selected');
        selectedCardEl = null;
      }

      if (crtLoadTimer) clearTimeout(crtLoadTimer);
      if (crtFadeTimer) clearTimeout(crtFadeTimer);
      clearLedTimers();
      focusOverlay.classList.remove('active');
      if (crtFrostedGlass) {
        crtFrostedGlass.classList.remove('cleared');
      }
      if (focusCrtIframe) {
        focusCrtIframe.classList.remove('loaded-ready');
        focusCrtIframe.src = 'about:blank';
      }
      stage.style.transform = 'scale(1) rotateY(0deg)';
      stage.style.opacity = '1';
      stage.style.pointerEvents = 'auto';
      bgLayer.style.transform = 'scale(1)';
    }

    /**
     * Prevent any click, tap, or focus from reaching interactive controls inside the CRT preview.
     */
    function initCrtInputLock() {
      if (!crtInputBlocker) return;
      ['pointerdown', 'pointerup', 'click', 'dblclick', 'contextmenu', 'wheel'].forEach((evtName) => {
        crtInputBlocker.addEventListener(evtName, (e) => {
          e.preventDefault();
          e.stopPropagation();
        });
      });

      if (focusCrtIframe) {
        focusCrtIframe.addEventListener('focus', () => {
          focusCrtIframe.blur();
        });
      }
    }

    /**
     * Initialize heavily damped Apple-like slider kept strictly inside track bounds with edge squash,
     * orange-to-purple color shift by side, and GitHub source label instead of percentage.
     */
    function initAppleSlider() {
      let isDragging = false;
      let targetX = 0;
      let currentX = 0;
      let velocityX = 0;
      let lastPointerX = 0;
      let lastEdgeSnapped = null;
      let squishTimerA = null;
      let squishTimerB = null;
      let rafId = null;

      const SNAP_THRESHOLD_PX = 22;
      const STIFFNESS = 0.14;
      const DAMPING = 0.76;

      function triggerSnapSquish() {
        if (squishTimerA) clearTimeout(squishTimerA);
        if (squishTimerB) clearTimeout(squishTimerB);
        sliderThumb.style.transition = 'transform 0.11s cubic-bezier(0.22, 1, 0.36, 1)';
        sliderThumb.style.transform = `translateX(${targetX.toFixed(1)}px) scaleX(1.24) scaleY(0.76)`;
        squishTimerA = setTimeout(() => {
          sliderThumb.style.transition = 'transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1)';
          sliderThumb.style.transform = `translateX(${targetX.toFixed(1)}px) scaleX(1) scaleY(1)`;
          squishTimerB = setTimeout(() => {
            sliderThumb.style.transition = 'none';
          }, 250);
        }, 115);
      }

      function getBounds() {
        const pad = 3.2;
        const trackW = sliderTrack.clientWidth;
        const thumbW = sliderThumb.offsetWidth;
        const minX = 0;
        const maxX = Math.max(0, trackW - thumbW - pad * 2);
        return { minX, maxX };
      }

      function computeSnappedTarget(rawX) {
        const { minX, maxX } = getBounds();
        const clamped = Math.max(minX, Math.min(maxX, rawX));
        if (clamped - minX <= SNAP_THRESHOLD_PX) {
          return { x: minX, snapped: true, edge: 'start' };
        }
        if (maxX - clamped <= SNAP_THRESHOLD_PX) {
          return { x: maxX, snapped: true, edge: 'end' };
        }
        return { x: clamped, snapped: false, edge: null };
      }

      // Snap to whichever side (left/orange or right/purple) is closer when released
      function snapToClosestSide(rawX) {
        const { minX, maxX } = getBounds();
        const clamped = Math.max(minX, Math.min(maxX, rawX));
        const distToStart = Math.abs(clamped - minX);
        const distToEnd = Math.abs(maxX - clamped);
        if (distToEnd <= distToStart) {
          return { x: maxX, snapped: true, edge: 'end' };
        }
        return { x: minX, snapped: true, edge: 'start' };
      }

      function updateSliderTheme(ratio) {
        const isPurpleSide = ratio >= 0.5;
        if (isPurpleSide) {
          sliderTrack.style.backgroundColor = 'rgba(124, 58, 237, 0.18)';
          sliderFill.style.background = 'linear-gradient(90deg, #7c3aed 0%, #a855f7 100%)';
          sliderThumb.style.borderColor = '#7c3aed';
          sliderGitLabel.textContent = 'lavinog.github.io';
          sliderGitLabel.className = 'text-[10px] font-bold tracking-wide text-purple-800 whitespace-nowrap leading-none';
          if (sliderDock) {
            sliderDock.style.borderColor = 'rgba(124, 58, 237, 0.32)';
          }
        } else {
          sliderTrack.style.backgroundColor = 'rgba(255, 122, 0, 0.16)';
          sliderFill.style.background = 'linear-gradient(90deg, #ff7a00 0%, #e11d48 100%)';
          sliderThumb.style.borderColor = '#ff7a00';
          sliderGitLabel.textContent = 'minanations.github.io';
          sliderGitLabel.className = 'text-[10px] font-bold tracking-wide text-rose-700 whitespace-nowrap leading-none';
          if (sliderDock) {
            sliderDock.style.borderColor = 'rgba(255, 122, 0, 0.32)';
          }
        }
      }

      function stepSpring() {
        const { minX, maxX } = getBounds();
        targetX = Math.max(minX, Math.min(maxX, targetX));
        const force = (targetX - currentX) * STIFFNESS;
        velocityX = (velocityX + force) * DAMPING;
        currentX += velocityX;

        if (currentX < minX) {
          currentX = minX;
          velocityX = 0;
        } else if (currentX > maxX) {
          currentX = maxX;
          velocityX = 0;
        }

        if (Math.abs(targetX - currentX) < 0.12 && Math.abs(velocityX) < 0.12) {
          currentX = targetX;
          velocityX = 0;
        }

        const ratio = maxX > 0 ? Math.max(0, Math.min(1, currentX / maxX)) : 0;
        const pct = Math.round(ratio * 100);

        const speed = Math.min(1, Math.abs(velocityX) / 14);
        const scaleX = 1 - speed * 0.1;
        const scaleY = 1 + speed * 0.12;
        sliderThumb.style.transform = `translateX(${currentX.toFixed(1)}px) scaleX(${scaleX.toFixed(3)}) scaleY(${scaleY.toFixed(3)})`;

        sliderFill.style.width = `${(ratio * 100).toFixed(1)}%`;
        sliderTrack.setAttribute('aria-valuenow', String(pct));
        updateSliderTheme(ratio);

        setTitleCardsPurple(pct >= 50);

        if (Math.abs(targetX - currentX) > 0.08 || Math.abs(velocityX) > 0.08) {
          rafId = requestAnimationFrame(stepSpring);
        } else {
          rafId = null;
          sliderThumb.style.transform = `translateX(${currentX.toFixed(1)}px) scaleX(1) scaleY(1)`;
        }
      }

      function ensureAnimating() {
        if (!rafId) {
          rafId = requestAnimationFrame(stepSpring);
        }
      }

      function updateFromPointer(clientX, isRelease = false) {
        const rect = sliderTrack.getBoundingClientRect();
        const pad = 3.2;
        const thumbW = sliderThumb.offsetWidth;
        const { minX, maxX } = getBounds();
        const rawX = clientX - rect.left - pad - thumbW / 2;
        const clampedRaw = Math.max(minX, Math.min(maxX, rawX));
        const snapResult = computeSnappedTarget(clampedRaw);

        targetX = snapResult.x;

        if (snapResult.snapped) {
          if (lastEdgeSnapped !== snapResult.edge || isRelease) {
            lastEdgeSnapped = snapResult.edge;
            triggerSnapSquish();
          }
        } else {
          lastEdgeSnapped = null;
        }

        ensureAnimating();
      }

      sliderTrack.addEventListener('pointerdown', (e) => {
        isDragging = true;
        try {
          sliderTrack.setPointerCapture(e.pointerId);
        } catch (err) {}
        sliderThumb.classList.add('dragging');
        sliderThumb.style.transition = 'none';
        lastPointerX = e.clientX;
        updateFromPointer(e.clientX, false);
      });

      sliderTrack.addEventListener('pointermove', (e) => {
        if (!isDragging) return;
        velocityX = (e.clientX - lastPointerX) * 0.45;
        lastPointerX = e.clientX;
        updateFromPointer(e.clientX, false);
      });

      function finishDrag(e) {
        if (!isDragging) return;
        isDragging = false;
        sliderThumb.classList.remove('dragging');
        if (e && sliderTrack.hasPointerCapture && sliderTrack.hasPointerCapture(e.pointerId)) {
          try {
            sliderTrack.releasePointerCapture(e.pointerId);
          } catch (err) {}
        }
        const snapResult = snapToClosestSide(targetX);
        targetX = snapResult.x;
        if (snapResult.snapped) {
          lastEdgeSnapped = snapResult.edge;
          triggerSnapSquish();
        }
        ensureAnimating();
      }

      sliderTrack.addEventListener('pointerup', finishDrag);
      sliderTrack.addEventListener('pointercancel', finishDrag);
      window.addEventListener('pointerup', finishDrag);
      window.addEventListener('pointercancel', finishDrag);

      sliderTrack.addEventListener('keydown', (e) => {
        const { minX, maxX } = getBounds();
        const step = maxX / 10;
        if (e.key === 'ArrowRight' || e.key === 'ArrowUp') {
          e.preventDefault();
          const res = computeSnappedTarget(Math.min(maxX, targetX + step));
          targetX = res.x;
          if (res.snapped) {
            lastEdgeSnapped = res.edge;
            triggerSnapSquish();
          }
          ensureAnimating();
        } else if (e.key === 'ArrowLeft' || e.key === 'ArrowDown') {
          e.preventDefault();
          const res = computeSnappedTarget(Math.max(minX, targetX - step));
          targetX = res.x;
          if (res.snapped) {
            lastEdgeSnapped = res.edge;
            triggerSnapSquish();
          }
          ensureAnimating();
        }
      });

      window.addEventListener('resize', () => {
        const res = computeSnappedTarget(targetX);
        targetX = res.x;
        currentX = res.x;
        sliderThumb.style.transition = 'none';
        sliderThumb.style.transform = `translateX(${currentX.toFixed(1)}px) scaleX(1) scaleY(1)`;
      });
    }

    function showToast(message) {
      if (!statusToast || !statusToastText) return;
      statusToastText.textContent = message;
      statusToast.classList.add('show');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        statusToast.classList.remove('show');
      }, 2800);
    }

    function launchSelectedProject() {
      if (!selectedProject || isLaunching) return;
      isLaunching = true;

      blackoutTitle.textContent = `Launching ${selectedProject.name}...`;
      blackoutSub.textContent = selectedProject.url;
      blackoutZoom.classList.add('launching');
      showToast(`Zooming into ${selectedProject.name}...`);

      setTimeout(() => {
        try {
          window.location.assign(selectedProject.url);
        } catch (err) {
          window.location.href = selectedProject.url;
        }
      }, 720);
    }

    // Event listeners
    function spawnBackgroundRipple(clientX, clientY) {
      if (!tapRippleLayer || isZoomedIn || isLaunching) return;
      const ripple = document.createElement('span');
      ripple.className = isPurpleTurnaround ? 'bg-tap-ripple purple-ripple' : 'bg-tap-ripple';
      ripple.style.left = `${clientX}px`;
      ripple.style.top = `${clientY}px`;
      tapRippleLayer.appendChild(ripple);
      ripple.addEventListener('animationend', () => {
        ripple.remove();
      }, { once: true });
    }

    let isBgDragging = false;
    let lastWaterRippleTime = 0;
    let lastWaterX = 0;
    let lastWaterY = 0;

    function spawnWaterDragRipple(clientX, clientY) {
      if (!tapRippleLayer || isZoomedIn || isLaunching) return;
      const now = performance.now();
      const dist = Math.hypot(clientX - lastWaterX, clientY - lastWaterY);
      if (now - lastWaterRippleTime < 42 && dist < 18) return;

      lastWaterRippleTime = now;
      lastWaterX = clientX;
      lastWaterY = clientY;

      const ripple = document.createElement('span');
      ripple.className = isPurpleTurnaround
        ? 'bg-drag-water-ripple purple-ripple'
        : 'bg-drag-water-ripple';
      ripple.style.left = `${clientX}px`;
      ripple.style.top = `${clientY}px`;
      tapRippleLayer.appendChild(ripple);
      ripple.addEventListener('animationend', () => {
        ripple.remove();
      }, { once: true });
    }

    document.addEventListener('pointerdown', (e) => {
      if (isZoomedIn || isLaunching) return;
      const clickedInteractive = e.target.closest('button, a, input, [role="slider"], .square-profile, .focus-card, header');
      if (!clickedInteractive) {
        isBgDragging = true;
        lastWaterX = e.clientX;
        lastWaterY = e.clientY;
        lastWaterRippleTime = performance.now();
        spawnBackgroundRipple(e.clientX, e.clientY);
      }
    });

    document.addEventListener('pointermove', (e) => {
      if (!isBgDragging || isZoomedIn || isLaunching) return;
      spawnWaterDragRipple(e.clientX, e.clientY);
    });

    function stopBgDrag() {
      isBgDragging = false;
    }

    document.addEventListener('pointerup', stopBgDrag);
    document.addEventListener('pointercancel', stopBgDrag);

    const soundToggleBtn = document.getElementById('sound-toggle-btn');
    if (soundToggleBtn) {
      soundToggleBtn.addEventListener('click', () => {
        soundEnabled = !soundEnabled;
        soundToggleBtn.setAttribute('aria-pressed', String(soundEnabled));
        soundToggleBtn.textContent = soundEnabled ? 'Sound: On' : 'Sound: Off';
        if (soundEnabled) {
          startAmbientSound();
          playClickSound();
        } else if (ambientMasterGain && audioCtx) {
          try {
            ambientMasterGain.gain.setTargetAtTime(0.0001, audioCtx.currentTime, 0.2);
          } catch (e) {}
        }
      });
    }

    focusOverlay.addEventListener('click', (e) => {
      if (e.target === focusOverlay) {
        playClickSound();
        unzoomProject();
      }
    });

    if (backBtn) {
      backBtn.addEventListener('click', () => {
        playClickSound();
        unzoomProject();
      });
    }

    if (launchBtn) {
      launchBtn.addEventListener('click', () => {
        playClickSound();
        launchSelectedProject();
      });
    }

    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && isZoomedIn && !isLaunching) {
        playClickSound();
        unzoomProject();
      }
    });

    /**
     * Animate a smooth multi-segmented SVG perimeter for the Launch button
     * with 3 wavy segments along the top and bottom and 1 gentle segment on each side.
     */
    function initWavyLaunchPerimeter() {
      if (!wavyLaunchShape) return;

      const W = 360;
      const H = 64;
      const PAD_X = 11;
      const PAD_Y = 6;
      const R = 13;

      const HORIZ_DIVS = 3; // 3 segments along top and bottom edges
      const SIDE_DIVS = 1;  // 1 gentle segment along left and right sides

      function buildSmoothClosedPath(pts) {
        const n = pts.length;
        if (n < 3) return '';
        let d = '';
        for (let i = 0; i < n; i++) {
          const p0 = pts[(i - 1 + n) % n];
          const p1 = pts[i];
          const p2 = pts[(i + 1) % n];
          const mid1x = (p0.x + p1.x) * 0.5;
          const mid1y = (p0.y + p1.y) * 0.5;
          const mid2x = (p1.x + p2.x) * 0.5;
          const mid2y = (p1.y + p2.y) * 0.5;
          if (i === 0) {
            d += `M ${mid1x.toFixed(2)},${mid1y.toFixed(2)} `;
          }
          d += `Q ${p1.x.toFixed(2)},${p1.y.toFixed(2)} ${mid2x.toFixed(2)},${mid2y.toFixed(2)} `;
        }
        return d + 'Z';
      }

      function animatePerimeter(nowMs) {
        const t = nowMs * 0.0021;
        const pts = [];

        const left = PAD_X;
        const right = W - PAD_X;
        const top = PAD_Y;
        const bottom = H - PAD_Y;

        // Top edge (left to right) - 3 wave segments
        for (let i = 0; i <= HORIZ_DIVS; i++) {
          const u = i / HORIZ_DIVS;
          const x = left + R + u * (right - left - R * 2);
          const waveY = Math.sin(u * Math.PI * 3 + t * 1.35) * 2.3;
          pts.push({ x, y: top + waveY });
        }

        // Right edge (top to bottom) - 1 gentle segment
        for (let i = 0; i <= SIDE_DIVS; i++) {
          const v = i / SIDE_DIVS;
          const y = top + R * 0.75 + v * (bottom - top - R * 1.5);
          const waveX = Math.sin(v * Math.PI + t * 1.2) * 2.4;
          pts.push({ x: right + waveX, y });
        }

        // Bottom edge (right to left) - 3 wave segments
        for (let i = 0; i <= HORIZ_DIVS; i++) {
          const u = i / HORIZ_DIVS;
          const x = right - R - u * (right - left - R * 2);
          const waveY = Math.sin(u * Math.PI * 3 - t * 1.35) * 2.3;
          pts.push({ x, y: bottom + waveY });
        }

        // Left edge (bottom to top) - 1 gentle segment
        for (let i = 0; i <= SIDE_DIVS; i++) {
          const v = i / SIDE_DIVS;
          const y = bottom - R * 0.75 - v * (bottom - top - R * 1.5);
          const waveX = Math.sin(v * Math.PI - t * 1.2) * 2.4;
          pts.push({ x: left - waveX, y });
        }

        wavyLaunchShape.setAttribute('d', buildSmoothClosedPath(pts));
        requestAnimationFrame(animatePerimeter);
      }

      requestAnimationFrame(animatePerimeter);
    }

    renderSquareProfiles(false);
    initAmbientDots();
    initCrtInputLock();
    initAppleSlider();
    initWavyLaunchPerimeter();
  </script>
</body>
</html>
