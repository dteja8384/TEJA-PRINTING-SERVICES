# Teja Printing Service — Server & Web App

A full-stack print management server and web portal for **Teja Printing Service**, featuring:

- **Online Print Ordering**: Upload PDF/DOCX/image files, configure B&W or Color, Single/Double-sided, A4/A3/Photo paper, Binding/Lamination, and Self Pickup or Home Delivery.
- **Strict Payment-Before-Print Lock**: Online payment orders stay **LOCKED** (`402 Payment Required` on file access) until payment is verified (`PAID`), after which the job automatically unlocks and enters the print queue.
- **Cash on Delivery (COD)**: Customers can choose COD for delivery (or pay at counter), which auto-unlocks the job for printing and marks payment as `COD_PENDING` until collected.
- **Admin Control Panel**: Live print queue, payment lock enforcement, one-click status updates (`Queued -> Printing -> Ready / Out for Delivery -> Completed`), service toggles, and live pricing editor (Default Admin PIN: `1234`).

## Quick Start

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## Environment Variables

- `PORT` (default: `3000`)
- `ADMIN_PIN` (default: `1234`)
