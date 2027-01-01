---
permalink: /ksw-syllabus/
title: "Kuk Sool Won Syllabus Guides"
excerpt: "The Kuk Sool Won<sup>&reg;</sup> Syllabus and associated resources."
header:
  overlay_image: ksw-belts.png
  overlay_filter: rgba(51, 51, 90, 0.75)
author_profile: false
og_image: og_image.png
sitemap: false
---

<style>

/* =========================================
   GENERAL BELT BUTTON STYLING
   ========================================= */

.belt-button {
  display: flex;
  width: 100%;
  height: 60px;
  box-sizing: border-box;
  padding: 0 20px;
  margin: 8px 0;

  align-items: center;
  justify-content: center;

  position: relative;
  overflow: hidden;

  border: 1px solid rgba(0, 0, 0, 0.25);
  border-radius: 6px;

  font-size: 1rem;
  font-weight: 700;
  line-height: 1.2;
  text-align: center;
  text-decoration: none !important;

  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.15),
    0 2px 4px rgba(0, 0, 0, 0.12);

  transition:
    transform 0.2s ease,
    filter 0.2s ease,
    box-shadow 0.2s ease;
}

/* Hover effect */
.belt-button:hover {
  transform: translateY(-2px);
  filter: brightness(1.12);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
  text-decoration: none !important;
}

/* Click effect */
.belt-button:active {
  transform: translateY(0);
}

/* Keyboard accessibility */
.belt-button:focus-visible {
  outline: 3px solid #438ac5;
  outline-offset: 3px;
}


/* =========================================
   COLOURED BELT GRADES
   ========================================= */

/* White Belt */
.belt-white {
  background: linear-gradient(#ffffff, #e5e5e5);
  color: #333333 !important;
  border-color: #bdbdbd;
}

/* Yellow Belt */
.belt-yellow {
  background: linear-gradient(#f9dc45, #d9aa00);
  color: #382d00 !important;
  border-color: #b28c00;
}

/* Blue Belt */
.belt-blue {
  background: linear-gradient(#2875bd, #16477e);
  color: #ffffff !important;
  border-color: #123b68;
}

/* Red Belt */
.belt-red {
  background: linear-gradient(#c83232, #861c1c);
  color: #ffffff !important;
  border-color: #701515;
}

/* Brown Belt */
.belt-brown {
  background: linear-gradient(#79502e, #482b17);
  color: #ffffff !important;
  border-color: #382010;
}

/* Dahn Bo Nim - Brown with black centre stripe */
.belt-dbn {
  background:
    linear-gradient(
      to bottom,
      transparent 30%,
      #111111 30%,
      #111111 70%,
      transparent 70%
    ),
    linear-gradient(#79502e, #482b17);

  color: #ffffff !important;
  border-color: #382010;
}


/* =========================================
   BLACK BELT GRADES
   ========================================= */

.belt-black {
  background: linear-gradient(#252525, #101010);
  color: #ffffff !important;
  border-color: #000000;

  --stripe-width: 5px;
  --stripe-gap: 5px;
  --stripe-colour: #d4af37;
}

/* Gold degree stripes */
.belt-black::after {
  content: "";
  position: absolute;
  top: 0;
  bottom: 0;
  right: 20px;

  width: calc(
    var(--degree) * var(--stripe-width) +
    (var(--degree) - 1) * var(--stripe-gap)
  );

  background: repeating-linear-gradient(
    to right,
    var(--stripe-colour) 0,
    var(--stripe-colour) var(--stripe-width),
    transparent var(--stripe-width),
    transparent calc(
      var(--stripe-width) + var(--stripe-gap)
    )
  );

  pointer-events: none;
}

/* First Degree - Jo Kyo Nim */
.belt-jkn {
  --degree: 1;
}

/* Second Degree - Kyo Sa Nim */
.belt-ksn {
  --degree: 2;
}

/* Third Degree - Pu Sa Bum Nim */
.belt-psbn {
  --degree: 3;
}

/* Fourth Degree - Sa Bum Nim */
.belt-sbn {
  --degree: 4;
}


/* =========================================
   MOBILE RESPONSIVENESS
   ========================================= */

@media (max-width: 480px) {
  .belt-button {
    font-size: 0.9rem;
  }

  .belt-black {
    --stripe-width: 4px;
    --stripe-gap: 3px;
    padding-left: 42px;
    padding-right: 42px;
  }

  .belt-black::after {
    right: 10px;
  }
}


/* Reduced motion accessibility */

@media (prefers-reduced-motion: reduce) {
  .belt-button {
    transition: none;
  }

  .belt-button:hover {
    transform: none;
  }
}

</style>

An unofficial reference guide to Kuk Sool Won<sup>&reg;</sup> syllabus materials, organised by grade. Video links and additional resources are included where available.

Coloured Belt Grades
------

[White Belt](/ksw-syllabus/white-belt/){: .belt-button .belt-white}
[Yellow Belt](/ksw-syllabus/yellow-belt/){: .belt-button .belt-yellow}
[Blue Belt](/ksw-syllabus/blue-belt/){: .belt-button .belt-blue}
[Red Belt](/ksw-syllabus/red-belt/){: .belt-button .belt-red}
[Brown Belt](/ksw-syllabus/brown-belt/){: .belt-button .belt-brown}
[Dahn Bo Nim](/ksw-syllabus/dbn/){: .belt-button .belt-dbn}

Black Belt Grades
------

[Jo Kyo Nim](/ksw-syllabus/jkn/){: .belt-button .belt-black .belt-jkn}
[Kyo Sa Nim](/ksw-syllabus/ksn/){: .belt-button .belt-black .belt-ksn}
[Pu Sa Bum Nim](/ksw-syllabus/psbn/){: .belt-button .belt-black .belt-psbn}
[Sa Bum Nim](/ksw-syllabus/sbn/){: .belt-button .belt-black .belt-sbn}
