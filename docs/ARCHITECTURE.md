# Architecture (production setup, simplified)

```
 Banks / card acquirers ──► statement files ──┐
 CRM / booking system (read-only API) ────────┤
 Payment register, contracts, invoices ───────┤
                                               ▼
                                  Grok agents (import, classify,
                                  match to plan, reconcile, explain)
                                               │
                                               ▼
                           Google Sheets: Cash Flow Budget, register,
                           financial model workbook (formulas)
                                               │  build script
                                               ▼
                         Static HTML dashboards (single file, data inlined)
                                               │
                                               ▼
                    VPS: Caddy + HTTPS + basic auth; optional small
                    write-back queue for payment-calendar moves
```

- **One agent per job.** Separate agents own the cash flow, the P&L, the financial model and the CRM analytics. A coordinator
  assigns tasks, and the CFO approves corrections.
- **Sheets stay the source of truth.** Dashboards are rebuilt from the sheets. Nothing is calculated only in the browser
  except interactive what-if views.
- **Write-back is queued.** The payment calendar never writes from the browser. A move is queued on the server, an agent
  reconciles it and writes it to the sheet, and the dashboard is rebuilt.
- **Safety.** No keys in the browser. Every server change is backed up and logged. Personal data and individual salaries
  stay out of dashboards.
