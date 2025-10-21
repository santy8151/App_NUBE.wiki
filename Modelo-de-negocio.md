# Business Model / Modelo de Negocio

The business model of the platform is based on offering a **web page that integrates the best online games**, freely accessible, combined with an **intelligent advertising system** managed through a **binary tree data structure**.  
This system optimizes the **selection, organization, and display** of ads according to each advertiser’s priority and user interaction on the site.

---

## Propuesta de Valor

Provide a web platform with a wide selection of top-quality online games, accessible from any device with efficient performance.  
At the same time, advertisers gain a dynamic and structured advertising space, where their ads are displayed in an organized and prioritized way using data structures that **maximize relevance and return on investment**.

---

## Componentes Principales

- **Usuarios:** access the games hosted on the platform for free.  
- **Anunciantes:** publish their ads on the site, paying for impressions or clicks.  
- **Sistema de anuncios:** uses a **binary tree**, where each node represents an ad ordered by a `priority_score`.  
  - This value is calculated based on the advertiser's budget, CTR performance, and display frequency.  
  - The tree allows selecting the ad with the highest priority in logarithmic time **O(log n)**, ensuring fast and efficient rotation.  
- **Administrador:** manages campaigns, monitors metrics, and adjusts algorithm parameters.

---

## Fuentes de Ingreso

- **Publicidad dinámica:** ads displayed within games or on main pages (CPM or CPC model).  
- **Suscripciones premium:** for users who wish to remove ads or access exclusive games.  
- **Micropagos:** purchase of credits or tokens to unlock levels, advantages, or rewards.  
- **Alianzas comerciales:** partnerships with game developers or gaming brands to promote products.

---

## Funcionamiento del Sistema de Anuncios

1. Each new ad is inserted as a node within the binary tree.  
2. The tree is ordered according to the assigned priority (for example, higher budget or better performance).  
3. When an ad needs to be displayed, the system traverses the tree to find the node with the **highest available priority**.  
4. After each impression or click, the priority is recalculated, and the tree automatically rebalances.  
5. This ensures a **fair, efficient, and real-time** ad rotation process.

---

##  Ventajas Competitivas

- **Optimización del rendimiento:** efficient use of data structures for quick searches and updates.  
- **Mayor rentabilidad:** prioritization of ads with better return or higher investment.  
- **Escalabilidad:** easy integration with external game APIs or advertising platforms.  
- **Experiencia fluida:** reduced loading times and relevant ads that do not disrupt gameplay.

---

##  Sostenibilidad del Modelo

The project seeks sustainability through a balance between **free access** and **monetization mechanisms**.  
As the user base grows, the ad system can be adjusted to improve both the **player experience** and the **overall profitability** of the platform.
