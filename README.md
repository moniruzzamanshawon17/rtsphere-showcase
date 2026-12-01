# RTSphere — E-commerce & Anti-Counterfeit Verification Platform

> A live e-commerce storefront and QR-based product verification system, built to fight counterfeit lubricants in the Bangladeshi market.

**🌐 Live product:** [rtsphere.com](https://rtsphere.com)
**📖 Full case study:** [rtsphere-showcase.netlify.app](https://rtsphere-showcase.netlify.app/)

![RTSphere preview](screenshots/home.jpg)

---

## The Problem

Counterfeit lubricants are widespread in Bangladesh. Fake products look almost identical to the real ones, so buyers can't tell them apart, and the brand loses both revenue and trust.

RTSphere needed two things: a way to **sell genuine products online**, and a way for **any customer to prove a product is genuine** by scanning it.

## The Solution

I designed and built the whole platform end-to-end as a freelance full-stack developer. It is made up of two connected systems:

### 1. E-commerce Storefront
- Built with **Next.js** and deployed on **Vercel**
- Product catalog and online shopping experience
- SEO-focused, with structured data so search engines read products correctly

### 2. Verification & Admin Platform
- **Django** backend with a **React** admin dashboard
- Generates a **unique, secure QR code** for every product
- Customers scan the QR code to instantly check if the product is authentic
- Admin tools to manage products, codes and verification data
- **Print-ready QR labels** made to an exact physical spec for the packaging

## Tech Stack

| Area | Technology |
|---|---|
| Storefront | Next.js, Vercel |
| Backend | Django |
| Admin dashboard | React |
| Verification | Cryptographically secure QR tokens |
| Quality | Automated tests, CI pipeline |

## Engineering Highlights

Six real problems I solved while building RTSphere:

1. **Vercel response-size limit:** caught a response that would have broken in production *before* it shipped.
2. **Guaranteed unique codes:** made sure no two products can ever get the same verification code, using cryptographic tokens.
3. **Flaky CI pipeline:** traced random build failures to a build step that depended on the network, and fixed it.
4. **Structured-data bug:** found a bug where search engines were silently misreading product data.
5. **Session-expiry bug:** fixed users being logged out or broken by expired sessions.
6. **Millimetre-precision printing:** built QR labels that print at exact sizes so they fit the real packaging and scan reliably.

👉 **[Read the full case study](https://rtsphere-showcase.netlify.app/)** for each problem in detail, with real screenshots, test counts, token entropy and print tolerances.

## My Role

**Freelance Full-Stack Developer**, responsible for the full project:

- Product and system design
- Frontend (Next.js, React)
- Backend and APIs (Django)
- Security of the verification system
- Testing, CI and deployment

## About This Repository

This repo is a **portfolio showcase** only. RTSphere's actual source code is private and owned by the client. This repo hosts the case study I wrote about building it.

## Author

**Moniruzzaman Shawon**, Full-Stack Software Engineer

[![Email](https://img.shields.io/badge/Email-m.zaman.djp%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:m.zaman.djp@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Moniruzzaman%20Shawon-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/moniruzzaman-shawon-898bba418)
[![GitHub](https://img.shields.io/badge/GitHub-moniruzzamanshawon17-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/moniruzzamanshawon17)
