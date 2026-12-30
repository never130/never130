<a href="https://everloza.dev/en"><img src="assets/banner.webp" width="100%" alt="Ever Loza, full stack software engineer. Web platforms, apps and AI automations."></a>

# Full Stack Software Engineer · Applied AI

I worked five years in a factory in Río Grande, Tierra del Fuego, and trained in software during the night shifts. Today I build web platforms, business systems and AI automations that people use every day: in a restaurant's kitchen, in a hardware store and in public platforms for the province.

I take a product from the first conversation to production: data model, API, interface, tests and deploy. I work from Argentina (UTC-3) and I'm **open to remote roles**.

[Portfolio](https://everloza.dev/en) · [LinkedIn](https://www.linkedin.com/in/never130/) · [CV](https://drive.google.com/file/d/1r7OP5OBwn26WGkD9vBNGvs8bR139UVCh/view?usp=sharing)

## Projects people use

<table>
<tr>
<td width="50%" valign="top">
<a href="https://everloza.dev/en/projects/conectar-tdf"><img src="assets/conectar-tdf.webp" alt="Conectar TDF home page"></a>
<br><b><a href="https://everloza.dev/en/projects/conectar-tdf">Conectar TDF</a></b><br>
Public platform where neighbors find services and trades in Tierra del Fuego, with no fees or middlemen. I was the technical lead.<br>
<b>1,150+ registered users, 550+ services.</b>
</td>
<td width="50%" valign="top">
<a href="https://everloza.dev/en/projects/polos-creativos"><img src="assets/polos-creativos.webp" alt="Polos Creativos home page"></a>
<br><b><a href="https://everloza.dev/en/projects/polos-creativos">Polos Creativos</a></b><br>
Sign-up platform for the province's free courses. People see what is on in their city and enroll online.<br>
<b>5,000+ users.</b>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://everloza.dev/en/projects/isidro-libre-gourmet"><img src="assets/isidro.webp" alt="Table management in the Isidro system"></a>
<br><b><a href="https://everloza.dev/en/projects/isidro-libre-gourmet">Isidro Libre &amp; Gourmet</a></b><br>
Runs a restaurant's orders, expenses and reports, and prints each table's order in the kitchen. React, TypeScript, Node.js, PostgreSQL.<br>
<b>4,000+ table orders, 35 automated tests.</b>
</td>
<td valign="top">
<a href="https://everloza.dev/en/projects/electroferro"><img src="assets/electroferro.webp" alt="ElectroFerro TDF online store"></a>
<br><b><a href="https://everloza.dev/en/projects/electroferro">ElectroFerro TDF</a></b><br>
Online hardware store with real stock, customer accounts and a panel for the seller. Next.js, TypeScript, Supabase.<br>
<b>30 automated tests, 51 order checks on PostgreSQL.</b>
</td>
</tr>
<tr>
<td valign="top">
<a href="https://everloza.dev/en/projects/el-dorado"><img src="assets/el-dorado.webp" alt="Interactive brick wagon demo"></a>
<br><b><a href="https://everloza.dev/en/projects/el-dorado">El Dorado</a></b><br>
Cameras read the number on each brick factory wagon and log it automatically. Built as a team, with me as lead developer. Python, FastAPI, YOLOv8, React.<br>
<b>Write a number on the wagon and try it.</b>
</td>
<td valign="top">
<a href="https://everloza.dev/en/projects/raiz-fueguina"><img src="assets/raiz-fueguina.webp" alt="Raíz Fueguina home page"></a>
<br><b><a href="https://everloza.dev/en/projects/raiz-fueguina">Raíz Fueguina</a></b><br>
Website for a 4x4 excursion company in Ushuaia, with the real routes on a map. Next.js, TypeScript, Leaflet.<br>
<b>In Spanish, English and Portuguese.</b>
</td>
</tr>
</table>

[See all 20 projects](https://everloza.dev/en#projects)

## Problems behind those projects

**Two people buy the last unit at the same time.** In ElectroFerro the purchase is settled inside the database, in one step: it locks the product, checks the stock and deducts the unit. One customer gets it and the other is told it is out of stock. If the connection drops and someone tries again, they get the same order back.

**The server is on the internet and the kitchen printer is not.** Reaching it from outside meant opening the restaurant's router. I turned it around: the server leaves each ticket in a queue and a small program at the restaurant collects it. If the printer fails, it retries.

**The same wagon shows up in many video frames.** Saving every reading would fill El Dorado's history with duplicates. The system groups the readings by number and keeps one record, with the photo where that number was read best.

## AI you can try

- **[Number reader](https://everloza.dev/en/projects/el-dorado)**: a 20 KB neural network I trained for my portfolio. It runs in your browser and what you draw is not sent anywhere.
- **[Portfolio assistant](https://everloza.dev/en)**: ask it about my work. It runs on Cloudflare Workers AI and answers from the same texts the site shows.
- **[Expert System](https://politecnico-sistema-experto.vercel.app/)**: supports the assessment of respiratory diseases with editable medical rules and a machine learning model, and explains every result.

## Code you can read

- **[ElDorado](https://github.com/never130/ElDorado)**: Python, FastAPI, YOLOv8, OpenCV, React, MongoDB, WebSockets
- **[Politecnico_Sistema_Experto](https://github.com/never130/Politecnico_Sistema_Experto)**: Python, Flask, scikit-learn, Next.js

Government and client code is private. I'm happy to walk you through it on a call.

## What I work with

**Web:** TypeScript, React, Next.js, Node.js, Express, Tailwind CSS<br>
**Python and AI:** FastAPI, Flask, YOLOv8, OpenCV, scikit-learn, LLM integrations<br>
**Data:** PostgreSQL, Supabase, MongoDB, Redis<br>
**Delivery and quality:** Docker, GitHub Actions, Nginx, pytest, Jest, Vitest

I have a technical degree in Data Science and Artificial Intelligence, and I co-founded [Inteligencia Fueguina](https://inteligencia-fueguina.com/en/), where we build software for businesses and the public sector.
