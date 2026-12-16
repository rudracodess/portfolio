# Rudra's Depot — Interactive 3D Portfolio

An interactive 3D shipping-container portfolio built with vanilla HTML, CSS, JavaScript, and [Three.js](https://threejs.org/). Every container in the pile holds a section of the portfolio—an overhead crane follows your cursor, responds to scroll, and lifts containers open to reveal their contents.

**Live site:** [rudra-portfolio.pages.dev](https://rudra-portfolio.pages.dev)

---

## Features

- **Interactive 3D Crane:**
  - **Mouse hover:** The overhead trolley smoothly tracks the cursor along the rail while the hanging hook swings with damped pendulum physics.
  - **Scroll wheel:** Scroll down to lower the crane hook and scroll up to raise it.
  - **Click any container:** The crane travels over the container, straightens and lowers its spreader, hoists the box into view, and opens its doors to reveal the card inside. Stacked boxes settle dynamically when their support is lifted.
- **Zero Build Step:** Pure static site (`index.html`, `style.css`, `script.js`) using native ES modules and an import map for Three.js—no bundler required.
- **Responsive & Accessible:** Adapts between landscape and portrait viewports, includes screen-reader/keyboard buttons for every container, and respects `prefers-reduced-motion`.

## Containers

| # | Container | Contents |
|---|-----------|----------|
| 01 | **About Me** | Short intro — Computer & Communication Engineering student at Manipal University Jaipur |
| 02 | **What I Do** | Frontend, Backend, Databases, and Problem Solving |
| 03 | **The Work** | Featured project — [ServiceDesk IT](https://jira-clone-73v.pages.dev/) |
| 04 | **Process** | Idea-first development workflow |
| 05 | **Tool Kit** | React.js, Next.js, JavaScript, Node.js, Express.js, PostgreSQL, MongoDB, Supabase, Git & GitHub, Linux, VS Code |
| 06 | **Archive** | Side projects, experiments, and hackathon builds |
| 07 | **Say Hello** | Email, GitHub, and LinkedIn links |

## Project Structure

```text
.
├── index.html   # Page markup, navigation, and Three.js import map
├── style.css    # Layout, typography, embedded fonts, and card styles
├── script.js    # Three.js scene, container data, crane physics, and interactions
└── README.md
```

## Running Locally

Because `script.js` is loaded as an ES module, open the project through a local HTTP server rather than double-clicking `index.html`:

```bash
git clone https://github.com/rudracodess/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser (or use the VS Code **Live Server** extension).

## Deployment

Deployed on **Cloudflare Pages** directly from the `main` branch with no build command and output directory set to `/`. Every push to `main` triggers an automatic deployment.

## Contact

- **Email:** [rudraworks2411@gmail.com](mailto:rudraworks2411@gmail.com)
- **GitHub:** [github.com/rudracodess](https://github.com/rudracodess)
- **LinkedIn:** [linkedin.com/in/rudracodes](https://linkedin.com/in/rudracodes)

