# 1. Goals
## 1.1. Course goals
_The course requirements that need to be taken into acccount_

* create a dashboard that supports (cost) optimization of automotive fleets
* data visualizations based on telematic data with
   1. batch analysis for fleet management (e.g. DM clustering algorithm, k-means)
   2.  streaming analysis for monitoring fleet management and drivers (indirectly) (e.g. Dash)
* optional: deduce action recommendations based on visualized data

## 1.2. Group member goals
_What each group member wants to learn during this project, starting with an MVP_

### 1.2.1. Technologies
* Backend: data science, data engineering, batch vs streaming processing, data analysis (Tim, Larisa, Lucie)
* Frontend: implementing data visualizations, pages, interactions, navigation (Johannes, Jakob, Larisa)
* Infrastructure: VM, server, deployment, connecting backend and frontend (Jakob)
* Concept: interviews, research, concepting data visulization, look deep into data, user needs, target groups (Larisa, Johannes)
* Project management: (Johannes)

### 1.2.2. Minimum viable product
_A version of a product with just enough features to satisfy early customers and provide feedback for future product. It needs to be technically scalable and you need to have a plan on how to scale quickly when your MVP attracts many users and becomes successful._

**Dash solution**
* Python for backend
* data foundation from batch data (later streaming data)
* Dashboard with Dash
   * is a later transfer to Angular frontend possible and reasonable?
   * integration of Dash data visualizations in Angular app per iframe?
 
**Angular solution**
* Python for backend
* data foundation from batch data (optional streaming data)
* Dashboard with Angular and ngxchart 
   * can complex data be visualized? (in comparison with Dash?
   * how difficult is it to connect backend and frontend?

## 1.3. Project goals
_The concrete goals of this project_