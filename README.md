<h1 align="center">Nafees Sampson</h1>

<p align="center"><strong>Software Developer · Full-Stack, Cloud &amp; Android</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square" alt="C#">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square" alt="JavaScript">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square" alt="Kotlin">
  <img src="https://img.shields.io/badge/Java-B07219?style=flat-square" alt="Java">
  <br>
  <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-663399?style=flat-square" alt="CSS">
  <img src="https://img.shields.io/badge/T--SQL-A4262C?style=flat-square" alt="T-SQL">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square" alt="PowerShell">
  <img src="https://img.shields.io/badge/Bicep-0078D4?style=flat-square" alt="Bicep">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nafees-sampson-27350a3b4">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Connect with Nafees on LinkedIn">
  </a>
</p>

## About Me

I’m Nafees, a software developer focused on building maintainable web, cloud, and Android applications. When I build a feature, I start by defining where the business rules belong, what the API should expose, and how to organise the data so the next developer can follow the logic. I’m comfortable explaining those choices, taking feedback, and simplifying a design when there’s a clearer way to meet the requirements.

I’ve built web applications and APIs with C#, TypeScript, and JavaScript, using HTML and CSS for web interfaces. I’ve worked with relational and NoSQL databases, written T-SQL, and developed Android apps in Kotlin. I build with reliability in mind and consider how each feature behaves when requests are retried, queue messages arrive twice, or a user’s connection drops mid-task. I’ve used database transactions to keep related changes consistent and built offline workflows that sync when the connection returns.

I treat security as part of application design by protecting user accounts, enforcing access rules on the server, and encrypting sensitive data. I’ve used ASP.NET Core Identity for account management, two-factor authentication and rate limiting to protect sign-in, and secure cookies to protect user sessions. When working with Azure, I’ve set up identity-based access for services and stored application secrets in Key Vault.

I use unit and integration tests to verify business rules and how components interact, browser tests to check complete user workflows, and load tests to measure performance under increased traffic. Alongside functional and performance testing, I run OWASP ZAP scans to look for potential security issues. I define Azure infrastructure with Bicep, script operational tasks in PowerShell, and use GitHub Actions for CI/CD pipelines that build, test, and deploy applications. Once an application is running, I use Application Insights to monitor requests, errors, and background jobs.

## What I’ve Built

<table>
  <tr>
    <td align="center" valign="middle"><a href="https://github.com/nafsampson/Braai-and-Fireplace-Enterprise-Ecosystem"><img width="300" src="inflame-homepage.png" alt="Inflame public homepage"></a>
      <br><strong>Inflame</strong></td>
    <td align="center" valign="middle"><a href="https://github.com/nafsampson/Real-Time-IoT-Mesh-Monitoring-and-Control-Dashboard"><img width="300" src="https://raw.githubusercontent.com/nafsampson/Real-Time-IoT-Mesh-Monitoring-and-Control-Dashboard/main/docs/screenshots/overview-7-days.png" alt="Smart X gateway dashboard with seven days of telemetry charts"></a>
      <br><strong>Smart X</strong></td>
    <td align="center" valign="middle"><a href="https://github.com/nafsampson/Azure-Cloud-Application"><img width="300" src="https://raw.githubusercontent.com/nafsampson/Azure-Cloud-Application/main/docs/images/storefront.png" alt="CloudStore customer storefront"></a>
      <br><strong>CloudStore</strong></td>
    <td align="center" valign="middle"><a href="https://github.com/nafsampson/Freelancing-Marketplace"><img width="300" src="https://raw.githubusercontent.com/nafsampson/Freelancing-Marketplace/main/screenshots/01-home.png" alt="HustleHub+ homepage"></a>
      <br><strong>HustleHub+</strong></td>
    <td align="center" valign="middle"><a href="https://github.com/nafsampson/Coaching-and-Match-Analysis-Android-App"><img width="100" src="https://raw.githubusercontent.com/nafsampson/Coaching-and-Match-Analysis-Android-App/main/docs/screenshots/home-light.jpg" alt="FormUp home dashboard in light mode"></a>
      <br><strong>FormUp</strong></td>
  </tr>
</table>

## How I Built It

### [Inflame](https://github.com/nafsampson/Braai-and-Fireplace-Enterprise-Ecosystem) · Braai-and-Fireplace-Enterprise-Ecosystem

*(Customer Website & Staff Portal)*

Co-developed a live platform for a braai and fireplace business, connecting a public catalogue and a staff portal through a shared ASP.NET Core API. Built a quote-request workflow that captures sales leads, notifies staff by email, and supports follow-up through conversion. [Visit the live website](https://inflame.co.za)

### [Smart X](https://github.com/nafsampson/Real-Time-IoT-Mesh-Monitoring-and-Control-Dashboard) · Real-Time IoT Mesh Monitoring & Control

Built a React and ASP.NET Core dashboard for monitoring sensor telemetry, tracing mesh routes, and issuing commands to simulated devices. In an accelerated load test, the system successfully saved **all 345,600 readings from 20 simulated sensors, with zero failures**.

### [CloudStore](https://github.com/nafsampson/Azure-Cloud-Application) · Azure Cloud Application

*(Online Store & Admin Tools)*

Built an Azure-hosted storefront that uses Azure Functions and Queue Storage to process orders asynchronously. Defined the infrastructure in Bicep and configured GitHub Actions for build, test, and deployment workflows.

### [FormUp](https://github.com/nafsampson/Coaching-and-Match-Analysis-Android-App) · Football Coaching & Match Analysis

*(Android App)*

Co-developed a Kotlin Android app for squad management, tactical lineups, attendance, and match analysis. Used Room and WorkManager to support offline use and synchronisation.

### [HustleHub+](https://github.com/nafsampson/Freelancing-Marketplace) · Freelance Services Marketplace

*(Client, Freelancer & Admin Dashboards)*

Co-developed a React, Express, and MongoDB marketplace that takes a booking from service discovery through acceptance and completion. Freelancers can manage listings, respond to requests, and track income from completed work.
