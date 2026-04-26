# Part 1: How Backend Systems Work — The Big Picture

A high-level overview of the **what**, **how**, and **why** of backend systems. The goal isn't depth — it's a clear mental picture of the components and how they connect, before we go deeper in later parts.

---

## What is a backend?

> A computer listening for HTTP, WebSocket, gRPC, or any other kind of request through an open port (typically `80` or `443`), accessible over the internet, so that clients can send or receive data.

We call it a **server** because it *serves* something — static files, JSON, or any other content — and it also accepts data the client sends.

---

## How backends work

Let's trace a real request hitting a backend deployed on AWS. We open `https://backend-demo.<domain>/users` in the browser, open DevTools → Network, and watch it go.

### The hops

```
Browser
  │
  ▼
DNS server       (resolves backend-demo.<domain> → public IP)
  │
  ▼
AWS              (the public IP belongs to an EC2 instance)
  │
  ▼
Firewall         (AWS security group: only allowed ports get through)
  │
  ▼
EC2 instance
  │
  ▼
Nginx            (reverse proxy listening on 80/443)
  │
  ▼
localhost:3001   ← Node server (the actual app, managed by PM2)
```

### Step by step

**1. DNS.** The browser asks DNS where `backend-demo.<domain>` lives. DNS zones have different record types: **`A` records point to an IP address**, **`CNAME` records point to another domain**. Here, an `A` record maps the subdomain to a specific public IP.

**2. EC2 instance.** That public IP belongs to an EC2 instance visible in the AWS console. After DNS resolves, the request heads there.

**3. Firewall.** Before reaching the machine, the request passes through an AWS **security group** — a firewall that controls which ports accept traffic from the internet. The demo allows SSH, HTTP (`80`), and HTTPS (`443`). If those ports weren't open, the request would be dropped right here.

**4. Nginx.** Inside the instance, the request hits **Nginx** — a **reverse proxy** that sits in front of the actual app. It handles SSL termination, listens on `80`/`443`, and forwards traffic to the right internal port based on `server_name`. Here, requests to `backend-demo.<domain>` are forwarded to `localhost:3001`.

**5. The app.** The Node server runs on `localhost:3001`, managed by **PM2** (a process manager). From inside the instance:

```bash
curl localhost:3001/users
# → same JSON response the browser saw
```

> Most production debugging is just figuring out which hop broke.

---

## Why do we need backends?

You tap Like on a friend's Instagram post. They get a notification. Here's what the backend does in between:

1. Receives the request, identifies you by your user ID.
2. **Persists** the like in a database.
3. Looks up who owns the post.
4. Triggers a notification to that user.

All of this requires **a centralized computer that holds state for every user**. Your app is personalized for you. Your friend's is personalized for them. The server is the common ground.

If you reduce a backend's job to one word:

> **Data.** Fetching it, receiving it, persisting it — and every action around it.

---

## How frontends work

Same EC2 instance, but now serving a Next.js app at `https://frontend-demo.<domain>`. Open DevTools → Network and refresh:

- The **first request** returns an **HTML document**.
- The browser then fetches everything referenced in that HTML — **JS files, CSS files, images, fonts** — each as a separate request.

The hops are identical to the backend:

```
Browser → DNS → AWS → firewall → EC2 → Nginx → localhost:3000 (Next.js)
```

The only difference: `server_name` points to `frontend-demo` and Nginx forwards to port `3000` instead of `3001`.

Once the files arrive:
- **CSS** → browser **paints** the window (background, fonts, layout).
- **JavaScript** → browser **hydrates** event listeners (clicks, navigation, form submissions).

> Whatever JavaScript you wrote is fetched from your server and **executed in the user's browser**. The browser is the runtime — not your server.

This is the opposite of a backend, where your server does the processing. That difference is why backend logic can't live in the frontend.

---

## Why backend logic can't live in the frontend

### 1. Security (sandboxing)

Browsers are **sandboxed** — isolated from the OS, filesystem, and processes. Frontend code can only access:
- The DOM
- Browser APIs (`localStorage`, cookies)
- External APIs — **only if they return the correct CORS headers**

**CORS** (Cross-Origin Resource Sharing) is a browser policy that blocks JavaScript from calling a different domain unless that server explicitly allows it. A backend that writes log files or reads environment variables simply can't run in this sandbox.

### 2. Calling external APIs

Backends frequently call payment providers, email services, and third-party APIs. We don't control those servers, so we can't guarantee they'll send CORS headers. From a browser, that's a dead end.

### 3. Databases

Server runtimes have native database drivers (`pg` for Postgres, etc.) that handle socket connections, binary data, and persistent connections. Browsers don't.

The critical piece is the **connection pool** — a list of open DB connections the backend reuses across requests. Backends handle thousands of requests per second; opening a fresh connection each time would overwhelm the database. If every browser client opened its own direct connection, a million users would mean a million connections — the DB would fall over instantly.

### 4. Computing power

Frontend code runs on the user's device — could be a flagship phone, could be a 256 MB laptop. Heavy logic on weak hardware lags and breaks.

A backend is centralized. You control the hardware and can scale it. You can't scale a stranger's phone.

---

## Where we go from here

You now have the full picture: **what** a backend is (a computer listening on a port), **how** it works (browser → DNS → firewall → reverse proxy → your app), and **why** it exists (data — and four hard reasons it can't live in the browser).

---

## Exercises

**1. Trace a real site.**
Pick any website. Open DevTools → Network, refresh, and identify: (a) the first HTML response, (b) one CSS file, (c) one JS file, (d) one API call returning JSON. Map each to a hop in the diagram above.

**2. DNS lookup.**
Run `nslookup` (or `dig`) on any domain you use. Identify whether the records are `A` or `CNAME`. If you see a `CNAME`, follow the chain until you reach an `A` record.

**3. Retell the story.**
Take the Instagram like-notification example and rewrite it for a different action — e.g., "I send a DM to a friend." List every step the backend takes, and label each as *fetch data*, *receive data*, or *persist data*.

When you can answer these without re-reading, continue to [Part 2: HTTP — The Language of the Web](./part-02-http.md).
