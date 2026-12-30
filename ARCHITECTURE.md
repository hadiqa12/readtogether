# Reading Together architecture

Reading Together is a client-only Next.js app: GitHub builds on Vercel, Cloudflare points `readingtogether.datedpages.com` at that project, and Supabase Realtime is the only backend. There is no database, no login, and no Next.js API.

Live site: https://readingtogether.datedpages.com  
Source: https://github.com/hadiqa12/readtogether

## System landscape

```mermaid
flowchart TB
  readers[ReadersOnAnyDevice]
  github[GitHub_hadiqa12_readtogether]
  vercel[Vercel_readtogether]
  cf[CloudflareDNS_datedpages.com]
  site[readingtogether.datedpages.com]
  supabase[SupabaseRealtime]
  localDev[localhost_3000]

  readers -->|"HTTPS"| site
  site -->|"CNAME DNS-only"| cf
  cf --> vercel
  github -->|"push to main"| vercel
  vercel -->|"serves Next.js 16"| site
  site -->|"browser WebSocket presence"| supabase
  localDev -->|"same NEXT_PUBLIC keys"| supabase
```

| Piece | Role |
| --- | --- |
| GitHub `main` | Source of truth |
| Vercel | Build and host (`readtogether`) |
| Cloudflare | DNS for the custom domain only; `datedpages.com` stays on Pages |
| Vercel env | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` baked in at build |
| `.env.local` | Same keys for local `next dev`; gitignored |

## What runs in the browser

One route: `src/app/page.tsx` (client component). Stages: **onboarding → entering → world**.

```mermaid
flowchart LR
  subgraph ui [UI]
    layout[layout.tsx_metadata]
    page[page.tsx_Home]
    genres[SevenGenreDoors]
    uiKit[Avatar_Button_Input_Select]
  end

  subgraph libs [Client libraries]
    saved[saved-reader.ts]
    presence[presence.ts]
    supabaseJs[supabase.ts]
  end

  subgraph browserStore [This device only]
    lsProfile["localStorage common-margins.profile"]
    lsPhoto["localStorage common-margins.photo"]
  end

  layout --> page
  page --> genres
  page --> uiKit
  page --> saved
  page --> presence
  presence --> supabaseJs
  saved --> lsProfile
  saved --> lsPhoto
```

**Remembered on the device:** name, book, optional status, optional photo.

**Broadcast to the room:** id, name, book, genre, x/y, optional status. Photo is **not** sent on the presence channel.

**Not stored anywhere else:** leaving the room untracks presence; there is no Postgres table and no auth session (`persistSession: false`).

## Genre rooms as channels

Each door is a Realtime topic: `reading-world:{genre}`.

```mermaid
flowchart TB
  join[EnterThisReadingWorld]
  join --> fantasy["reading-world:fantasy"]
  join --> mystery["reading-world:mystery"]
  join --> romance["reading-world:romance"]
  join --> scifi["reading-world:scifi"]
  join --> classics["reading-world:classics"]
  join --> poetry["reading-world:poetry"]
  join --> international["reading-world:international"]

  fantasy --> peers[OtherBrowsersOnTheSameTopic]
  mystery --> peers
```

If you are alone, the UI still shows **demo readers** so the room does not look empty. They are local placeholders, not live presence.

## Presence sequence

```mermaid
sequenceDiagram
  participant User
  participant Page as page.tsx
  participant Saved as saved-reader
  participant Presence as presence.ts
  participant SB as Supabase Realtime

  User->>Page: name, book, optional status, genre
  Page->>Saved: write localStorage
  Page->>Page: stage entering then world
  Page->>Presence: connectGenrePresence(me)
  Presence->>SB: channel reading-world:genre
  Presence->>SB: track payload without photo
  SB-->>Presence: sync join leave
  Presence-->>Page: other readers in this genre
  loop every 5 seconds
    Presence->>SB: re-track heartbeat
  end
  User->>Page: leave or close tab
  Page->>Presence: untrack and removeChannel
  Note over Saved: profile stays on this device
```

Reconnect: on `CHANNEL_ERROR` / timeout, wait 2.5s and subscribe again. Channel work is queued per topic so join/leave does not race.

## Trust and data boundaries

```mermaid
flowchart TB
  subgraph publicNet [Public]
    html[Static_and_client_JS]
    keys[NEXT_PUBLIC_Supabase_anon_key]
  end

  subgraph privateDevice [Private to one browser]
    nameBook[Name_book_status]
    photo[Photo_data_URL]
  end

  subgraph ephemeral [Ephemeral shared state]
    payload[Presence_payload]
  end

  html --> keys
  keys --> payload
  nameBook --> payload
  photo -.->|never on the wire| payload
```

That is the whole system: a static Next.js client, device-local profile, and per-genre Supabase presence. No API layer, no user accounts, no persisted room history.
