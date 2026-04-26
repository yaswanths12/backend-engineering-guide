# Part 1: How Backend Systems Work — The Big Picture

A high-level overview of the **what**, **how**, and **why** of backend systems. The goal isn't depth — it's a holistic mental picture of the components and how they physically connect, before we go deeper in later parts.

## What is a backend?

A backend is, in its traditional definition:

> A computer that is listening for HTTP, WebSocket, gRPC, or any other kind of request through an open port (typically `80` or `443`), accessible over the internet, so that clients or other frontends can connect to it to send data or receive data.

We call it a **server** because it *serves* something — static files (images, JavaScript, HTML), JSON, or any other content — and it also accepts data the client sends.

That definition is fair, but to really understand it you need a holistic view of the components physically involved. So let's trace what actually happens.

## How backends work

The trace below follows a real backend deployed on an AWS EC2 instance. We hit `https://backend-demo.<domain>/users` in the browser, open the Network tab, disable cache (so we get the real status code, not a cached one), and watch the request go.

### The hops

```
Browser
  │
  ▼
DNS server  (resolves backend-demo.<domain> → public IP)
  │
  ▼
AWS         (the public IP belongs to an EC2 instance)
  │
  ▼
Firewall    (AWS security group: only ports we allow get through)
  │
  ▼
EC2 instance
  │
  ▼
Nginx       (reverse proxy listening on 80/443)
  │
  ▼
localhost:3001   ← Node server (the actual app, managed by PM2)
```

### Step-by-step, as it happens

**1. DNS.** The first thing about the URL is the domain name (`backend-demo.<domain>`), so the browser asks DNS where it lives. DNS itself is a huge topic, but for now: a DNS zone has different record types. **`A` records point to a particular IP address.** **`CNAME` records point to another domain or subdomain.** In the instructor's DNS config there's an `A` record `backend-demo` → a specific public IP.

**2. That IP is an EC2 instance.** Open the AWS console → EC2 → Instances. The instance's public IP is the same one in the DNS record. So the request, after DNS resolution, is on its way to that EC2 instance.

**3. The AWS firewall.** Before the request reaches the actual computer, it passes through a firewall — the AWS-native one, configured by a **security group** attached to the instance. The security group says *which ports are allowed in from the internet*. The demo allows three: SSH (for terminal access), HTTPS (`443`), and HTTP (`80`). **If those HTTP/HTTPS ports weren't allowed, AWS would block the request right here and it would never reach the server.** This is an important part — the firewall is the first thing on the box that decides whether your request is even allowed in.

**4. Nginx — the reverse proxy.** Once inside the instance, the request hits Nginx. A **reverse proxy is a server that sits in front of other servers** so you can manage redirects and configs from a centralized place instead of editing configs in every server. The relevant pieces of the Nginx config:

- `certbot` is used to assign SSL certificates automatically (not the focus right now).
- Nginx listens on port `80` and redirects HTTP to HTTPS on `443`.
- The `server_name` field defines which domain this `server` block applies to (`backend-demo.<domain>`).
- Any request to that domain is forwarded to `localhost:3001` — the port the Node server runs on.

**5. The actual app.** Inside the EC2 instance, the Node server is being managed by **PM2** (a process manager). `pm2 list` shows two processes — one for the frontend, one for the backend. From inside the instance you can verify the final hop:

```bash
curl localhost:3001/users
# → same JSON response the browser saw
```

So from this instance's point of view, the Node server is just running on `localhost`, and Nginx + DNS are the machinery that route public internet traffic to it.

### Summary

A request from the browser travels: **browser → DNS → AWS → firewall → EC2 instance → Nginx → localhost:3001 (the Node server).** Many hops, but at every step *something specific is happening*, and most production debugging is just figuring out which hop broke.

## Why do we need backends?

Imagine you're scrolling Instagram, see your friend's post, and tap the like button. On the other side, your friend gets a notification.

Between you tapping the button and them getting the notification:

1. The app sends a request to the server.
2. The server parses the request and sees who the user is — finds your name / ID.
3. It **persists** the action of you liking the post — usually in a database.
4. It checks whose post you liked, finds that user's ID.
5. It triggers an action that sends a notification to that user.
6. Your friend gets the notification on their phone.

For all of this to work there has to be **some kind of centralized computer that has all the information about all the users**. Your app is customized to your needs — your profile, the people you follow, the actions you can perform. Your friend's app is customized for them — they only receive notifications intended for them. A server has to hold all that state, centrally, for everyone.

If you condense the responsibility of a backend down to a single word:

> **Data.**
>
> The need to fetch data, the need to receive data, the need to persist data — and any action that deals with data.

That's what a backend exists for.

### "Why not just do it all on the frontend?"

The frontend is also a computer (or phone, or laptop). Why not connect to the database from there, do the actions there, and skip the centralized server? Distributing work across all those clients should be more performant, technically — right?

That's an excellent question. To answer it properly, you have to understand how a frontend actually works behind the scenes.

## How frontends work

Same EC2 instance as before, but this time deployed as a Next.js app at `https://frontend-demo.<domain>`. Open the network toolbar, refresh:

- The very **first request** the browser makes returns an **HTML document**.
- Then the browser fetches **all the resources referenced in that HTML — JavaScript files, CSS files, images, fonts** — each in its own separate request.

The hops are the same as the backend demo:

```
Browser → DNS (frontend-demo → same public IP)
       → AWS → firewall (80/443 allowed)
       → EC2 instance → Nginx (server_name = frontend-demo, forwards to localhost:3000)
       → Next.js server   ← serves the HTML, JS, CSS files
```

The only difference from the backend setup: a different `server_name` and forwarding to port `3000` instead of `3001`.

Once the browser has the files:

- After CSS arrives, the browser **paints the window** — that's how you get the background, fonts, and button styles.
- After JavaScript arrives, the browser **hydrates** all the event listeners — clicks, form submissions, navigation. That's how a button "becomes clickable" and can do things like redirect to another page.

## Why can't we write backend logic in frontends?

The key thing to notice from that frontend trace:

> Whatever frontend logic you wrote — whatever JavaScript you wrote — is fetched by the browser from your server, and then **executed by the browser, on the client's machine**. The browser is the runtime.

This is the **opposite** of a backend, where you send a request, the server processes it, and sends back the result. The actual processing happens on the server. On the frontend, the processing happens in someone else's browser.

That difference creates problems if you tried to put backend logic there.

### 1. Security (sandboxing)

Browser runtimes are **sandboxed** — isolated from the operating system, the processes, and the file system. The code can only access a limited set of resources:

- The DOM (the document object).
- Browser APIs like `localStorage` and cookies.
- External APIs — but **only if those APIs return the right CORS headers**.

**CORS** (Cross-Origin Resource Sharing) is a browser security policy that restricts JavaScript from calling external APIs at a different domain than the page itself. If your frontend at `frontend-demo.<domain>` tries to fetch from a different domain, the browser blocks it unless the other server explicitly opts in via headers. (We'll cover CORS in much more depth in a future part.)

These restrictions make sense: the browser is fetching code from a remote server and running it on the user's machine. Without isolation, the remote code could read your files, copy your sensitive data, and ship it to an attacker's server. That's a scary idea — that's why browsers sandbox.

But sandboxing means a backend, which often needs to **write to a log file** or **read environment variables**, simply can't run in a browser.

### 2. Calling external APIs

A backend often needs to call many other servers — payment providers, email services, third-party APIs. We don't control those servers, so we can't guarantee they'll send the right CORS headers. From a browser, that's a deal-breaker.

### 3. Databases

A server runtime has access to native database drivers — `pg` for Postgres, drivers for MongoDB, MySQL, etc. These drivers are written to:

- Handle **socket connections**.
- Handle **binary data**.
- Maintain **persistent connections**.

Browsers can't do any of that.

The most important piece is the **connection pool**. Backends maintain a list of open connections to the database so they don't have to create and destroy a connection for every request. **Backends receive thousands of requests per second** — if they opened and closed a DB connection each time, the database server would get overwhelmed and fall over.

Even if the browser *could* talk to a database directly, every user would open their own connection, and a million browsers means a million connections — instantly overwhelming the DB. There's no easy way to manage connection pooling or efficient query execution from a browser.

### 4. Computing power

Frontends run on whatever device the user has — a flagship phone, a 256 MB single-core laptop, anything in between. Heavy business logic on a weak device will lag and sometimes break.

A centralized backend serves many clients, and you can scale its memory and CPU whenever you need to. You can't scale a stranger's phone.

You could keep adding to this list, but these four are enough to see that putting backend logic in the frontend is not a good idea — assuming you could do it at all.

## Where we go from here

You now have the high-level picture: **what** a backend is (a computer listening on a port), **how** it works (the request hops from browser to DNS to firewall to reverse proxy to your app), and **why** we need it (data — and four hard reasons it can't live in the browser).

This is a very good place to be in before we start the deeper journey.

## Exercises

1. Pick a website you use every day. In your browser, open DevTools → Network, refresh the page, and identify: (a) the first request that returned HTML, (b) at least one CSS file fetched after, (c) at least one JS file fetched after, (d) one API call (likely returning JSON). Note which hop in the diagram each of these maps to.

2. Run `nslookup` (or `dig`) on the domain of any backend you use. Identify which records it returns and whether they are `A` records or `CNAME` records. If you see a `CNAME`, follow it until you reach an `A` record.

3. Take the Instagram like-notification story from earlier and write it out for a different action — for example, "I send a DM to a friend." List every step the backend has to do between the tap and the friend's notification. Mark each step as either *fetch data*, *receive data*, or *persist data*.

When you can answer these without re-reading, continue to [Part 2: HTTP — The Language of the Web](./part-02-http.md).
