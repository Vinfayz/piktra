<img src="assets/banner.svg" alt="PIKTRA: See it. Track it. Get it." width="100%">

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20development-D4AF37?style=for-the-badge&labelColor=0A0A0A" alt="Status">
  <img src="https://img.shields.io/badge/Flutter-3.50-D4AF37?style=for-the-badge&logo=flutter&logoColor=D4AF37&labelColor=0A0A0A" alt="Flutter">
  <img src="https://img.shields.io/badge/Market-India%20·%20INR-D4AF37?style=for-the-badge&labelColor=0A0A0A" alt="India first">
</p>

**PIKTRA** is a visual shopping and price-tracking app for Indian buyers. You see something you like, scan it, and PIKTRA shows where to buy it, compares prices across stores and tracks the price for you.

**Our rule: honest prices, real recorded price history, no fake deals.**

<img src="assets/screens-1.svg" alt="Scan, results and product screens" width="100%">

### ◆ How it works

1. **See it.** Scan with the camera, upload a photo, paste a link or scan a barcode
2. **Track it.** Compare stores side by side with price, stock and delivery, and see the cheapest in-stock offer highlighted
3. **Get it.** Track the price and get an alert when it drops

<img src="assets/screens-2.svg" alt="Tracking, discover and profile screens" width="100%">

### ◆ Built with

- **Flutter + Dart**, one codebase for Android and iOS
- **Riverpod** state with a strict `ui → state → domain ← data` layering
- Every service (search, stores, prices, alerts, auth) sits behind an interface, so mock and real back-ends swap with a flag
- A design-tokens file drives every colour, spacing, radius and motion value, with light and dark themes
- ₹ formatting in Indian number grouping (₹1,25,000), English UI with Hindi on the way
- Golden screenshot tests for every screen

<img src="assets/screens-onboarding.svg" alt="Onboarding" width="100%">

### ◆ Roadmap

- [x] Full UI: onboarding, scan, results, filters, product, tracking, discover, saved, profile
- [x] Release signing, crash guard, portrait lock
- [ ] Real camera capture
- [ ] On-device detection and crop
- [ ] Cloud backend (FastAPI on Google Cloud Run)
- [ ] Live store prices and price history
- [ ] Barcode and link lookup
- [ ] Price-drop alerts
- [ ] Play Store release

> The current build runs on a demo data layer. The screens above use sample data, not live prices. Source code is private while the app is in development.

---

<p align="center"><sub>Built by <a href="https://github.com/Vinfayz">VINFAYZ</a> · Think • Build • Lead</sub></p>
