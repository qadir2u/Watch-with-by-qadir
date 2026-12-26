<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080817">
  <title>WATCH WITH™ by QADIR</title>
  <link rel="stylesheet" href="style.css">
<meta name="referrer" content="strict-origin-when-cross-origin">

<style>

/* =====================================================
   WATCH WITH™ BY QADIR
   PREMIUM CINEMATIC GLASSMORPHISM
===================================================== */

@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');

:root {
  --bg: #080817;
  --glass: rgba(255,255,255,.075);
  --glass-light: rgba(255,255,255,.12);
  --border: rgba(255,255,255,.16);
  --purple: #8757ff;
  --blue: #398bff;
  --pink: #e44bce;
  --text: #ffffff;
  --muted: #a9abc6;
  --radius: 22px;
  --shadow: 0 15px 45px rgba(0,0,0,.3);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  min-height: 100vh;
  font-family: 'Inter', sans-serif;
  color: var(--text);
  background:
    radial-gradient(ellipse at 10% 20%, rgba(111,45,220,.35), transparent 40%),
    radial-gradient(ellipse at 85% 15%, rgba(30,125,255,.3), transparent 40%),
    radial-gradient(ellipse at 70% 85%, rgba(220,55,190,.2), transparent 45%),
    #080817;
  overflow-x: hidden;
}

/* AMBIENT LIGHT */

body::before {
  content: "";
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: -1;
  background:
    radial-gradient(circle at 15% 80%, rgba(0,180,255,.12), transparent 35%),
    radial-gradient(circle at 90% 60%, rgba(190,60,255,.15), transparent 35%);
  animation: ambient 12s ease-in-out infinite alternate;
}

@keyframes ambient {
  from { opacity: .5; }
  to { opacity: 1; }
}

button, input, select, textarea {
  font-family: inherit;
}

button {
  color: inherit;
  cursor: pointer;
}

/* =====================================================
   CINEMATIC INTRO
===================================================== */

#cinemaIntro {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  background: #070713;
  transition: opacity 1.2s ease, visibility 1.2s ease;
}

#cinemaIntro.fade-away {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

.intro-content h1 {
  font-size: clamp(35px, 8vw, 75px);
  font-weight: 900;
  letter-spacing: -3px;
}

.intro-content h1 span,
.footer-brand span {
  color: var(--purple);
}

.intro-credit {
  color: #b7a2ff;
  letter-spacing: 7px;
  font-size: 11px;
  margin-top: 10px;
}

.intro-line {
  height: 3px;
  width: 80px;
  margin: 30px auto;
  background: linear-gradient(90deg, var(--blue), var(--pink));
  border-radius: 20px;
}

.intro-content h2 {
  font-size: clamp(12px, 3vw, 20px);
  letter-spacing: 3px;
}

.intro-subtitle {
  color: var(--muted);
  font-size: 10px;
  letter-spacing: 5px;
  margin-top: 15px;
}

/* =====================================================
   MAIN LAYOUT
===================================================== */

.app-layout {
  min-height: 100vh;
  display: flex;
  padding: 22px;
  gap: 18px;
  max-width: 1800px;
  margin: auto;
}

/* =====================================================
   FLOATING SIDEBAR
===================================================== */

.sidebar {
  width: 76px;
  min-width: 76px;
  height: calc(100vh - 44px);
  position: sticky;
  top: 22px;
  align-self: flex-start;
  border: 1px solid var(--border);
  border-radius: 30px;
  background: rgba(15,17,45,.72);
  backdrop-filter: blur(25px);
  -webkit-backdrop-filter: blur(25px);
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 22px 10px;
  z-index: 50;
  box-shadow: var(--shadow);
}

.sidebar-logo {
  font-size: 23px;
  font-weight: 900;
  color: white;
  margin-bottom: 55px;
}

.sidebar-logo span {
  color: var(--purple);
}

.side-navigation {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.sidebar button {
  width: 45px;
  height: 45px;
  border: 1px solid transparent;
  border-radius: 50%;
  background: transparent;
  color: #b6b8d4;
  font-size: 21px;
  transition: .3s;
}

.sidebar button:hover,
.sidebar button.active {
  background: linear-gradient(135deg, #7551ff, #348cff);
  color: white;
  box-shadow: 0 0 25px rgba(113,80,255,.55);
}

.sidebar-bottom {
  margin-top: auto;
}

/* =====================================================
   MAIN AREA
===================================================== */

.main-area {
  flex: 1;
  min-width: 0;
}

/* =====================================================
   TOP HEADER
===================================================== */

.top-header {
  min-height: 72px;
  padding: 12px 22px;
  border: 1px solid var(--border);
  border-radius: 22px;
  background: rgba(255,255,255,.065);
  backdrop-filter: blur(25px);
  -webkit-backdrop-filter: blur(25px);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  box-shadow: var(--shadow);
}

.brand {
  display: flex;
  flex-direction: column;
  gap: 4px;
  white-space: nowrap;
}

.brand-name {
  font-size: 16px;
  font-weight: 900;
  letter-spacing: -.5px;
}

.brand-credit {
  color: #b8a4ff;
  font-size: 9px;
  letter-spacing: 3px;
}

.main-navigation {
  display: flex;
  gap: 8px;
  align-items: center;
}

.main-navigation button {
  border: 0;
  background: transparent;
  color: var(--muted);
  padding: 11px 15px;
  border-radius: 30px;
  font-size: 12px;
  transition: .3s;
}

.main-navigation button:hover,
.main-navigation button.active {
  background: linear-gradient(135deg, #754dff, #a548da);
  color: white;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 12px;
}

.admin-key,
.profile {
  width: 37px;
  height: 37px;
  border-radius: 50%;
  border: 1px solid var(--border);
  background: var(--glass);
}

.header-right input {
  width: 180px;
  padding: 12px 15px;
  border-radius: 30px;
  border: 1px solid var(--border);
  background: rgba(0,0,0,.2);
  color: white;
  outline: none;
  font-size: 11px;
}

.header-right input:focus {
  border-color: var(--purple);
  box-shadow: 0 0 15px rgba(135,87,255,.2);
}

.header-right input::placeholder {
  color: #999bb9;
}

/* =====================================================
   DASHBOARD GRID
===================================================== */

.dashboard-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 290px;
  gap: 20px;
  margin-top: 22px;
}

.primary-content {
  min-width: 0;
}

/* =====================================================
   HERO SECTION
===================================================== */

.hero {
  position: relative;
  min-height: 390px;
  border: 1px solid var(--border);
  border-radius: 28px;
  overflow: hidden;
  display: flex;
  align-items: center;
  padding: 40px;
  background:
    linear-gradient(90deg, rgba(5,7,22,.95), rgba(5,7,22,.65), rgba(5,7,22,.08)),
    url("https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?w=1600") center/cover;
  box-shadow: var(--shadow);
}

.hero::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(0deg, rgba(9,9,30,.5), transparent 55%);
  pointer-events: none;
}

.hero-content {
  position: relative;
  z-index: 2;
  max-width: 510px;
}

.eyebrow {
  display: inline-block;
  color: #c3aaff;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 2px;
  margin-bottom: 16px;
}

.hero h1 {
  font-size: clamp(32px, 5vw, 56px);
  line-height: .98;
  font-weight: 900;
  letter-spacing: -2px;
}

.hero h1 span {
  color: #a16bff;
}

.hero-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 13px;
  margin: 22px 0;
  color: #dddaf5;
  font-size: 11px;
}

.hero p {
  max-width: 420px;
  color: #c0c1d5;
  line-height: 1.8;
  font-size: 12px;
}

.hero-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}

.btn-primary,
.btn-secondary {
  padding: 13px 20px;
  border-radius: 30px;
  font-size: 11px;
  font-weight: 800;
  border: 1px solid var(--border);
  transition: .3s;
}

.btn-primary {
  background: linear-gradient(135deg, #8757ff, #477dff);
  color: white;
  border: 0;
  box-shadow: 0 5px 25px rgba(110,80,255,.35);
}

.btn-secondary {
  background: rgba(255,255,255,.1);
  color: white;
  backdrop-filter: blur(10px);
}

.btn-primary:hover,
.btn-secondary:hover {
  transform: translateY(-3px);
  filter: brightness(1.2);
}

.hero-glow {
  position: absolute;
  width: 250px;
  height: 250px;
  right: 5%;
  bottom: -120px;
  background: #874dff;
  filter: blur(110px);
  opacity: .3;
}

/* =====================================================
   CONTENT SECTIONS
===================================================== */

.content-section {
  margin-top: 30px;
}

.section-heading {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 15px;
  margin-bottom: 18px;
}

.section-heading .eyebrow {
  margin-bottom: 7px;
}

.section-heading h2 {
  font-size: 21px;
  font-weight: 800;
}

#resultCount {
  color: var(--muted);
  font-size: 10px;
}

/* =====================================================
   GENRE FILTERS
===================================================== */

.categories {
  display: flex;
  gap: 9px;
  overflow-x: auto;
  padding: 3px 0 15px;
  scrollbar-width: none;
}

.categories::-webkit-scrollbar {
  display: none;
}

.category {
  flex-shrink: 0;
  border: 1px solid var(--border);
  background: rgba(255,255,255,.055);
  color: #c5c5dc;
  border-radius: 30px;
  padding: 10px 17px;
  font-size: 10px;
  font-weight: 700;
  transition: .3s;
}

.category:hover,
.category.active {
  color: white;
  border-color: transparent;
  background: linear-gradient(135deg, #7950ff, #398bff);
  box-shadow: 0 5px 20px rgba(100,75,255,.3);
}

/* =====================================================
   MOVIE GRID
===================================================== */

.movie-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 15px;
}

.movie-card {
  min-width: 0;
  position: relative;
  overflow: hidden;
  border-radius: 19px;
  border: 1px solid var(--border);
  background: rgba(255,255,255,.075);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  box-shadow: 0 8px 25px rgba(0,0,0,.2);
  transition: transform .35s, border-color .35s, box-shadow .35s;
  animation: cardIn .5s ease both;
}

.movie-card:hover {
  transform: translateY(-7px) scale(1.025);
  border-color: rgba(150,115,255,.7);
  box-shadow: 0 15px 35px rgba(80,55,200,.25);
}

@keyframes cardIn {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.movie-poster {
  width: 100%;
  height: 190px;
  display: block;
  object-fit: cover;
  background: #17172b;
}

.movie-info {
  padding: 12px;
}

.movie-info h3 {
  font-size: 12px;
  font-weight: 800;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-bottom: 9px;
}

.movie-info p {
  color: #aeb0c9;
  font-size: 9px;
  line-height: 1.6;
}

.movie-actions {
  display: flex;
  align-items: center;
  gap: 7px;
  margin-top: 12px;
}

.movie-more {
  flex: 1;
  padding: 9px 7px;
  border: 0;
  border-radius: 9px;
  background: linear-gradient(135deg, #7651ff, #438bff);
  color: white;
  font-size: 9px;
  font-weight: 800;
  white-space: nowrap;
}

.movie-save {
  padding: 8px 11px;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: rgba(255,255,255,.1);
  color: white;
  font-size: 13px;
}

.movie-more:hover,
.movie-save:hover {
  filter: brightness(1.2);
  transform: translateY(-2px);
}

/* =====================================================
   HORIZONTAL MOVIE ROWS
===================================================== */

.horizontal-row {
  display: flex;
  gap: 14px;
  overflow-x: auto;
  padding: 5px 2px 15px;
  scrollbar-width: thin;
  scrollbar-color: #7651ff transparent;
}

.horizontal-row .movie-card {
  flex: 0 0 165px;
}

.horizontal-row .movie-poster {
  height: 165px;
}

/* =====================================================
   RIGHT GLASS PANEL
===================================================== */

.right-panel {
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-width: 0;
}

.glass-panel {
  padding: 18px;
  border: 1px solid var(--border);
  border-radius: 24px;
  background: rgba(255,255,255,.065);
  backdrop-filter: blur(25px);
  -webkit-backdrop-filter: blur(25px);
  box-shadow: var(--shadow);
}

.panel-heading {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 18px;
}

.panel-heading h2 {
  font-size: 14px;
  font-weight: 800;
}

.panel-heading span {
  font-size: 9px;
  color: #b9a3ff;
  cursor: pointer;
}

/* =====================================================
   TRAILER CARDS
===================================================== */

.trailer-list {
  display: flex;
  flex-direction: column;
  gap: 13px;
}

.trailer-card {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  transition: .3s;
}

.trailer-card:hover {
  transform: translateX(4px);
}

.trailer-placeholder {
  width: 95px;
  height: 65px;
  flex-shrink: 0;
  border-radius: 12px;
  display: grid;
  place-items: center;
  font-size: 20px;
  background-size: cover;
  background-position: center;
  border: 1px solid var(--border);
}

.trailer-one {
  background-image: linear-gradient(#0004,#0007),url("https://images.unsplash.com/photo-1478720568477-152d9b164e26?w=300");
}

.trailer-two {
  background-image: linear-gradient(#0004,#0007),url("https://images.unsplash.com/photo-1511497584788-876760111969?w=300");
}

.trailer-three {
  background-image: linear-gradient(#0004,#0007),url("https://images.unsplash.com/photo-1485846234645-a62644f84728?w=300");
}

.trailer-info {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
}

.trailer-info strong {
  font-size: 10px;
}

.trailer-info small {
  font-size: 9px;
  color: var(--muted);
}

/* =====================================================
   CONTINUE WATCHING
===================================================== */

.continue-list {
  display: flex;
  flex-direction: column;
  gap: 13px;
}

.continue-item {
  display: flex;
  align-items: center;
  gap: 11px;
  cursor: pointer;
  padding: 5px;
  border-radius: 10px;
  transition: .3s;
}

.continue-item:hover {
  background: var(--glass-light);
}

.continue-item img {
  width: 48px;
  height: 48px;
  border-radius: 9px;
  object-fit: cover;
}

.continue-item strong {
  font-size: 10px;
}

/* =====================================================
   GENRE CARDS
===================================================== */

.genre-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 9px;
}

.genre-card {
  padding: 17px 8px;
  border: 1px solid var(--border);
  border-radius: 12px;
  background: rgba(255,255,255,.07);
  color: white;
  font-size: 9px;
  font-weight: 800;
  transition: .3s;
}

.genre-card:hover {
  background: linear-gradient(135deg, #7950ff, #398bff);
  transform: translateY(-3px);
}

/* =====================================================
   FOOTER
===================================================== */

footer {
  margin-top: 35px;
  padding: 25px 10px;
  border-top: 1px solid var(--border);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
}

.footer-brand {
  font-size: 16px;
  font-weight: 900;
}

.footer-brand small {
  display: block;
  color: #b7a2ff;
  font-size: 9px;
  letter-spacing: 3px;
  margin-top: 5px;
}

.footer-links {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.footer-links a {
  color: var(--muted);
  text-decoration: none;
  font-size: 10px;
}

footer > p {
  width: 100%;
  color: #8587a5;
  font-size: 9px;
}

/* =====================================================
   MODALS
===================================================== */

.modal {
  position: fixed;
  inset: 0;
  z-index: 500;
  background: rgba(2,3,15,.82);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  display: none;
  align-items: center;
  justify-content: center;
  padding: 18px;
}

.modal.open {
  display: flex;
  animation: modalFade .25s ease;
}

@keyframes modalFade {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal-content,
.player-content {
  width: min(650px, 100%);
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  border: 1px solid var(--border);
  border-radius: 25px;
  padding: 25px;
  background: rgba(19,19,48,.96);
  box-shadow: 0 20px 80px #0008;
}

.close-modal {
  position: absolute;
  right: 15px;
  top: 12px;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid var(--border);
  background: rgba(255,255,255,.12);
  color: white;
  font-size: 22px;
  z-index: 5;
}

#modalPoster {
  width: 145px;
  max-height: 210px;
  object-fit: cover;
  border-radius: 15px;
  margin-bottom: 18px;
}

.modal-info h2 {
  font-size: 25px;
  margin-bottom: 12px;
}

.modal-info p {
  color: #bfc0d6;
  font-size: 12px;
  line-height: 1.8;
  margin-bottom: 12px;
}

/* =====================================================
   VIDEO PLAYER
===================================================== */

.player-content {
  width: min(850px, 100%);
}

.player-content h2 {
  font-size: 17px;
  margin: 5px 45px 20px 0;
}

#moviePlayer {
  width: 100%;
  max-height: 65vh;
  background: black;
  border-radius: 14px;
}

.player-note {
  color: var(--muted);
  font-size: 10px;
  margin-top: 13px;
}

/* =====================================================
   ADMIN
===================================================== */

.admin-box {
  max-width: 420px;
}

.admin-box h2,
.admin-dashboard h2 {
  font-size: 19px;
  margin-bottom: 10px;
}

.admin-box > p,
.admin-dashboard > p {
  color: var(--muted);
  font-size: 11px;
  margin-bottom: 20px;
}

.admin-box input,
.admin-dashboard input,
.admin-dashboard select,
.admin-dashboard textarea {
  width: 100%;
  padding: 13px;
  margin-bottom: 12px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: rgba(255,255,255,.07);
  color: white;
  outline: none;
  font-size: 11px;
}

.admin-dashboard select option {
  background: #17172d;
  color: white;
}

.admin-dashboard textarea {
  min-height: 90px;
  resize: vertical;
}

.admin-box .btn-primary,
.admin-dashboard > .btn-primary {
  width: 100%;
}

#adminError {
  color: #ff7070;
  font-size: 11px;
}

.admin-dashboard {
  max-width: 600px;
}

.admin-dashboard h3 {
  font-size: 12px;
  margin: 23px 0 14px;
  color: #bba7ff;
  letter-spacing: 1px;
}

.admin-dashboard label {
  display: block;
  color: var(--muted);
  font-size: 10px;
  margin: 7px 0;
}

.admin-dashboard .admin-check {
  display: flex;
  align-items: center;
  gap: 10px;
}

.admin-check input {
  width: auto;
  margin: 0;
}

.admin-stats {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

.admin-stats div {
  padding: 18px;
  border-radius: 14px;
  background: var(--glass);
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.admin-stats strong {
  font-size: 25px;
}

.admin-stats span {
  color: var(--muted);
  font-size: 10px;
}

.admin-content-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px;
  margin-bottom: 8px;
  border-radius: 10px;
  background: var(--glass);
  font-size: 10px;
}

.admin-content-item strong {
  flex: 1;
}

.admin-content-item button {
  background: #d83f67;
  color: white;
  border: 0;
  border-radius: 8px;
  padding: 8px;
  font-size: 9px;
}

/* =====================================================
   LOADING / EMPTY STATES
===================================================== */

.loading,
.empty-message {
  color: var(--muted);
  font-size: 12px;
  padding: 25px 10px;
  text-align: center;
}

.loading {
  animation: pulse 1.2s infinite alternate;
}

@keyframes pulse {
  from { opacity: .45; }
  to { opacity: 1; }
}

/* =====================================================
   TABLET
===================================================== */

@media (max-width: 1100px) {
  .dashboard-layout {
    grid-template-columns: minmax(0, 1fr) 250px;
  }

  .movie-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .main-navigation {
    gap: 0;
  }

  .main-navigation button {
    padding: 10px;
  }
}

/* =====================================================
   MOBILE
===================================================== */

@media (max-width: 760px) {

  .app-layout {
    padding: 12px;
    gap: 0;
    padding-bottom: 95px;
  }

  .sidebar {
    position: fixed;
    top: auto;
    bottom: 12px;
    left: 12px;
    right: 12px;
    width: auto;
    min-width: 0;
    height: 76px;
    border-radius: 28px;
    padding: 8px 15px;
    flex-direction: row;
    justify-content: center;
    background: rgba(22,20,58,.91);
    backdrop-filter: blur(25px);
    -webkit-backdrop-filter: blur(25px);
  }

  .sidebar-logo,
  .sidebar-bottom {
    display: none;
  }

  .side-navigation {
    flex-direction: row;
    justify-content: space-around;
    align-items: center;
    width: 100%;
    gap: 12px;
  }

  .sidebar button {
    width: 52px;
    height: 52px;
    font-size: 22px;
  }

  .top-header {
    padding: 13px;
    border-radius: 19px;
    flex-wrap: wrap;
    gap: 12px;
  }

  .brand-name {
    font-size: 14px;
  }

  .main-navigation {
    order: 3;
    width: 100%;
    justify-content: space-around;
    overflow-x: auto;
  }

  .main-navigation button {
    font-size: 10px;
  }

  .header-right {
    margin-left: auto;
    gap: 7px;
  }

  .header-right input {
    width: min(35vw, 145px);
    padding: 10px;
  }

  .dashboard-layout {
    display: flex;
    flex-direction: column;
    gap: 22px;
    margin-top: 15px;
  }

  .hero {
    min-height: 310px;
    padding: 24px;
    border-radius: 23px;
    background-position: center;
  }

  .hero h1 {
    font-size: 36px;
  }

  .hero p {
    font-size: 11px;
  }

  .hero-meta {
    gap: 9px;
    font-size: 9px;
    margin: 15px 0;
  }

  .hero-buttons {
    margin-top: 18px;
  }

  .section-heading h2 {
    font-size: 18px;
  }

  .movie-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .movie-poster {
    height: 190px;
  }

  .movie-info {
    padding: 10px;
  }

  .movie-info h3 {
    font-size: 11px;
  }

  .movie-info p {
    font-size: 9px;
  }

  .movie-more {
    font-size: 8px;
    padding: 9px 5px;
  }

  .movie-save {
    padding: 8px 10px;
  }

  .horizontal-row .movie-card {
    flex-basis: 145px;
  }

  .horizontal-row .movie-poster {
    height: 145px;
  }

  .right-panel {
    display: grid;
    grid-template-columns: 1fr;
  }

  .glass-panel {
    padding: 16px;
  }

  footer {
    margin-top: 25px;
  }
}

/* =====================================================
   SMALL PHONES
===================================================== */

@media (max-width: 380px) {

  .app-layout {
    padding-left: 9px;
    padding-right: 9px;
  }

  .hero {
    padding: 19px;
    min-height: 290px;
  }

  .hero h1 {
    font-size: 30px;
  }

  .movie-poster {
    height: 165px;
  }

  .movie-grid {
    gap: 9px;
  }

  .movie-info {
    padding: 8px;
  }

  .header-right input {
    width: 110px;
  }
}

/* REDUCED MOTION */

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: .01ms !important;
    transition-duration: .01ms !important;
  }
}

.video-frame {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #000;
  overflow: hidden;
  border-radius: 14px;
}

.video-frame iframe {
  width: 100%;
  height: 100%;
  border: 0;
  display: block;
}

.player-content {
  width: min(950px, 95vw);
}


</style>
</head>
<body>

<!-- CINEMATIC INTRO -->
<div id="cinemaIntro">
  <div class="intro-content">
    <h1>WATCH WITH<span>™</span></h1>
    <p class="intro-credit">BY QADIR</p>
    <div class="intro-line"></div>
    <h2>WELCOME TO A WORLD OF CINEMA</h2>
    <p class="intro-subtitle">A CINEMATIC EXPERIENCE</p>
  </div>
</div>

<div class="app-layout">

  <!-- FLOATING SIDEBAR -->
  <aside class="sidebar">
    <div class="sidebar-logo">W<span>W</span></div>

    <nav class="side-navigation">
      <button class="nav-link active" data-page="home" title="Home">▦</button>
      <button class="nav-link" data-page="movies" title="Movies">⌂</button>
      <button class="nav-link" data-page="shows" title="TV Shows">▣</button>
      <button class="nav-link" data-page="mylist" title="My List">♡</button>
    </nav>

    <div class="sidebar-bottom">
      <button title="Settings">⚙</button>
    </div>
  </aside>

  <!-- MAIN AREA -->
  <div class="main-area">

    <!-- TOP NAVIGATION -->
    <header class="top-header">
      <div class="brand">
        <span class="brand-name">▶ WATCH WITH™</span>
        <span class="brand-credit">BY QADIR</span>
      </div>

      <nav class="main-navigation">
        <button class="nav-link active" data-page="home">Home</button>
        <button class="nav-link" data-page="movies">Movies</button>
        <button class="nav-link" data-page="shows">TV Series</button>
        <button class="nav-link" data-page="mylist">My List</button>
      </nav>

      <div class="header-right">
        <button id="adminKey" class="admin-key" title="Admin Login">🔑</button>
        <input id="searchInput" type="search" placeholder="Search movies...">
        <button class="profile" title="Profile">◉</button>
      </div>
    </header>

    <!-- DASHBOARD -->
    <main class="dashboard-layout">

      <div class="primary-content">

        <!-- DYNAMIC FEATURED MOVIE -->
        <section class="hero" id="hero">
          <div class="hero-content">
            <span class="eyebrow" id="heroEyebrow">DISCOVER CINEMA</span>

            <h1 id="heroTitle">YOUR NEXT<br>FAVOURITE FILM<span>.</span></h1>

            <div class="hero-meta" id="heroMeta">
              <span>Discover movies from around the world</span>
            </div>

            <p id="heroDescription">
              Explore movies and television from the world's cinema collection.
            </p>

            <div class="hero-buttons">
              <button class="btn-primary" id="exploreBtn">
                ▶ Explore Movies
              </button>

              <button class="btn-secondary" id="featuredBtn">
                ⓘ More Info
              </button>
            </div>
          </div>

          <div class="hero-glow"></div>
        </section>

        <!-- MOVIE CATALOGUE -->
        <section class="content-section" id="catalogue">
          <div class="section-heading">
            <div>
              <span class="eyebrow">DISCOVER CINEMA</span>
              <h2 id="sectionTitle">Popular Movies</h2>
            </div>
            <span id="resultCount">Waiting for TMDB</span>
          </div>

          <div class="categories" id="categories">
            <button class="category active" data-genre="All">All</button>
            <button class="category" data-genre="Action">Action</button>
            <button class="category" data-genre="Sci-Fi">Sci-Fi</button>
            <button class="category" data-genre="Adventure">Adventure</button>
            <button class="category" data-genre="Drama">Drama</button>
            <button class="category" data-genre="Animation">Animation</button>
            <button class="category" data-genre="Thriller">Thriller</button>
          </div>

          <div class="movie-grid" id="movieGrid">
            <p class="empty-message">
              Real movie results will appear here when TMDB is connected.
            </p>
          </div>
        </section>

        <!-- NEW RELEASES -->
        <section class="content-section">
          <div class="section-heading">
            <div>
              <span class="eyebrow">LATEST CINEMA</span>
              <h2>New Releases</h2>
            </div>
          </div>

          <div class="horizontal-row" id="newReleasesGrid">
            <p class="empty-message">Waiting for TMDB movie data.</p>
          </div>
        </section>

        <!-- TOP RATED -->
        <section class="content-section">
          <div class="section-heading">
            <div>
              <span class="eyebrow">CINEMA FAVOURITES</span>
              <h2>Top Rated Movies</h2>
            </div>
          </div>

          <div class="horizontal-row" id="awardGrid">
            <p class="empty-message">Waiting for TMDB movie data.</p>
          </div>
        </section>

      </div>

      <!-- RIGHT GLASS PANEL -->
      <aside class="right-panel">

        <!-- TRAILERS -->
        <section class="glass-panel trailer-panel">
          <div class="panel-heading">
            <h2>Movie Trailers</h2>
            <span>SEE ALL ›</span>
          </div>

          <div class="trailer-list" id="trailerGrid">
            <p class="empty-message">
              Official trailers will appear here when available.
            </p>
          </div>
        </section>

        <!-- CONTINUE WATCHING -->
        <section class="glass-panel continue-panel">
          <div class="panel-heading">
            <h2>Continue Watching</h2>
          </div>

          <div class="continue-list" id="continueGrid">
            <p class="empty-message">
              Your recently watched titles will appear here.
            </p>
          </div>
        </section>

        <!-- GENRES -->
        <section class="glass-panel genres-panel">
          <div class="panel-heading">
            <h2>Explore Genres</h2>
          </div>

          <div class="genre-grid">
            <button class="genre-card">SCI-FI</button>
            <button class="genre-card">ACTION</button>
            <button class="genre-card">DRAMA</button>
            <button class="genre-card">FANTASY</button>
            <button class="genre-card">ADVENTURE</button>
          </div>
        </section>

      </aside>
    </main>

    <!-- FOOTER -->
    <footer>
      <div class="footer-brand">
        WATCH WITH<span>™</span>
        <small>BY QADIR</small>
      </div>

      <div class="footer-links">
        <a href="#">Account</a>
        <a href="#">Help Center</a>
        <a href="#">Terms</a>
        <a href="#">Privacy</a>
      </div>

      <p>© 2026 WATCH WITH. All rights reserved.</p>
    </footer>

  </div>
</div>

<!-- MOVIE DETAILS -->
<div class="modal" id="movieModal">
  <div class="modal-content">
    <button class="close-modal" data-close="movieModal">×</button>

    <img id="modalPoster" src="" alt="Movie poster">

    <div class="modal-info">
      <span class="eyebrow">WATCH WITH COLLECTION</span>
      <h2 id="modalTitle">Movie details</h2>
      <p id="modalMeta"></p>
      <p id="modalDescription"></p>

      <div class="hero-buttons">
        <button class="btn-primary" id="watchBtn">▶ Watch</button>
        <button class="btn-secondary" id="saveBtn">+ My List</button>
      </div>
    </div>
  </div>
</div>


<!-- WATCH WITH BUILT-IN PLAYER -->
<div class="modal" id="playerModal">
  <div class="player-content">
    <button class="close-modal" data-close="playerModal">×</button>

    <h2 id="playerTitle">WATCH WITH PLAYER</h2>

    <div class="video-frame">
      <iframe
        id="movieFrame"
        src=""
        title="WATCH WITH Video Player"
        allow="autoplay; encrypted-media; fullscreen; picture-in-picture"
        allowfullscreen>
      </iframe>
    </div>

    <p class="player-note">
      WATCH WITH™ BY QADIR
    </p>
  </div>
</div>

<!-- ADMIN LOGIN -->
<div class="modal" id="adminLoginModal">
  <div class="modal-content admin-box">
    <button class="close-modal" data-close="adminLoginModal">×</button>

    <h2>WATCH WITH™ ADMIN</h2>
    <p>Administrator access</p>

    <input id="adminUsername" placeholder="Username"
      autocomplete="username">

    <input id="adminPassword" type="password"
      placeholder="Password" autocomplete="current-password">

    <p id="adminError"></p>

    <button class="btn-primary" id="adminLoginBtn">
      ACCESS DASHBOARD
    </button>
  </div>
</div>

<!-- ADMIN DASHBOARD -->
<div class="modal" id="adminDashboard">
  <div class="modal-content admin-dashboard">
    <button class="close-modal" data-close="adminDashboard">×</button>

    <h2>ADMIN CONTROL CENTER</h2>
    <p>WATCH WITH™ BY QADIR</p>

    <div class="admin-stats">
      <div><strong id="adminMovieCount">0</strong><span>Movies</span></div>
      <div><strong id="adminVideoCount">0</strong><span>Videos</span></div>
    </div>

    <h3>ADD NEW CONTENT</h3>

    <input id="contentTitle" placeholder="Movie / Show title">

    <select id="contentType">
      <option value="Movie">Movie</option>
      <option value="TV Show">TV Show</option>
    </select>

    <input id="contentGenre" placeholder="Genre">
    <input id="contentYear" type="number" placeholder="Release year">
    <input id="contentRating" type="number" min="0" max="10"
      step="0.1" placeholder="Rating">

    <textarea id="contentDescription"
      placeholder="Description"></textarea>

    <label>Poster image</label>
    <input id="posterUpload" type="file" accept="image/*">

    <label>Backdrop image</label>
    <input id="backdropUpload" type="file" accept="image/*">

    <label>Authorised video file</label>
    <input id="videoUpload" type="file" accept="video/*">

    <input id="streamUrl" type="url"
      placeholder="Authorised streaming URL (optional)">

    <label class="admin-check">
      <input type="checkbox" id="featureContent">
      Feature on homepage
    </label>

    <button class="btn-primary" id="addContentBtn">
      ADD CONTENT
    </button>

    <h3>YOUR CONTENT</h3>
    <div id="adminContentList"></div>

    <button class="btn-secondary" id="adminLogout">
      LOG OUT
    </button>
  </div>
</div>

<script src="script.js"></script>


<script>

/* =====================================================
   WATCH WITH™ BY QADIR
   TMDB CONNECTED WEBSITE
===================================================== */

/* 1. TMDB CONFIGURATION */

const TMDB_API_KEY = "7d6531f5b3e02200011784e82a7c668a";

const TMDB_BASE = "https://api.themoviedb.org/3";
const TMDB_IMAGE = "https://image.tmdb.org/t/p/w500";
const TMDB_BACKDROP = "https://image.tmdb.org/t/p/w1280";

const STORAGE = {
  saved: "watchWithSaved",
  recent: "watchWithRecent",
  custom: "watchWithCustom"
};

const genreNames = {
  28: "Action",
  12: "Adventure",
  16: "Animation",
  18: "Drama",
  27: "Horror",
  35: "Comedy",
  53: "Thriller",
  878: "Sci-Fi",
  14: "Fantasy",
  10749: "Romance",
  9648: "Mystery",
  80: "Crime",
  99: "Documentary"
};

const genreIds = {
  "Action": 28,
  "Adventure": 12,
  "Animation": 16,
  "Drama": 18,
  "Horror": 27,
  "Comedy": 35,
  "Thriller": 53,
  "Sci-Fi": 878,
  "Fantasy": 14
};

/* 2. WEBSITE STATE */

let movies = [];
let allMovies = [];
let popularMovies = [];
let upcomingMovies = [];
let topRatedMovies = [];
let tvShows = [];

let currentGenre = "All";
let currentPage = "home";
let selectedMovie = null;

let savedMovies = readStorage(STORAGE.saved, []);
let recentMovies = readStorage(STORAGE.recent, []);
let customMovies = readStorage(STORAGE.custom, []);

let temporaryVideoUrls = {};
let loadingMovies = false;
let searchTimer = null;

/* 3. STORAGE HELPERS */

function readStorage(key, fallback) {
  try {
    return JSON.parse(localStorage.getItem(key)) ?? fallback;
  } catch {
    return fallback;
  }
}

function saveStorage(key, value) {
  try {
    localStorage.setItem(key, JSON.stringify(value));
    return true;
  } catch (error) {
    console.warn("Storage limit reached:", error);
    return false;
  }
}

/* 4. HTML ELEMENTS */

const movieGrid = document.getElementById("movieGrid");
const searchInput = document.getElementById("searchInput");
const resultCount = document.getElementById("resultCount");
const sectionTitle = document.getElementById("sectionTitle");

const movieModal = document.getElementById("movieModal");
const playerModal = document.getElementById("playerModal");

const modalPoster = document.getElementById("modalPoster");
const modalTitle = document.getElementById("modalTitle");
const modalMeta = document.getElementById("modalMeta");
const modalDescription = document.getElementById("modalDescription");

const moviePlayer = document.getElementById("moviePlayer");
const playerTitle = document.getElementById("playerTitle");

/* 5. TMDB HELPERS */

function hasApiKey() {
  return (
    TMDB_API_KEY &&
    !TMDB_API_KEY.includes("PASTE_YOUR")
  );
}

async function tmdbRequest(endpoint, params = {}) {
  if (!hasApiKey()) {
    throw new Error("Add your TMDB API key in script.js first.");
  }

  const url = new URL(TMDB_BASE + endpoint);

  url.searchParams.set("api_key", TMDB_API_KEY);
  url.searchParams.set("language", "en-US");

  Object.entries(params).forEach(([key, value]) => {
    if (value !== undefined && value !== null) {
      url.searchParams.set(key, value);
    }
  });

  const response = await fetch(url);

  if (!response.ok) {
    throw new Error(`TMDB request failed: ${response.status}`);
  }

  return response.json();
}

function convertTMDBItem(item, type = "Movie") {
  const isShow = type === "TV Show";

  const firstGenre = item.genre_ids?.[0];

  return {
    id: `tmdb-${isShow ? "tv" : "movie"}-${item.id}`,
    tmdbId: item.id,
    title: isShow
      ? item.name || item.original_name
      : item.title || item.original_title,
    genre: genreNames[firstGenre] || "Cinema",
    genreIds: item.genre_ids || [],
    year: (
      isShow
        ? item.first_air_date
        : item.release_date
    )?.slice(0, 4) || "Unknown",
    rating: Number(item.vote_average || 0).toFixed(1),
    description: item.overview || "No description available.",
    poster: item.poster_path
      ? TMDB_IMAGE + item.poster_path
      : "",
    backdrop: item.backdrop_path
      ? TMDB_BACKDROP + item.backdrop_path
      : "",
    type,
    videoUrl: "",
    streamUrl: ""
  };
}

function getGenreNames(movie) {
  if (movie.genreIds?.length) {
    return movie.genreIds.map(id => genreNames[id]).filter(Boolean);
  }

  return movie.genre ? [movie.genre] : [];
}

/* 6. MOVIE CARD CREATOR */

function createMovieCard(movie) {
  const card = document.createElement("article");
  card.className = "movie-card";

  const poster = document.createElement("img");
  poster.className = "movie-poster";
  poster.alt = movie.title;
  poster.loading = "lazy";

  if (movie.poster) {
    poster.src = movie.poster;
  } else {
    poster.style.display = "none";
  }

  const info = document.createElement("div");
  info.className = "movie-info";

  const title = document.createElement("h3");
  title.textContent = movie.title;

  const details = document.createElement("p");
  details.textContent =
    `${movie.year || "Unknown"} • ${movie.genre || "Cinema"} • ★ ${movie.rating || "N/A"}`;

  const actions = document.createElement("div");
  actions.className = "movie-actions";

  const moreButton = document.createElement("button");
  moreButton.className = "movie-more";
  moreButton.textContent = "MORE INFO";

  moreButton.addEventListener("click", () => openMovie(movie));

  const saveButton = document.createElement("button");
  saveButton.className = "movie-save";
  saveButton.textContent =
    savedMovies.includes(movie.id) ? "♥" : "♡";

  saveButton.addEventListener("click", () => {
    toggleSaved(movie);
    saveButton.textContent =
      savedMovies.includes(movie.id) ? "♥" : "♡";
  });

  actions.append(moreButton, saveButton);
  info.append(title, details, actions);
  card.append(poster, info);

  card.addEventListener("click", event => {
    if (!event.target.closest("button")) {
      openMovie(movie);
    }
  });

  return card;
}

/* 7. EMPTY STATES */

function showEmpty(container, message) {
  if (!container) return;

  container.innerHTML = "";

  const paragraph = document.createElement("p");
  paragraph.className = "empty-message";
  paragraph.textContent = message;

  container.appendChild(paragraph);
}

/* 8. MAIN MOVIE RENDERER */

function renderMovies() {
  if (!movieGrid) return;

  movieGrid.innerHTML = "";

  const searchTerm = searchInput
    ? searchInput.value.trim().toLowerCase()
    : "";

  let filtered = [...allMovies];

  if (currentPage === "mylist") {
    filtered = filtered.filter(movie =>
      savedMovies.includes(movie.id)
    );
  }

  if (currentPage === "shows") {
    filtered = filtered.filter(movie =>
      movie.type === "TV Show"
    );
  }

  if (currentPage === "movies") {
    filtered = filtered.filter(movie =>
      movie.type === "Movie"
    );
  }

  if (currentGenre !== "All") {
    filtered = filtered.filter(movie =>
      getGenreNames(movie).some(genre =>
        genre.toLowerCase() === currentGenre.toLowerCase()
      )
    );
  }

  if (searchTerm && !hasRemoteSearchResults) {
    filtered = filtered.filter(movie =>
      movie.title.toLowerCase().includes(searchTerm) ||
      getGenreNames(movie).join(" ").toLowerCase().includes(searchTerm) ||
      String(movie.year).includes(searchTerm)
    );
  }

  if (filtered.length === 0) {
    showEmpty(
      movieGrid,
      searchTerm
        ? "No matching titles found."
        : "No movies to display yet. Connect TMDB to discover cinema."
    );
  } else {
    const fragment = document.createDocumentFragment();

    filtered.forEach(movie => {
      fragment.appendChild(createMovieCard(movie));
    });

    movieGrid.appendChild(fragment);
  }

  if (resultCount) {
    resultCount.textContent = `${filtered.length} titles`;
  }
}

/* 9. HERO SECTION */

function renderHero() {
  const hero = document.getElementById("hero");
  const title = document.getElementById("heroTitle");
  const description = document.getElementById("heroDescription");
  const meta = document.getElementById("heroMeta");
  const eyebrow = document.getElementById("heroEyebrow");

  const featured =
    allMovies.find(movie => movie.featured) ||
    popularMovies[0];

  if (!featured) {
    if (title) title.innerHTML = "YOUR NEXT<br>FAVOURITE FILM<span>.</span>";
    if (description) {
      description.textContent =
        "Discover extraordinary stories from around the world.";
    }
    if (meta) meta.textContent = "Your cinema experience starts here.";
    if (eyebrow) eyebrow.textContent = "DISCOVER CINEMA";

    if (hero) {
      hero.style.backgroundImage = "";
    }

    return;
  }

  if (title) {
    title.textContent = featured.title;
  }

  if (description) {
    description.textContent = featured.description;
  }

  if (meta) {
    meta.textContent =
      `${featured.year} • ${featured.genre} • ★ ${featured.rating}`;
  }

  if (eyebrow) {
    eyebrow.textContent = "🔥 NOW TRENDING";
  }

  if (hero && featured.backdrop) {
    hero.style.backgroundImage =
      `linear-gradient(90deg, rgba(8,8,23,.96), rgba(8,8,23,.35)), url("${featured.backdrop}")`;

    hero.style.backgroundSize = "cover";
    hero.style.backgroundPosition = "center";
  }
}

/* 10. MOVIE DETAILS MODAL */

function openMovie(movie) {
  selectedMovie = movie;

  if (modalPoster) {
    modalPoster.src = movie.poster || "";
    modalPoster.style.display = movie.poster ? "" : "none";
  }

  if (modalTitle) {
    modalTitle.textContent = movie.title;
  }

  if (modalMeta) {
    modalMeta.textContent =
      `${movie.year} • ${movie.genre} • ★ ${movie.rating} • ${movie.type}`;
  }

  if (modalDescription) {
    modalDescription.textContent = movie.description;
  }

  const saveButton = document.getElementById("saveBtn");

  if (saveButton) {
    saveButton.textContent =
      savedMovies.includes(movie.id)
        ? "♥ Saved to My List"
        : "+ My List";
  }

  movieModal?.classList.add("open");
}

/* 11. MY LIST */

function toggleSaved(movie) {
  if (savedMovies.includes(movie.id)) {
    savedMovies = savedMovies.filter(id => id !== movie.id);
  } else {
    savedMovies.push(movie.id);
  }

  saveStorage(STORAGE.saved, savedMovies);

  renderMovies();
  renderAdminDashboard();
}

document.getElementById("saveBtn")?.addEventListener("click", () => {
  if (!selectedMovie) return;

  toggleSaved(selectedMovie);

  const button = document.getElementById("saveBtn");

  button.textContent =
    savedMovies.includes(selectedMovie.id)
      ? "♥ Saved to My List"
      : "+ My List";
});

/* 12. CONTINUE WATCHING */

function addToRecent(movie) {
  recentMovies = recentMovies.filter(id => id !== movie.id);
  recentMovies.unshift(movie.id);
  recentMovies = recentMovies.slice(0, 10);

  saveStorage(STORAGE.recent, recentMovies);
  renderContinueWatching();
}

function renderContinueWatching() {
  const container = document.getElementById("continueGrid");

  if (!container) return;

  container.innerHTML = "";

  const recent = recentMovies
    .map(id => allMovies.find(movie => movie.id === id))
    .filter(Boolean);

  if (!recent.length) {
    showEmpty(container, "Your recently watched titles will appear here.");
    return;
  }

  recent.forEach(movie => {
    const item = document.createElement("div");
    item.className = "continue-item";

    const image = document.createElement("img");
    image.src = movie.poster || "";
    image.alt = movie.title;

    const title = document.createElement("strong");
    title.textContent = movie.title;

    item.append(image, title);
    item.addEventListener("click", () => openMovie(movie));

    container.appendChild(item);
  });
}

/* 13. NEW RELEASES */

function renderNewReleases() {
  const container = document.getElementById("newReleasesGrid");

  if (!container) return;

  container.innerHTML = "";

  if (!upcomingMovies.length) {
    showEmpty(container, "New releases will appear here when TMDB loads.");
    return;
  }

  upcomingMovies.forEach(movie => {
    container.appendChild(createMovieCard(movie));
  });
}

/* 14. TOP RATED */

function renderAwardMovies() {
  const container = document.getElementById("awardGrid");

  if (!container) return;

  container.innerHTML = "";

  if (!topRatedMovies.length) {
    showEmpty(container, "Top rated movies will appear here when TMDB loads.");
    return;
  }

  topRatedMovies.forEach(movie => {
    container.appendChild(createMovieCard(movie));
  });
}

/* 15. TRAILERS */

function renderTrailers() {
  const container = document.getElementById("trailerGrid");

  if (!container) return;

  container.innerHTML = "";

  const list = popularMovies.slice(0, 3);

  if (!list.length) {
    showEmpty(container, "Movie trailers will appear here when available.");
    return;
  }

  list.forEach(movie => {
    const card = document.createElement("article");
    card.className = "trailer-card";
    card.style.cursor = "pointer";

    const imageBox = document.createElement("div");
    imageBox.className = "trailer-placeholder";

    if (movie.backdrop) {
      imageBox.style.backgroundImage = `url("${movie.backdrop}")`;
      imageBox.style.backgroundSize = "cover";
      imageBox.style.backgroundPosition = "center";
    }

    const play = document.createElement("span");
    play.textContent = "▶";
    imageBox.appendChild(play);

    const info = document.createElement("div");
    info.className = "trailer-info";

    const name = document.createElement("strong");
    name.textContent = movie.title;

    const subtitle = document.createElement("small");
    subtitle.textContent = "Search for official trailer";

    info.append(name, subtitle);
    card.append(imageBox, info);

    card.addEventListener("click", () => openYouTubeTrailer(movie));

    container.appendChild(card);
  });
}

/* 16. TMDB CATALOGUE LOADER */

async function loadMovieCatalogue() {
  if (loadingMovies) return;

  if (!hasApiKey()) {
    showEmpty(movieGrid, "Add your TMDB API key in script.js to load real movies.");

    if (resultCount) {
      resultCount.textContent = "TMDB API key required";
    }

    renderEverything();
    return;
  }

  loadingMovies = true;

  showEmpty(movieGrid, "Loading real movies from TMDB...");

  try {
    const [popularData, upcomingData, topRatedData, tvData] =
      await Promise.all([
        tmdbRequest("/movie/popular", { page: 1 }),
        tmdbRequest("/movie/upcoming", { page: 1 }),
        tmdbRequest("/movie/top_rated", { page: 1 }),
        tmdbRequest("/tv/popular", { page: 1 })
      ]);

    popularMovies = (popularData.results || [])
      .map(item => convertTMDBItem(item, "Movie"));

    upcomingMovies = (upcomingData.results || [])
      .map(item => convertTMDBItem(item, "Movie"));

    topRatedMovies = (topRatedData.results || [])
      .map(item => convertTMDBItem(item, "Movie"));

    tvShows = (tvData.results || [])
      .map(item => convertTMDBItem(item, "TV Show"));

    movies = [
      ...popularMovies,
      ...upcomingMovies,
      ...topRatedMovies
    ];

    const uniqueMovies = new Map();

    movies.forEach(movie => {
      uniqueMovies.set(movie.id, movie);
    });

    movies = [...uniqueMovies.values()];

    allMovies = [
      ...movies,
      ...tvShows,
      ...customMovies
    ];

    hasRemoteSearchResults = false;

    renderEverything();

    if (resultCount) {
      resultCount.textContent = `${allMovies.length} titles loaded`;
    }

    console.log("TMDB catalogue loaded successfully.");

  } catch (error) {
    console.error("TMDB error:", error);

    allMovies = [...customMovies];

    renderEverything();

    if (resultCount) {
      resultCount.textContent = "TMDB connection failed";
    }

    showEmpty(
      movieGrid,
      "Unable to load TMDB movies. Check your API key and internet connection."
    );

  } finally {
    loadingMovies = false;
  }
}

/* 17. REMOTE SEARCH */

let hasRemoteSearchResults = false;

async function searchTMDB(query) {
  if (!hasApiKey() || !query.trim()) {
    hasRemoteSearchResults = false;
    renderMovies();
    return;
  }

  const endpoint =
    currentPage === "shows" ? "/search/tv" : "/search/movie";

  try {
    const data = await tmdbRequest(endpoint, {
      query: query.trim(),
      include_adult: false,
      page: 1
    });

    const type = currentPage === "shows" ? "TV Show" : "Movie";

    const results = (data.results || [])
      .map(item => convertTMDBItem(item, type));

    hasRemoteSearchResults = true;

    const customMatches = customMovies.filter(movie =>
      movie.title.toLowerCase().includes(query.toLowerCase())
    );

    const combined = [...results, ...customMatches];

    movieGrid.innerHTML = "";

    if (!combined.length) {
      showEmpty(movieGrid, "No matching movies found on TMDB.");
    } else {
      combined.forEach(movie => {
        movieGrid.appendChild(createMovieCard(movie));
      });
    }

    if (resultCount) {
      resultCount.textContent = `${combined.length} search results`;
    }

  } catch (error) {
    console.error("TMDB search error:", error);
    showEmpty(movieGrid, "Search failed. Check your internet connection.");
  }
}

/* 18. YOUTUBE TRAILER SEARCH */

function openYouTubeTrailer(movie) {
  const query = encodeURIComponent(
    `${movie.title} ${movie.year || ""} official trailer`
  );

  window.open(
    `https://www.youtube.com/results?search_query=${query}`,
    "_blank",
    "noopener"
  );
}


/* =====================================================
   19. WATCH WITH BUILT-IN TMDB TRAILER PLAYER
===================================================== */

const movieFrame = document.getElementById("movieFrame");

async function getMovieTrailer(movie) {
  if (!movie.tmdbId) {
    throw new Error("This title has no TMDB movie ID.");
  }

  const endpoint = movie.type === "TV Show"
    ? `/tv/${movie.tmdbId}/videos`
    : `/movie/${movie.tmdbId}/videos`;

  const data = await tmdbRequest(endpoint);

  const videos = data.results || [];

  // Prefer official YouTube trailers.
  const trailer =
    videos.find(video =>
      video.site === "YouTube" &&
      video.type === "Trailer" &&
      video.official === true
    ) ||
    videos.find(video =>
      video.site === "YouTube" &&
      video.type === "Trailer"
    ) ||
    videos.find(video =>
      video.site === "YouTube" &&
      video.type === "Teaser"
    );

  return trailer || null;
}

async function playTMDBTrailer(movie) {
  if (!movieFrame || !playerModal) {
    alert("Player elements are missing. Check your HTML.");
    return;
  }

  playerTitle.textContent = movie.title;

  playerModal.classList.add("open");
  movieModal?.classList.remove("open");

  movieFrame.src = "";

  try {
    const trailer = await getMovieTrailer(movie);

    if (!trailer) {
      playerTitle.textContent = movie.title + " — Trailer unavailable";

      alert("No YouTube trailer is available for this title.");
      playerModal.classList.remove("open");
      return;
    }

    movieFrame.src =
      "https://www.youtube-nocookie.com/embed/" +
      encodeURIComponent(trailer.key) +
      "?autoplay=1&rel=0";

    playerTitle.textContent = movie.title + " — Official Trailer";

  } catch (error) {
    console.error("Trailer loading error:", error);

    playerModal.classList.remove("open");

    alert(
      "Could not load the trailer. Check your TMDB API connection."
    );
  }
}

document.getElementById("watchBtn")?.addEventListener("click", async () => {
  if (!selectedMovie) return;

  addToRecent(selectedMovie);

  await playTMDBTrailer(selectedMovie);
});

/* STOP PLAYER */

function stopVideo() {
  if (movieFrame) {
    movieFrame.src = "";
  }
}

/* 20. NAVIGATION */

function navigateTo(page) {
  currentPage = page;
  currentGenre = "All";
  hasRemoteSearchResults = false;

  document.querySelectorAll(".nav-link").forEach(button => {
    button.classList.toggle(
      "active",
      button.dataset.page === page
    );
  });

  const titles = {
    home: "Popular Movies",
    movies: "Explore Movies",
    shows: "TV Series",
    mylist: "My List"
  };

  if (sectionTitle) {
    sectionTitle.textContent = titles[page] || "Cinema";
  }

  document.querySelectorAll(".category").forEach(button => {
    button.classList.toggle(
      "active",
      button.dataset.genre === "All"
    );
  });

  if (searchInput) searchInput.value = "";

  renderMovies();

  document.getElementById("catalogue")?.scrollIntoView({
    behavior: "smooth",
    block: "start"
  });
}

document.querySelectorAll(".nav-link").forEach(button => {
  button.addEventListener("click", () => {
    navigateTo(button.dataset.page);
  });
});

/* 21. GENRE FILTERS */

document.querySelectorAll(".category").forEach(button => {
  button.addEventListener("click", () => {
    currentGenre = button.dataset.genre || "All";
    hasRemoteSearchResults = false;

    document.querySelectorAll(".category").forEach(item => {
      item.classList.toggle("active", item === button);
    });

    renderMovies();
  });
});

document.querySelectorAll(".genre-card").forEach(button => {
  button.addEventListener("click", () => {
    const genre = button.textContent.trim();

    const matchingButton = [...document.querySelectorAll(".category")]
      .find(item =>
        item.dataset.genre?.toLowerCase() === genre.toLowerCase()
      );

    if (matchingButton) {
      matchingButton.click();
    } else {
      currentGenre = genreIds[genre] ? genre : "All";
      renderMovies();
    }

    document.getElementById("catalogue")?.scrollIntoView({
      behavior: "smooth"
    });
  });
});

/* 22. SEARCH INPUT */

searchInput?.addEventListener("input", () => {
  clearTimeout(searchTimer);

  const query = searchInput.value.trim();

  if (!query) {
    hasRemoteSearchResults = false;
    renderMovies();
    return;
  }

  searchTimer = setTimeout(() => {
    searchTMDB(query);
  }, 450);
});

/* 23. HERO BUTTONS */

document.getElementById("exploreBtn")?.addEventListener("click", () => {
  navigateTo("movies");
});

document.getElementById("featuredBtn")?.addEventListener("click", () => {
  const featured =
    allMovies.find(movie => movie.featured) ||
    popularMovies[0];

  if (featured) openMovie(featured);
});

/* 24. MODAL CLOSE BUTTONS */

document.querySelectorAll("[data-close]").forEach(button => {
  button.addEventListener("click", () => {
    const modalId = button.dataset.close;

    document.getElementById(modalId)?.classList.remove("open");

    if (modalId === "playerModal") {
      stopVideo();
    }
  });
});

document.querySelectorAll(".modal").forEach(modal => {
  modal.addEventListener("click", event => {
    if (event.target === modal) {
      modal.classList.remove("open");

      if (modal.id === "playerModal") {
        stopVideo();
      }
    }
  });
});

document.addEventListener("keydown", event => {
  if (event.key === "Escape") {
    document.querySelectorAll(".modal.open").forEach(modal => {
      modal.classList.remove("open");

      if (modal.id === "playerModal") {
        stopVideo();
      }
    });
  }
});

/* 25. ADMIN LOGIN */

const ADMIN_USERNAME = "QADIR";
const ADMIN_PASSWORD = "qadir the goat";

// This is a demonstration login, not secure authentication.
// A production admin system needs server-side authentication.

document.getElementById("adminKey")?.addEventListener("click", () => {
  document.getElementById("adminLoginModal")?.classList.add("open");
});

document.getElementById("adminLoginBtn")?.addEventListener("click", () => {
  const username =
    document.getElementById("adminUsername").value.trim();

  const password =
    document.getElementById("adminPassword").value;

  const error = document.getElementById("adminError");

  if (
    username === ADMIN_USERNAME &&
    password === ADMIN_PASSWORD
  ) {
    error.textContent = "";

    document.getElementById("adminLoginModal").classList.remove("open");
    document.getElementById("adminDashboard").classList.add("open");

    renderAdminDashboard();

  } else {
    error.textContent = "Incorrect username or password.";
  }
});

/* 26. ADMIN DASHBOARD */

function renderAdminDashboard() {
  const movieCount = document.getElementById("adminMovieCount");
  const videoCount = document.getElementById("adminVideoCount");
  const contentList = document.getElementById("adminContentList");

  if (movieCount) movieCount.textContent = allMovies.length;

  if (videoCount) {
    videoCount.textContent = allMovies.filter(movie =>
      movie.videoUrl ||
      movie.streamUrl ||
      temporaryVideoUrls[movie.id]
    ).length;
  }

  if (!contentList) return;

  contentList.innerHTML = "";

  customMovies.forEach(movie => {
    const item = document.createElement("div");
    item.className = "admin-content-item";

    const name = document.createElement("strong");
    name.textContent = movie.title;

    const type = document.createElement("span");
    type.textContent = ` • ${movie.type}`;

    const deleteButton = document.createElement("button");
    deleteButton.textContent = "DELETE";

    deleteButton.addEventListener("click", () => {
      customMovies = customMovies.filter(entry => entry.id !== movie.id);
      allMovies = allMovies.filter(entry => entry.id !== movie.id);

      delete temporaryVideoUrls[movie.id];

      saveStorage(STORAGE.custom, customMovies);

      renderEverything();
      renderAdminDashboard();
    });

    item.append(name, type, deleteButton);
    contentList.appendChild(item);
  });

  if (!customMovies.length) {
    contentList.textContent = "No custom content added yet.";
  }
}

/* 27. ADMIN ADD CONTENT */

document.getElementById("addContentBtn")?.addEventListener("click", async () => {
  const title =
    document.getElementById("contentTitle").value.trim();

  const type =
    document.getElementById("contentType").value;

  const genre =
    document.getElementById("contentGenre").value.trim() || "Cinema";

  const year =
    Number(document.getElementById("contentYear").value) ||
    new Date().getFullYear();

  const rating =
    Number(document.getElementById("contentRating").value) || 0;

  const description =
    document.getElementById("contentDescription").value.trim();

  const posterFile =
    document.getElementById("posterUpload").files[0];

  const backdropFile =
    document.getElementById("backdropUpload").files[0];

  const videoFile =
    document.getElementById("videoUpload").files[0];

  const streamUrl =
    document.getElementById("streamUrl").value.trim();

  const feature =
    document.getElementById("featureContent").checked;

  if (!title) {
    alert("Please enter a title.");
    return;
  }

  if (rating < 0 || rating > 10) {
    alert("Rating must be between 0 and 10.");
    return;
  }

  try {
    const poster = posterFile
      ? await fileToDataURL(posterFile)
      : "";

    const backdrop = backdropFile
      ? await fileToDataURL(backdropFile)
      : "";

    const id = `custom-${Date.now()}`;

    const newMovie = {
      id,
      title,
      type,
      genre,
      year,
      rating,
      description,
      poster,
      backdrop,
      streamUrl,
      videoUrl: "",
      featured: feature
    };

    if (videoFile) {
      temporaryVideoUrls[id] = URL.createObjectURL(videoFile);
    }

    customMovies.unshift(newMovie);

    const saved = saveStorage(STORAGE.custom, customMovies);

    if (!saved) {
      customMovies.shift();
      delete temporaryVideoUrls[id];

      alert("Browser storage is full. Try smaller image files.");
      return;
    }

    allMovies.unshift(newMovie);

    [
      "contentTitle",
      "contentGenre",
      "contentYear",
      "contentRating",
      "contentDescription",
      "posterUpload",
      "backdropUpload",
      "videoUpload",
      "streamUrl"
    ].forEach(id => {
      document.getElementById(id).value = "";
    });

    document.getElementById("featureContent").checked = false;

    renderEverything();
    renderAdminDashboard();

    alert("Content added to WATCH WITH!");

  } catch (error) {
    console.error(error);
    alert("Could not add content. Try smaller image files.");
  }
});

function fileToDataURL(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();

    reader.onload = () => resolve(reader.result);
    reader.onerror = reject;

    reader.readAsDataURL(file);
  });
}

/* 28. ADMIN LOGOUT */

document.getElementById("adminLogout")?.addEventListener("click", () => {
  document.getElementById("adminDashboard").classList.remove("open");

  document.getElementById("adminUsername").value = "";
  document.getElementById("adminPassword").value = "";
});

/* 29. CINEMATIC INTRO */

function startCinemaIntro() {
  const intro = document.getElementById("cinemaIntro");

  if (!intro) return;

  setTimeout(() => {
    intro.classList.add("fade-away");

    setTimeout(() => {
      intro.style.display = "none";
    }, 1200);

  }, 2800);
}

/* 30. RENDER EVERYTHING */

function renderEverything() {
  renderMovies();
  renderHero();
  renderNewReleases();
  renderAwardMovies();
  renderContinueWatching();
  renderTrailers();
  renderAdminDashboard();
}

/* 31. START WEBSITE */

function initializeWebsite() {
  startCinemaIntro();

  // Keep existing custom content, but no sample/demo movies.
  allMovies = [...customMovies];

  renderEverything();

  loadMovieCatalogue();

  console.log("WATCH WITH™ BY QADIR is ready.");
}

if (document.readyState === "loading") {
  document.addEventListener("DOMContentLoaded", initializeWebsite);
} else {
  initializeWebsite();
}

</script>
</body>
</html>
