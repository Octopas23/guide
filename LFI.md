Here's what to actually look for in captured traffic, feature by feature, with realistic examples of what the raw request looks like when you spot one.

---

## The core heuristic, before anything else

You're scanning Burp's Proxy/HTTP history for **any parameter whose value looks like a filename, path, or identifier that a dynamic include could use** — not numeric IDs, not UUIDs, not tokens. A value like `en`, `default`, `invoice_template`, `readme` is a candidate. A value like `4471` or `a3f9e2-91bc` usually isn't (though sometimes still is, see note at the end).

---

## Feature 1 — Language/locale switcher

**What you'll see in Burp:**
```
GET /index.php?lang=en HTTP/1.1
Host: target.com
Cookie: PHPSESSID=a1b2c3d4e5f6
```

or sometimes as a cookie instead of a param:
```
GET /dashboard HTTP/1.1
Host: target.com
Cookie: PHPSESSID=a1b2c3d4e5f6; site_lang=en
```

**What makes it a candidate:** the value (`en`, `fr`, `de`) is short, looks like a filename stem, and changing the UI language changes it. That's almost always backed by `include("lang/" . $_GET['lang'] . ".php")` server-side.

---

## Feature 2 — Theme/template switcher

```
GET /account/preferences?theme=dark HTTP/1.1
Host: target.com
Cookie: PHPSESSID=a1b2c3d4e5f6
```

**Candidate signal:** a small fixed set of values (`dark`, `light`, `classic`) you can observe by toggling the UI setting — same "value maps to a file on disk" smell.

---

## Feature 3 — Document/help-article viewer

```
GET /help/view?article=getting-started HTTP/1.1
Host: target.com
```

**Response headers worth noting:**
```
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
```

**Candidate signal:** the slug (`getting-started`) directly mirrors something that looks like it could be a filename on disk (`getting-started.md`, `getting-started.html`). Try changing it to a nonexistent slug and watch for a distinctive "file not found"-style error (different from a generic 404 page) — that different error page is itself a strong signal the backend is doing a literal file lookup.

---

## Feature 4 — "Export/Print as PDF" report feature

```
POST /reports/export HTTP/1.1
Host: target.com
Content-Type: application/x-www-form-urlencoded

report_type=monthly_summary&format=pdf&template=default
```

**Candidate signal:** `template=default` — report/export features very often resolve a template file path from exactly this kind of parameter, because they're built on a generic "render this template with this data" engine.

---

## Feature 5 — Avatar/image loader or thumbnail generator

```
GET /image/thumb?src=uploads/avatar123.jpg&w=200&h=200 HTTP/1.1
Host: target.com
```

**Candidate signal:** `src=` holding an actual relative path (not just an ID) is about as direct a signal as you'll get — this parameter is, by definition, being used to locate a file on disk.

---

## Feature 6 — Admin log viewer

```
GET /admin/logs/view?file=access.log HTTP/1.1
Host: target.com
Cookie: PHPSESSID=admin_session_abc123
```

**Candidate signal:** obvious — the parameter is explicitly named `file` and holds a real filename. These almost always sit in an admin panel, so you need authenticated access to even reach this one, but when you have it, it's near the top of your priority list.

---

## Feature 7 — Plugin/module/widget loader (CMS-style)

```
GET /index.php?module=contact_form HTTP/1.1
Host: target.com
```

or REST-flavored:
```
GET /api/widgets/render/contact_form HTTP/1.1
Host: target.com
```

**Candidate signal:** the value corresponds to a visible named feature/widget on the page — CMS "module" systems are a long-running, very common LFI source (WordPress/Joomla/Drupal component-loading patterns specifically).

---

## Feature 8 — File manager / backup-restore (admin backend)

```
GET /admin/filemanager/open?path=/uploads/2024/ HTTP/1.1
Host: target.com
```

**Candidate signal:** no ambiguity here — `path=` is a literal filesystem path by design. If you can reach this feature at all, treat it as highest priority, not a "maybe."

---

## How to find these fast across a whole app instead of clicking everything manually

1. In Burp, use the Proxy history search/filter with a regex across the whole captured session:
   ```
   (file|page|path|dir|folder|include|inc|template|tpl|theme|skin|lang|language|locale|doc|document|view|module|mod|src|download|export|report|load|name)=
   ```
   This surfaces every request with a suspicious param name in one pass, regardless of which feature it came from.

2. For each match, look at the **value**, not just the name — a `lang=` holding `en` is a strong candidate; a `lang=` holding a huge base64 blob (a serialized preference object) is not.

3. Cross-check the **response**: if changing the parameter value changes which chunk of content loads (different help article body, different language strings, different report layout), that's behavioral confirmation this parameter drives server-side content resolution — exactly the kind of sink that backs an LFI.

4. For anything you can't reach by clicking (because it's gated behind an admin role, or was only ever linked in an old version of the app), that's where the JS-mining and Wayback Machine techniques from before come in — they surface the parameter *names* and *feature endpoints* even when you can't currently see the UI element that would trigger them.
