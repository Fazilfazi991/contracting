# NexaBooks — Client Workflow Prototype

A standalone frontend prototype for a small-business Trading, Contracting, Inventory, Billing, Accounting and Employee Management platform for Qatar and Saudi Arabia.

## Run locally

Open `index.html` in a modern browser. No installation, backend, or build process is needed. Internet access is used only for the Lucide icon and Chart.js CDNs.

## Files

- `index.html` — application shell
- `styles.css` — responsive product design and print view
- `data.js` — Gulf-region demo records
- `app.js` — screens, interactions, localStorage, and demo workflows
- `assets/` — placeholder brand asset and reserved flags/icons folders

## Main modules

Company selection, owner overview, Trading/Contracting dashboards, invoices, customers, suppliers, stock, purchases, expenses, cash & bank, projects, accounting, employees, roles, and reports.

## Demo workflow

Select **All Companies**, switch to **Qatar Trading**, create an invoice, view customer outstanding, enter a purchase, open **Qatar Contracting**, issue material to a project, then return to reports.

## Limitations

This is a client workflow prototype with sample data. Export, sharing, payment gateway, tax compliance, authentication, and accounting posting actions deliberately show demo feedback instead of connecting to live services. Browser `localStorage` remembers the selected business and a few created demo records.

## Replacing demo data

Edit the arrays in `data.js`. The UI intentionally derives tables, summaries, and choices from those records.

## Deployment

Upload these static files to Vercel, Netlify, GitHub Pages, or any static web host. Set `index.html` as the site entry point.

## Suggested presentation

Company selection → owner overview → Qatar Trading stock → sample invoice → customer outstanding → purchase → Qatar Contracting project → material issue → progress billing → consolidated reports.
