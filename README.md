<div align="center">

<img src="assets/rts-logo.png" alt="RTS logo" width="260" />

# RTSphere

### E-commerce & Anti-Counterfeit Verification Platform

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=800&color=C62D21&center=true&vCenter=true&width=700&lines=A+live+e-commerce+storefront;QR-based+product+verification;Built+to+fight+counterfeit+lubricants+in+Bangladesh" alt="Typing SVG" />

<br/>

> *A live e-commerce storefront and QR-based product verification system, built to fight counterfeit lubricants in the Bangladeshi market.*

<br/>

[![Live Product](https://img.shields.io/badge/🌐_Live_Product-rtsphere.com-C62D21?style=for-the-badge)](https://rtsphere.com)
[![Case Study](https://img.shields.io/badge/📖_Full_Case_Study-Read_Now-1A1A1A?style=for-the-badge)](https://rtsphere-showcase.netlify.app/)

<br/><br/>

<img src="screenshots/home.jpg" alt="RTSphere preview" width="90%" />

</div>

<br/>

## 🎯 The Problem

Counterfeit lubricants are widespread in Bangladesh. Fake products look almost identical to the real ones, so buyers can't tell them apart, and the brand loses both **revenue** and **trust**.

RTSphere needed two things: a way to **sell genuine products online**, and a way for **any customer to prove a product is genuine** by scanning it.

<br/>

## 💡 The Solution

I designed and built the whole platform **end-to-end** as a freelance full-stack developer. It is made up of two connected systems:

<table>
<tr>
<td width="50%" valign="top">

### 🛒 1. E-commerce Storefront
- Built with **Next.js** and deployed on **Vercel**
- Product catalog and online shopping experience
- SEO-focused, with structured data so search engines read products correctly

</td>
<td width="50%" valign="top">

### 🔐 2. Verification & Admin Platform
- **Django** backend with a **React** admin dashboard
- Generates a **unique, secure QR code** for every product
- Customers scan the QR code to instantly check if the product is authentic
- Admin tools to manage products, codes and verification data
- **Print-ready QR labels** made to an exact physical spec for the packaging

</td>
</tr>
</table>

<br/>

## 🧰 Tech Stack

| Area | Technology |
|---|---|
| **Storefront** | ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
| **Backend** | ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) |
| **Admin dashboard** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **Verification** | ![QR](https://img.shields.io/badge/Cryptographically_Secure_QR_Tokens-C62D21?style=flat-square&logo=qrcode&logoColor=white) |
| **Quality** | ![Tests](https://img.shields.io/badge/Automated_Tests-2EA44F?style=flat-square&logo=checkmarx&logoColor=white) ![CI](https://img.shields.io/badge/CI_Pipeline-2088FF?style=flat-square&logo=githubactions&logoColor=white) |

<br/>

## ⚙️ Engineering Highlights

Six real problems I solved while building RTSphere:

| # | Problem | What I did |
|:-:|---|---|
| 1️⃣ | **Vercel response-size limit** | Caught a response that would have broken in production *before* it shipped. |
| 2️⃣ | **Guaranteed unique codes** | Made sure no two products can ever get the same verification code, using cryptographic tokens. |
| 3️⃣ | **Flaky CI pipeline** | Traced random build failures to a build step that depended on the network, and fixed it. |
| 4️⃣ | **Structured-data bug** | Found a bug where search engines were silently misreading product data. |
| 5️⃣ | **Session-expiry bug** | Fixed users being logged out or broken by expired sessions. |
| 6️⃣ | **Millimetre-precision printing** | Built QR labels that print at exact sizes so they fit the real packaging and scan reliably. |

<div align="center">

<br/>

👉 **[Read the full case study](https://rtsphere-showcase.netlify.app/)** for each problem in detail, with real screenshots, test counts, token entropy and print tolerances.

</div>

<br/>

## 👨‍💻 My Role

**Freelance Full-Stack Developer**, responsible for the full project:

- 🧭 Product and system design
- 🎨 Frontend (Next.js, React)
- 🗄️ Backend and APIs (Django)
- 🛡️ Security of the verification system
- ✅ Testing, CI and deployment

<br/>

## 📁 About This Repository

> [!NOTE]
> This repo is a **portfolio showcase** only. RTSphere's actual source code is private and owned by the client. This repo hosts the case study I wrote about building it.

<br/>

<div align="center">

## ✍️ Author

**Moniruzzaman Shawon**, Full-Stack Software Engineer

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:m.zaman.djp@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://linkedin.com/in/moniruzzaman-shawon-898bba418)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/moniruzzamanshawon17)


</div>
