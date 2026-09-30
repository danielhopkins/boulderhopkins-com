---
title: "Projects"
layout: "single"
url: /projects/
aliases:
  - /applications/
summary: "Projects, apps and tools by Dan Hopkins"
ShowReadingTime: false
ShowBreadCrumbs: false
ShowPostNavLinks: false
ShowToc: false
hidemeta: true
hideTitle: true
---

{{< rawhtml >}}
<div class="apps">
  <div class="apps__header">
    <h1 class="apps__title">Projects</h1>
    <p class="apps__subtitle">Sites, apps and tools I've built</p>
  </div>

  <div class="apps__grid">

    <div class="apps__card">
      <img class="apps__icon" src="/images/politics-icon.png" alt="Boulder Politics icon">
      <div class="apps__info">
        <h2 class="apps__name">Boulder Politics</h2>
        <p class="apps__platform">Web &middot; Weekly Newsletter</p>
        <p class="apps__desc">
          A plain record of what Boulder's elected bodies actually do: the BVSD Board of Education, Boulder City Council, and the Boulder County Commissioners. Every meeting gets a page with the agenda, the recorded votes, and Watch, Listen and Transcript buttons. Topics like school closures and housing are tracked across all three bodies, so you can see where a conversation is heating up. A weekly run pulls agendas, minutes and captions, has Claude read each transcript for votes and topic mentions, then drafts a Sunday update. Votes taken from a transcript are marked unofficial until the minutes confirm them.
        </p>
        <div class="apps__tags">
          <span class="apps__tag">Astro</span>
          <span class="apps__tag">TypeScript</span>
          <span class="apps__tag">Claude</span>
          <span class="apps__tag">Vercel</span>
        </div>
        <div class="apps__links">
          <a class="apps__link" href="https://politics.boulderhopkins.com" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M14 3v2h3.59l-9.83 9.83 1.41 1.41L19 6.41V10h2V3h-7zm5 16H5V5h7V3H5a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7h-2v7z"/></svg>
            Visit the site
          </a>
          <a class="apps__link" href="https://politics.boulderhopkins.com/newsletter" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M20 4H4a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h16a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2zm0 4-8 5-8-5V6l8 5 8-5v2z"/></svg>
            Weekly newsletter
          </a>
        </div>
      </div>
      <div class="apps__screenshot-wrap">
        <img class="apps__screenshot apps__screenshot--wide" src="/images/politics-home.jpg" alt="Boulder Politics home page showing the weekly update on the BVSD school closure vote and the hot topics sidebar">
      </div>
    </div>

    <div class="apps__card">
      <img class="apps__icon" src="/images/apple-tools-icon.png" alt="apple-tools icon">
      <div class="apps__info">
        <h2 class="apps__name">apple-tools</h2>
        <p class="apps__platform">macOS &middot; Command Line</p>
        <p class="apps__desc">
          Command-line access to local Apple app data (Notes, Mail, Messages, Phone, Reminders, Calendar, and Contacts) built so an agent or a shell can work with real data without an intermediary service. Everything is local: no network calls, no API keys, no sync layer. Reads each app's own SQLite store rather than driving it over AppleScript, which makes a mail search 0.04s instead of 154s and works with Mail.app closed. Read-heavy by design: writes are gated, and the last irreversible step is always yours. Ships four Claude skills on top — a daily brief, meeting prep, and inbox triage. Installable via Homebrew.
        </p>
        <div class="apps__tags">
          <span class="apps__tag">Swift</span>
          <span class="apps__tag">EventKit</span>
          <span class="apps__tag">SQLite</span>
          <span class="apps__tag">Homebrew</span>
          <span class="apps__tag">macOS 14+</span>
        </div>
        <div class="apps__links">
          <a class="apps__link" href="https://github.com/danielhopkins/apple-tools" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
            GitHub
          </a>
          <a class="apps__link" href="/posts/2026-07-30-apple-tools-six-apple-apps-one-command-line/">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8zm0 2 4 4h-4zM8 13h8v2H8zm0 4h8v2H8zm0-8h3v2H8z"/></svg>
            Read the announcement
          </a>
        </div>
      </div>
    </div>

    <div class="apps__card">
      <img class="apps__icon" src="/images/meld-icon.png" alt="Meld icon">
      <div class="apps__info">
        <h2 class="apps__name">Meld</h2>
        <p class="apps__platform">iOS &middot; App Store</p>
        <p class="apps__desc">
          A score keeper for card and board games. Set up individuals or teams, high or low score wins, an optional target, and only the columns the game needs — bids, trump suits, tallies, notes — then score rounds on a shared scorepad. Players and columns can change mid-game, house rules pin to the top of the board, and finished games are archived with a winner. Includes a built-in reference for 20 classic games, from Spades and Euchre to Cribbage and Nerts.
        </p>
        <div class="apps__tags">
          <span class="apps__tag">Swift</span>
          <span class="apps__tag">SwiftUI</span>
          <span class="apps__tag">iOS 26+</span>
        </div>
        <div class="apps__links">
          <a class="apps__link" href="https://apps.apple.com/app/id6790218435" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
            App Store
          </a>
          <a class="apps__link" href="/posts/2026-07-21-meld-a-score-keeper-for-game-night/">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8zm0 2 4 4h-4zM8 13h8v2H8zm0 4h8v2H8zm0-8h3v2H8z"/></svg>
            Read the announcement
          </a>
        </div>
      </div>
      <div class="apps__screenshot-wrap">
        <img class="apps__screenshot" src="/images/meld-board.png" alt="Meld screenshot showing the scorepad for a game of Spades">
      </div>
    </div>

    <div class="apps__card">
      <img class="apps__icon" src="/images/minimusic-icon.png" alt="MiniMusic icon">
      <div class="apps__info">
        <h2 class="apps__name">MiniMusic</h2>
        <p class="apps__platform">macOS</p>
        <p class="apps__desc">
          A lightweight menu bar player for Apple Music. Control playback, search your library and the catalog, manage your queue, and browse playlists — all from a small popover window. Features a global hotkey, keyboard navigation, and smart search that checks your library and Apple Music in parallel.
        </p>
        <div class="apps__tags">
          <span class="apps__tag">Swift</span>
          <span class="apps__tag">SwiftUI</span>
          <span class="apps__tag">MusicKit</span>
          <span class="apps__tag">macOS 26+</span>
        </div>
        <div class="apps__links">
          <a class="apps__link" href="https://github.com/danielhopkins/MiniMusic" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
            GitHub
          </a>
          <a class="apps__link" href="https://github.com/danielhopkins/MiniMusic/releases" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M19 9h-4V3H9v6H5l7 7 7-7zM5 18v2h14v-2H5z"/></svg>
            Download
          </a>
        </div>
      </div>
      <div class="apps__screenshot-wrap">
        <div class="apps__shots">
          <img class="apps__screenshot apps__screenshot--alpha" src="/images/minimusic-screenshot.png" alt="MiniMusic screenshot showing the menu bar player with playback controls over the album artwork">
          <img class="apps__screenshot apps__screenshot--alpha" src="/images/minimusic-search.png" alt="MiniMusic screenshot showing search results for a Miles Davis album">
          <img class="apps__screenshot apps__screenshot--alpha" src="/images/minimusic-queue.png" alt="MiniMusic screenshot showing the play queue with composer credits">
        </div>
      </div>
    </div>

    <div class="apps__card">
      <img class="apps__icon" src="/images/forscore-cli-icon.png" alt="forscore-cli icon">
      <div class="apps__info">
        <h2 class="apps__name">forscore-cli</h2>
        <p class="apps__platform">macOS &middot; Command Line</p>
        <p class="apps__desc">
          A command-line tool for managing <a href="https://forscore.co" target="_blank" rel="noopener noreferrer">forScore</a> metadata on macOS. Reads the local forScore iCloud database to let you search, organize, and manage your sheet music library from the terminal. Installable via Homebrew.
        </p>
        <div class="apps__tags">
          <span class="apps__tag">Rust</span>
          <span class="apps__tag">Homebrew</span>
          <span class="apps__tag">iCloud</span>
        </div>
        <div class="apps__links">
          <a class="apps__link" href="https://github.com/danielhopkins/forscore-cli" target="_blank" rel="noopener noreferrer">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M12 .297c-6.63 0-12 5.373-12 12 0 5.303 3.438 9.8 8.205 11.385.6.113.82-.258.82-.577 0-.285-.01-1.04-.015-2.04-3.338.724-4.042-1.61-4.042-1.61C4.422 18.07 3.633 17.7 3.633 17.7c-1.087-.744.084-.729.084-.729 1.205.084 1.838 1.236 1.838 1.236 1.07 1.835 2.809 1.305 3.495.998.108-.776.417-1.305.76-1.605-2.665-.3-5.466-1.332-5.466-5.93 0-1.31.465-2.38 1.235-3.22-.135-.303-.54-1.523.105-3.176 0 0 1.005-.322 3.3 1.23.96-.267 1.98-.399 3-.405 1.02.006 2.04.138 3 .405 2.28-1.552 3.285-1.23 3.285-1.23.645 1.653.24 2.873.12 3.176.765.84 1.23 1.91 1.23 3.22 0 4.61-2.805 5.625-5.475 5.92.42.36.81 1.096.81 2.22 0 1.606-.015 2.896-.015 3.286 0 .315.21.69.825.57C20.565 22.092 24 17.592 24 12.297c0-6.627-5.373-12-12-12"/></svg>
            GitHub
          </a>
        </div>
      </div>
    </div>

  </div>
</div>
{{< /rawhtml >}}
